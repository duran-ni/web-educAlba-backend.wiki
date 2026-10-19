# ✅ Testing

El backend tiene **203 tests** en 49 clases, todos en verde, con una cobertura del **99,5 % de instrucciones y el 100 % de ramas**. Esta página explica cómo están organizados y cómo se ejecutan.

| Instrucciones | Ramas | Líneas | Métodos |
|---------------|-------|--------|---------|
| 99,5 % | 100 % | 99,8 % | 98,9 % |

Los informes de cobertura los genera JaCoCo al ejecutar `mvnw.cmd verify`.

![Cobertura de tests del backend](https://raw.githubusercontent.com/duran-ni/web-educAlba-backend/main/assets/images/coverage-backend.png)

---

## 🔺 Tres tipos de test

| Tipo | Cuántos | Anotación | Base de datos | Qué comprueba |
|------|---------|-----------|---------------|---------------|
| **Integración** | 129 | `@SpringBootTest(webEnvironment = RANDOM_PORT)` + MockMvc | PostgreSQL real (Testcontainers) | Una petición HTTP completa: seguridad, validación, servicio, base de datos y JSON de respuesta |
| **Repositorio** | 19 | `@DataJpaTest` | PostgreSQL real (Testcontainers) | Consultas personalizadas, relaciones, orden y paginación |
| **Unitarios** | 55 | JUnit 5 + Mockito | Ninguna | Lógica aislada: servicios (incluida la integración con Cloudinary), fachadas de cifrado, `DataSeeder`, gestor de errores, eventos SSE |

**Por qué esta combinación:** los tests de integración dan la máxima confianza (prueban la aplicación como la usará el frontend), los de repositorio verifican las consultas contra el motor real, y los unitarios cubren casos difíciles de provocar de extremo a extremo, como que Cloudinary falle o que un emisor SSE se desconecte.

---

## 🐳 Testcontainers

En lugar de una base de datos en memoria como H2, cada ejecución levanta un **PostgreSQL real en Docker** y lo destruye al terminar.

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfiguration {

    @Bean
    @ServiceConnection
    PostgreSQLContainer postgresContainer() {
        return new PostgreSQLContainer(DockerImageName.parse("postgres:latest"));
    }
}
```

- **`@ServiceConnection`** hace que Spring Boot configure solo la URL, el usuario y la contraseña del contenedor. No hay que escribir ninguna propiedad de conexión.
- Cada clase de test lo importa con `@Import(TestcontainersConfiguration.class)`.
- En los tests, `ddl-auto=create-drop`: el esquema se crea desde cero en cada ejecución.

**¿Por qué no H2?** H2 imita a PostgreSQL, pero no es igual: hay tipos, funciones y comportamientos de restricciones que cambian. Un test que pasa en H2 puede fallar en producción. Con Testcontainers se prueba contra el mismo motor que en desarrollo.

> 💡 **Mejora pendiente:** el contenedor de tests usa `postgres:latest` y el de desarrollo, `postgres:17` (`compose.yaml`). Conviene fijar también `postgres:17` en los tests, para que una nueva versión de PostgreSQL no cambie los resultados sin avisar.

> ⚠️ **Docker Desktop tiene que estar abierto** para ejecutar los tests de integración y de repositorio. Si no, fallan al arrancar con un error de Docker no disponible. Ver [Solución de problemas](Solución-de-problemas).

---

## 🔐 Cómo se autentican los tests

Los tests de integración usan la **cadena de seguridad real**: cada petición se autentica con HTTP Basic, igual que el frontend.

```java
mockMvc.perform(get("/api/admin/workshops")
        .with(httpBasic(ADMIN_EMAIL, ADMIN_PASSWORD)))
    .andExpect(status().isOk());
```

- Para las rutas de administración se usa el administrador inicial que crea `DataSeeder`.
- Para el panel de la familia, el test registra antes una familia con `/api/auth/register` y se autentica con ella.
- Para las rutas protegidas sin sesión se comprueba el `401`.

---

## 🎭 Dobles de prueba

Los servicios externos nunca se llaman de verdad en los tests:

| Servicio externo | Cómo se sustituye | Por qué |
|------------------|-------------------|---------|
| Cloudinary | *Mock* registrado como bean con `@MockitoBean` | No depender de internet, no gastar la cuota de la cuenta y poder simular fallos (`502`) |
| Correo (`JavaMailSender`) | *Mock* registrado como bean con `@MockitoBean` | No enviar correos reales y poder comprobar que se ha llamado al envío |

En `src/test/resources/application.properties` hay valores ficticios para todas las credenciales, así que los tests no necesitan ninguna variable de entorno.

---

## 📝 Convenciones de nombres

- Clases: `NombreDeLaClaseTest` (`WorkshopControllerTest`, `RegisterServiceTest`…).
- Métodos: `testMetodo_Escenario_ResultadoEsperado`, por ejemplo `testStreamSummary_StartsAsyncConnection`.
- Cada test lleva un `@DisplayName` en inglés que describe el comportamiento, para que el informe se lea como una especificación.

---

## ▶️ Ejecutar los tests

| Comando | Qué hace |
|---------|----------|
| `mvnw.cmd test` | Ejecuta todos los tests |
| `mvnw.cmd verify` | Tests + informe de cobertura + **comprueba el mínimo del 70 %** de líneas cubiertas; si no se llega, el *build* falla |
| `mvnw.cmd test -Dtest=WorkshopControllerTest` | Ejecuta solo una clase |
| `mvnw.cmd test -Dtest=WorkshopControllerTest#testGetAll*` | Ejecuta solo los métodos que coinciden con el patrón |

(En Linux, macOS o Git Bash, `./mvnw` en lugar de `mvnw.cmd`).

El informe de cobertura de JaCoCo queda en `target/site/jacoco/index.html`: ábrelo en el navegador para ver, línea a línea, qué código cubren los tests (verde) y cuál no (rojo).

---

## 🤖 En la integración continua

GitHub Actions ejecuta `./mvnw test` en cada `push` y *pull request* a `main` y `dev`. Ubuntu ya trae Docker, así que Testcontainers funciona igual que en local. Ver [Flujo de trabajo](Flujo-de-trabajo).
