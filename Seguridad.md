# 🛡️ Seguridad

Toda la configuración está en `config/SecurityConfiguration.java`. El sistema combina **HTTP Basic** para el login con una **sesión por cookie** para el resto de peticiones, y protege las rutas por **rol**.

---

## 🔑 Cómo funciona el login

La contraseña solo viaja **una vez**, en el login. Después, cada petición se identifica con la cookie de sesión `JSESSIONID`.

```mermaid
sequenceDiagram
    autonumber
    participant F as Frontend (Vue)
    participant SEC as Spring Security
    participant UDS as JpaUserDetailsService
    participant DB as PostgreSQL

    F->>SEC: GET /api/auth/me<br/>Authorization: Basic base64(email:contraseña)
    SEC->>UDS: loadUserByUsername(email)
    UDS->>DB: findByEmail(email)
    DB-->>UDS: UserEntity con sus roles
    UDS-->>SEC: SecurityUser
    SEC->>SEC: compara la contraseña con el hash BCrypt
    SEC-->>F: 200 { id, email, roles } + Set-Cookie: JSESSIONID
    Note over F,SEC: A partir de aquí, sin contraseña
    F->>SEC: GET /api/admin/workshops<br/>Cookie: JSESSIONID
    SEC-->>F: 200 (si el rol es correcto)
```

Piezas que intervienen:

| Clase | Papel |
|-------|-------|
| `JpaUserDetailsService` | Le dice a Spring Security cómo buscar un usuario en nuestra base de datos |
| `SecurityUser` | Adapta nuestra `UserEntity` a la interfaz `UserDetails` que entiende Spring Security, convirtiendo cada rol en una autoridad `ROLE_…` |
| `AuthController` | `GET /api/auth/me` devuelve el usuario autenticado. Sirve a la vez para hacer login y para comprobar si una sesión sigue activa |

### ¿Por qué no aparece la ventana de login del navegador?

Por defecto, un `401` de HTTP Basic incluye la cabecera `WWW-Authenticate`, que hace que el navegador muestre su propia ventana gris pidiendo usuario y contraseña. En una SPA eso no tiene sentido, porque el login lo gestiona el formulario de Vue. Por eso el `authenticationEntryPoint` responde el `401` **sin esa cabecera**.

---

## 👥 Autorización por roles

Las reglas se evalúan **en orden** y gana la primera que coincide; por eso la más específica va primero:

| Orden | Ruta | Regla |
|-------|------|-------|
| 1 | `/api/auth/me` | Exige estar autenticado (aunque esté dentro de `/api/auth/**`) |
| 2 | `/api/auth/**`, `/api/public/**`, `/error` | Públicas |
| 3 | `/api/admin/**` | Solo `ADMINISTRADOR` |
| 4 | `/api/dashboard/**` | Solo `ALUMNO_FAMILIA` |
| 5 | Cualquier otra | Exige estar autenticado |

Los nombres de los roles están centralizados en `RoleNames` para no repetir los literales en varias clases.

**Sin sesión** → `401`. **Con sesión pero rol equivocado** (una familia pidiendo `/api/admin/...`) → `403`.

Los tests de integración pasan por esta cadena de seguridad real: cada petición se autentica con HTTP Basic, con el administrador inicial o con una familia registrada en el propio test. Hay tests que comprueban el `401` sin sesión (en `/api/auth/me`, en el panel de la familia y en profesores). Queda pendiente añadir tests del `403`, es decir, de una familia intentando entrar en `/api/admin/**`.

> 🔒 El frontend también comprueba los roles en el router, pero solo para no mostrar pantallas que no corresponden. **La seguridad real es la del backend**: aunque alguien manipule el frontend, la API rechaza la petición.

### Datos propios de cada familia

Los endpoints de `/api/dashboard` no reciben ningún id: obtienen el usuario de la sesión con `@AuthenticationPrincipal SecurityUser`. Así una familia **solo puede ver sus propios datos**; no hay forma de pedir los de otra cambiando un número en la URL.

---

## 🍪 Sesión, "recordarme" y logout

| Mecanismo | Duración | Detalle |
|-----------|----------|---------|
| Cookie `JSESSIONID` | Hasta cerrar el navegador o caducar la sesión | `HttpOnly`: JavaScript no puede leerla, lo que protege frente a robos por XSS |
| Cookie `remember-me` | 14 días | Solo se emite si el login lleva el parámetro `remember-me=true`. Va firmada con la clave `REMEMBER_ME_KEY` |
| Logout | — | `POST /api/auth/logout` invalida la sesión, borra `JSESSIONID` y responde `204` |

**¿Por qué cookie y no un token JWT en `localStorage`?** Lo que se guarda en `localStorage` es accesible desde cualquier script de la página; si se colara código malicioso (XSS), podría robar el token. Una cookie `HttpOnly` no está al alcance de JavaScript. Ver más en [Decisiones técnicas](Decisiones-técnicas).

---

## 🌐 CORS

El frontend (`localhost:5173`) y el backend (`localhost:8080`) están en orígenes distintos, así que el navegador bloquea las peticiones salvo que el backend las autorice. `CorsConfig`:

- Permite solo el origen `http://localhost:5173`.
- Permite los métodos `GET`, `POST`, `PUT`, `PATCH`, `DELETE` y `OPTIONS`.
- Activa `allowCredentials(true)`, **imprescindible** para que el navegador envíe la cookie de sesión en peticiones a otro origen.

Al desplegar, habrá que añadir aquí el dominio real del frontend.

---

## 🧱 CSRF

La protección CSRF de Spring Security está activa, con excepciones para las rutas que la SPA llama con `POST`, `PUT` o `DELETE`:

- `/api/auth/register`, `/api/auth/logout`, `/api/auth/forgot-password` y `/api/auth/reset-password`
- `/api/admin/**`
- `/api/public/**`

Esto simplifica el desarrollo, porque el frontend no tiene que gestionar un token CSRF. La contrapartida es que esas rutas dependen de la configuración de CORS (solo el origen del frontend puede hacer peticiones con credenciales) y de la política `SameSite` de la cookie. Antes de un despliegue real sería recomendable activar CSRF también ahí, con el token en una cookie (`CookieCsrfTokenRepository`) que el frontend reenvíe en una cabecera.

---

## 🔐 Contraseñas

1. El frontend codifica la contraseña en **Base64** antes de enviarla en el registro y en el restablecimiento.
2. El backend la decodifica (`DecryptFacade`) y comprueba que tenga **al menos 8 caracteres** (si no, `400`).
3. Se guarda **cifrada con BCrypt** (`EncryptFacade`). BCrypt añade una sal aleatoria, así que dos usuarios con la misma contraseña tienen hashes distintos, y es lento a propósito para dificultar los ataques de fuerza bruta.

Detalle del patrón en [Arquitectura → Patrón Facade](Arquitectura#-patrón-facade-para-las-contraseñas).

---

## 📧 Recuperación de contraseña

```mermaid
sequenceDiagram
    autonumber
    actor U as Familia
    participant API as Backend
    participant DB as PostgreSQL
    participant M as Mailtrap

    U->>API: POST /api/auth/forgot-password { email }
    alt el email existe
        API->>DB: borra el token anterior y guarda uno nuevo (UUID, caduca en 1 hora)
        API->>M: correo con /restablecer-contrasena?token=…
    end
    API-->>U: 204 siempre, exista o no el email
    U->>API: POST /api/auth/reset-password { token, password }
    alt token válido y no caducado
        API->>DB: guarda la nueva contraseña (BCrypt) y borra el token
        API-->>U: 204
    else token inexistente o caducado
        API-->>U: 400
    end
```

Medidas de seguridad:

- **No revela qué emails están registrados**: la respuesta de `forgot-password` es idéntica exista o no la cuenta.
- **Token aleatorio** (UUID), de **un solo uso** y con **caducidad de 1 hora**.
- **Solo vale el último enlace**: pedir uno nuevo invalida el anterior.
- **El token caducado se borra aunque la petición falle**: `PasswordResetTokenCleanupService` lo elimina en su propia transacción (`REQUIRES_NEW`). Si se hiciera en la misma transacción que lanza el error, el borrado se desharía junto con todo lo demás.

---

## ✅ Resumen: amenazas y defensas

| Amenaza | Defensa |
|---------|---------|
| Robo de sesión por XSS | Cookie `HttpOnly`, nada sensible en `localStorage` |
| Acceso a datos de otro rol | Reglas por rol en `SecurityConfiguration` (`401` / `403`) |
| Acceso a datos de otra familia | El usuario se obtiene de la sesión, nunca de la URL |
| Inyección SQL | Consultas parametrizadas de Spring Data JPA |
| Contraseñas filtradas de la base de datos | BCrypt con sal |
| Credenciales en el repositorio | Variables de entorno del sistema |
| Descubrir qué emails existen | Respuesta idéntica en la recuperación de contraseña |
| Datos mal formados | Bean Validation en todos los DTOs de entrada (`400`) |
| Subidas enormes | Límite de 15 MB por archivo y por petición |
