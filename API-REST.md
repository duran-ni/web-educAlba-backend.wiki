# 📡 API REST

Referencia completa de los endpoints del backend. Todas las rutas empiezan por `http://localhost:8080/api`.

| Prefijo | Quién puede usarlo |
|---------|--------------------|
| `/api/auth` | Público, salvo `/me` y `/logout`, que exigen sesión |
| `/api/public` | Cualquier visitante, sin sesión |
| `/api/dashboard` | Rol `ALUMNO_FAMILIA` |
| `/api/admin` | Rol `ADMINISTRADOR` |

Cómo se protege cada prefijo: ver [Seguridad](Seguridad). Formato de los errores: ver [Formato de los errores](#️-formato-de-los-errores) al final de esta página.

---

## 🔑 Autenticación — `/api/auth`

| Método | Ruta | Acceso | Descripción | Respuesta |
|--------|------|--------|-------------|-----------|
| POST | `/register` | Público | Registro de una familia junto con los datos del alumno | `201` |
| GET | `/me` | Autenticado | Login (HTTP Basic) y comprobación de sesión | `200` |
| POST | `/logout` | Autenticado | Cierra la sesión y borra la cookie | `204` |
| POST | `/forgot-password` | Público | Envía un correo con el enlace de recuperación | `204` siempre |
| POST | `/reset-password` | Público | Cambia la contraseña con el token del correo | `204` |

### Registro

```http
POST /api/auth/register
Content-Type: application/json

{
  "firstName": "Lucía",
  "lastName": "García",
  "email": "familia@example.com",
  "password": "<contraseña codificada en Base64>",
  "serviceOfInterest": "Refuerzo escolar",
  "educationalStage": "PRIMARIA"
}
```

```json
{ "id": 2, "email": "familia@example.com" }
```

- `educationalStage`: `INFANTIL`, `PRIMARIA` o `ESO`.
- La contraseña, una vez decodificada, debe tener al menos 8 caracteres (`400` si no).
- Si el email ya existe: `409`.
- Crea el usuario con el rol `ALUMNO_FAMILIA` y su alumno asociado, con estado `ACTIVE`.

### Login

Se envían las credenciales con HTTP Basic a `/me`. Si son correctas, el backend crea la sesión (cookie `JSESSIONID`) y devuelve el usuario con sus roles:

```http
GET /api/auth/me
Authorization: Basic base64(email:contraseña)
```

```json
{ "id": 1, "email": "familia@example.com", "roles": ["ALUMNO_FAMILIA"] }
```

- Las siguientes peticiones viajan solo con la cookie de sesión.
- Con `?remember-me=true`, la sesión se mantiene 14 días aunque se cierre el navegador.
- Credenciales incorrectas o sin sesión: `401`.

### Recuperación de contraseña

```http
POST /api/auth/forgot-password
{ "email": "familia@example.com" }
```

```http
POST /api/auth/reset-password
{ "token": "<token del enlace del correo>", "password": "<nueva contraseña en Base64>" }
```

`forgot-password` responde `204` exista o no el email. `reset-password` responde `400` si el token no existe o ha caducado (1 hora). Detalle del flujo en [Seguridad](Seguridad#-recuperación-de-contraseña).

---

## 🌐 Público — `/api/public`

| Método | Ruta | Descripción | Respuesta |
|--------|------|-------------|-----------|
| GET | `/workshops` | Talleres activos | `200` |
| GET | `/workshops/next` | Próximo taller activo (a partir de mañana), para la portada | `200`, o `204` si no hay ninguno |
| POST | `/enrollments` | Inscripción a uno o varios talleres desde la web | `201` |
| GET | `/gallery?page=0&size=8` | Carpetas con sus fotos, paginadas | `200` |
| GET | `/gallery/{id}?page=0&size=8` | Una carpeta con sus fotos y vídeos, paginados | `200`, `404` |
| GET | `/teachers` | Equipo de profesores | `200` |
| POST | `/contact-messages` | Formulario de contacto: lo guarda y envía un correo a la academia | `201` |
| POST | `/interest-submissions` | Formulario rápido de interés de la portada | `201` |

### Inscripción pública

```http
POST /api/public/enrollments
{
  "studentName": "Mario",
  "age": 7,
  "phone": "612345678",
  "workshopIds": [1, 3]
}
```

- `age` positivo, `workshopIds` con al menos un taller.
- `phone`: 9 dígitos y empezar por 6, 7, 8 o 9.
- Crea un alumno con estado `PENDING` (sin cuenta) y una inscripción por cada taller. Devuelve la lista de inscripciones creadas.
- Avisa al panel del administrador en tiempo real (ver [Tiempo real con SSE](Tiempo-real-con-SSE)).

### Contacto e interés

```http
POST /api/public/contact-messages
{ "name": "Ana", "email": "ana@example.com", "subject": "Horarios", "message": "¿Tenéis plazas en octubre?" }
```

```http
POST /api/public/interest-submissions
{ "studentName": "Mario", "courseToReinforce": "3º de Primaria" }
```

### Galería paginada

```json
{
  "folders": [
    { "id": 1, "name": "Nuestra academia", "photos": [ … ] }
  ],
  "hasMore": true
}
```

`page` empieza en 0 y `size` vale 8 por defecto. Detalle en [Galería y Cloudinary](Galería-y-Cloudinary#-paginación-de-la-web-pública).

---

## 👨‍👩‍👧 Familia — `/api/dashboard`

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/me` | Datos del alumno de la familia que ha iniciado sesión |
| GET | `/my-workshops` | Talleres en los que está inscrito, con fecha, hora y progreso |

No reciben ningún id: el usuario se obtiene de la sesión, así que cada familia solo puede ver sus propios datos.

---

## 🛠️ Administración — `/api/admin`

### CRUD completo

Cada recurso tiene `GET` (listado), `GET /{id}`, `POST`, `PUT /{id}` y `DELETE /{id}`:

| Recurso | Ruta | Campos del cuerpo (`*` obligatorio) |
|---------|------|-------------------------------------|
| Talleres | `/workshops` | `name*`, `description`, `date*`, `time*`, `recommendedAge`, `room`, `active*` |
| Actividades de agenda | `/agenda-events` | `date*`, `time*`, `activity*`, `room`, `workshopId` |
| Alumnos | `/students` | `firstName*`, `lastName*`, `serviceOfInterest`, `educationalStage*` |
| Inscripciones | `/enrollments` | `studentId*`, `workshopId*`, `enrollmentDate*`, `progress` |
| Materiales | `/materials` | `name*`, `subject`, `fileSize`, `filePath`, `studentId*` |
| Notas | `/notes` | `content*`, `date*`, `pinned*`, `studentId*` |
| Avisos | `/announcements` | `title*`, `content*`, `date*` |
| Profesores | `/teachers` | `name*`, `specialty*` |

Respuestas: `201` al crear, `200` al leer o actualizar, `204` al borrar, `404` si el id no existe y `400` si faltan campos obligatorios.

- En **notas** y **avisos**, el autor es el administrador que ha iniciado sesión; no se envía en el cuerpo.
- Borrar un **taller** o un **alumno** con inscripciones devuelve `409`.
- Crear o borrar un taller o una inscripción avisa al panel en tiempo real.

Ejemplo:

```http
POST /api/admin/workshops
{
  "name": "Manos a la obra",
  "description": "Taller sensorial para los más pequeños",
  "date": "2026-10-24",
  "time": "17:00",
  "recommendedAge": "1-3 años",
  "room": "Aula 1",
  "active": true
}
```

### Panel, profesores y galería

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/dashboard/summary` | Indicadores: `totalEnrolledStudents` y `totalActiveWorkshops` |
| GET | `/dashboard/summary/stream` | Stream SSE: avisa con el evento `summary-changed` cuando cambia el resumen |
| POST | `/teachers/{id}/photo` | Sube la foto de un profesor (`multipart/form-data`, campo `image`). Sustituye a la anterior |
| GET | `/gallery/folders` | Lista las carpetas, con su número de fotos y su portada |
| POST | `/gallery/folders` | Crea una carpeta: `{ "name": "Halloween 2026" }` |
| PUT | `/gallery/folders/{id}/cover` | Elige la portada: `{ "photoId": 12 }`. `400` si la foto no es de esa carpeta |
| DELETE | `/gallery/folders/{id}` | Borra una carpeta vacía. `409` si tiene fotos |
| GET | `/gallery` | Lista todas las fotos y vídeos |
| POST | `/gallery` | Sube una foto o un vídeo (`multipart/form-data`: `image`, `folderId` y `caption` opcional). Hasta 15 MB |
| PUT | `/gallery/{id}` | Edita el pie de foto: `{ "caption": "…" }` |
| DELETE | `/gallery/{id}` | Borra una foto o un vídeo, también de Cloudinary |

Si Cloudinary falla al subir o borrar, la respuesta es `502`.

---

## ⚠️ Formato de los errores

Todos los errores responden con el mismo JSON:

```json
{
  "timestamp": "2026-10-19T10:15:30.123",
  "status": 409,
  "error": "Conflict",
  "message": "…",
  "path": "/api/admin/workshops/3"
}
```

Tabla completa de códigos y excepciones en [Arquitectura](Arquitectura#-gestión-de-errores).

---

## 🧪 Probar la API

- **Endpoints públicos**: directamente desde el navegador, por ejemplo `http://localhost:8080/api/public/workshops`.
- **Endpoints protegidos**: con un cliente HTTP como Postman o Thunder Client (extensión de VS Code), usando *Basic Auth* con el email y la contraseña. El cliente guarda la cookie de sesión para las siguientes peticiones.
- La contraseña de `register` y `reset-password` debe ir en Base64. En la consola del navegador: `btoa('MiClave123')`.
