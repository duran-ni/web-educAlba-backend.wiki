# 🧱 Arquitectura

El backend es una API REST con una **arquitectura en capas organizada por funcionalidad** (*package by feature*): cada módulo agrupa en un mismo paquete todo lo que necesita (entidad, repositorio, servicio, controlador, DTOs y excepciones), en lugar de tener una carpeta `controllers`, otra `services`, etc.

---

## 💻 Tecnologías

| Categoría | Tecnología |
|-----------|------------|
| Lenguaje | Java 25 |
| Framework | Spring Boot 4.1 (Web MVC, Data JPA, Validation, Mail) |
| Seguridad | Spring Security (HTTP Basic + sesión por cookie + remember-me) |
| Base de datos | PostgreSQL 17 dockerizada (Docker Compose) |
| Multimedia | Cloudinary (fotos y vídeos de la galería, fotos de profesores) |
| Correo | Spring Mail + Mailtrap (sandbox de desarrollo) |
| Utilidades | Lombok |
| Testing | JUnit 5, MockMvc, Spring Security Test, Testcontainers |
| Cobertura | JaCoCo (mínimo exigido 70 %) |
| Build | Maven (wrapper incluido) |
| CI | GitHub Actions |

---

## 📦 Estructura de paquetes

```
dev.duran.web_educAlba_backend
├── academy                  # Dominio de la academia
│   ├── communication        # Avisos, mensajes de contacto y formularios de interés
│   ├── dashboard            # Indicadores del administrador y eventos en tiempo real (SSE)
│   ├── enrollment           # Inscripciones (de administración y pública)
│   ├── gallery              # Carpetas, fotos y vídeos (Cloudinary)
│   ├── student              # Alumnos, materiales, notas y panel de la familia
│   ├── teacher              # Equipo de profesores
│   └── workshop             # Talleres y agenda
├── user                     # Usuarios y acceso
│   ├── auth                 # Login (/api/auth/me) y adaptador para Spring Security
│   ├── core                 # Usuarios y roles
│   ├── passwordreset        # Recuperación de contraseña por correo
│   ├── register             # Registro de familias
│   └── DataSeeder           # Roles y administrador inicial
├── config                   # Seguridad, CORS y cliente de Cloudinary
├── facade                   # Patrón Facade para codificar y cifrar contraseñas
└── exception                # Gestión global de errores
```

**¿Por qué por funcionalidad?** Cuando se trabaja en la galería, todo lo de la galería está en `academy/gallery`. Es más fácil de navegar, cada módulo es casi independiente y encaja con cómo se organizó el trabajo en Jira (una épica por área).

---

## 🧅 Capas de cada módulo

Todos los módulos siguen el mismo recorrido para una petición:

```mermaid
flowchart LR
    C[Cliente<br/>Vue] -->|JSON| CT["Controller<br/>@RestController"]
    CT -->|Request DTO validado| S["Service<br/>@Service + @Transactional"]
    S --> R[Repository<br/>JpaRepository]
    R --> DB[(PostgreSQL)]
    S -->|Response DTO| CT
    CT -->|JSON + código HTTP| C
```

| Capa | Responsabilidad | Lo que **no** hace |
|------|-----------------|--------------------|
| **Controller** | Define la ruta, valida la entrada con `@Valid` y elige el código HTTP (`201 Created`, `204 No Content`…) | No contiene lógica de negocio ni accede a repositorios |
| **Service** | Lógica de negocio, transacciones y conversión entidad → DTO | No conoce detalles HTTP |
| **Repository** | Acceso a datos con Spring Data JPA: consultas derivadas del nombre del método (`countByActiveTrue`, `findByFolderIdOrderByUploadedAtDesc`…) y una única `@Query` JPQL para contar alumnos distintos | No contiene lógica |
| **Entity** | Representa una tabla (`@Entity`) | Nunca sale de la API: se convierte siempre a un DTO |

### Inyección por constructor

Las dependencias se inyectan siempre por constructor (sin `@Autowired` en atributos). Así los atributos pueden ser `final`, las dependencias quedan explícitas y en los tests unitarios basta con pasar *mocks* al constructor.

### Transacciones

- Los métodos que escriben llevan `@Transactional`: si algo falla a mitad, se deshace todo.
- Los que solo leen llevan `@Transactional(readOnly = true)`, que permite a Hibernate optimizar la consulta.
- `spring.jpa.open-in-view=false`: las relaciones *lazy* no se cargan fuera de la transacción. Esto obliga a que el servicio prepare todos los datos que necesita la respuesta, en vez de lanzar consultas ocultas durante la serialización a JSON.

---

## 📨 DTOs con `record`

La API nunca expone las entidades. Cada módulo tiene sus propios DTOs como `record` de Java:

- **`…Request`**: lo que llega del cliente, con las anotaciones de Bean Validation (`@NotBlank`, `@Email`, `@NotNull`, `@Positive`, `@Pattern`…).
- **`…Response`**: lo que se devuelve. Solo contiene los campos que necesita el frontend.

**¿Por qué?** Una entidad expuesta directamente puede filtrar datos sensibles (por ejemplo, el hash de la contraseña de `UserEntity`), provocar bucles infinitos al serializar relaciones bidireccionales y acoplar el contrato de la API al esquema de la base de datos. Los `record` son inmutables y no necesitan *getters* ni constructor.

La conversión entidad → DTO se hace en el propio servicio, con un método privado `toResponse(...)`.

---

## 🎭 Patrón Facade para las contraseñas

La contraseña del registro y de la recuperación llega **codificada en Base64** desde el frontend y se guarda **cifrada con BCrypt**. En lugar de usar las librerías directamente, los servicios hablan con dos fachadas:

```mermaid
classDiagram
    class IDecryptFacade {
        <<interface>>
        +decode(type, data) String
    }
    class IEncryptFacade {
        <<interface>>
        +encode(type, data) String
    }
    class DecryptFacade
    class EncryptFacade
    class IDecoder {
        <<interface>>
        +decode(data) String
    }
    class IEncrypt {
        <<interface>>
        +encode(data) String
    }
    class Base64System
    class BcryptSystem

    IDecryptFacade <|.. DecryptFacade
    IEncryptFacade <|.. EncryptFacade
    DecryptFacade --> IDecoder
    EncryptFacade --> IEncrypt
    IDecoder <|.. Base64System
    IEncrypt <|.. BcryptSystem
```

Uso en `RegisterService` y `PasswordResetService`:

```java
String decodedPassword = decryptFacade.decode("base64", request.password());
user.setPassword(encryptFacade.encode("bcrypt", decodedPassword));
```

**Ventaja:** si mañana se cambia BCrypt por Argon2, solo se añade un nuevo `IEncrypt` y se cambia el bean en `BeanSecurityConfiguration`. Ningún servicio se entera.

Los beans de seguridad (`PasswordEncoder` y las fachadas) están en `BeanSecurityConfiguration`, separados de `SecurityConfiguration`, para evitar dependencias circulares con los servicios que los necesitan.

> ℹ️ Base64 **no es cifrado**: cualquiera puede decodificarlo. Solo evita que la contraseña viaje legible a simple vista en el cuerpo de la petición. La protección real en tránsito la da HTTPS en producción, y en reposo, BCrypt.

---

## 🚨 Gestión de errores

`GlobalExceptionHandler` (`@RestControllerAdvice`) captura las excepciones de todos los controladores y devuelve siempre el mismo formato:

```json
{
  "timestamp": "2026-10-19T10:15:30.123",
  "status": 404,
  "error": "Not Found",
  "message": "…",
  "path": "/api/admin/workshops/99"
}
```

Funciona con dos manejadores:

1. **Errores de validación** (`MethodArgumentNotValidException`): `400 Bad Request` con todos los campos erróneos en el mensaje, separados por comas (`email: …, password: …`).
2. **Excepciones de negocio** (`RuntimeException`): el código HTTP se lee de la anotación `@ResponseStatus` de la propia excepción. Si no la tiene, `500`.

Así, añadir un error nuevo es tan simple como crear la clase con su `@ResponseStatus`; no hay que tocar el manejador.

### Códigos que devuelve la API

| Código | Cuándo | Excepciones |
|--------|--------|-------------|
| `400` | Datos no válidos, contraseña de menos de 8 caracteres, enlace de recuperación caducado o no válido, la foto elegida como portada no está en esa carpeta | Bean Validation, `InvalidPasswordException`, `InvalidPasswordResetTokenException`, `GalleryPhotoNotInFolderException` |
| `401` | Sin sesión o credenciales incorrectas | Spring Security |
| `403` | Con sesión, pero sin el rol necesario | Spring Security |
| `404` | El recurso no existe | `…NotFoundException` de cada módulo |
| `409` | Email ya registrado, o borrar algo que todavía se usa (un taller o alumno con inscripciones, una carpeta con fotos) | `EmailAlreadyRegisteredException`, `WorkshopHasEnrollmentsException`, `StudentHasEnrollmentsException`, `GalleryFolderHasPhotosException` |
| `502` | Cloudinary no responde o rechaza la subida o el borrado | `GalleryUploadException`, `TeacherUploadException` |

### Borrados protegidos

Para saber si un taller, un alumno o una carpeta todavía se usa, no se hace una consulta previa: se intenta borrar, se fuerza la escritura con `flush()` y, si PostgreSQL rechaza el borrado por una clave foránea (`DataIntegrityViolationException`), se traduce a un `409` con un mensaje claro. La propia base de datos es la que garantiza la integridad.

```java
try {
    workshopRepository.delete(workshop);
    workshopRepository.flush();
} catch (DataIntegrityViolationException ex) {
    throw new WorkshopHasEnrollmentsException(id);
}
```

---

## 🗺️ Diagramas relacionados

En la página [Diagramas](Diagramas) están los [diagramas de clases](Diagramas#-diagrama-de-clases) (modelo de dominio y capas) y los [diagramas de secuencia](Diagramas#-diagramas-de-secuencia) de login, inscripción, tiempo real y galería.
