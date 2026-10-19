# 🗄️ Modelo de datos

La base de datos es **PostgreSQL 17** en Docker y tiene **16 tablas**. Hibernate las genera automáticamente a partir de las entidades JPA (`ddl-auto=update`), así que el código Java es la fuente de verdad del esquema.

Los diagramas completos están en el README:

- [Diagrama entidad-relación (notación Chen)](https://github.com/duran-ni/web-educAlba-backend#-diagrama-entidad-relación-chen): el modelo conceptual.
- [Diagrama de base de datos (pata de gallo)](https://github.com/duran-ni/web-educAlba-backend#️-diagrama-de-base-de-datos): las tablas reales con sus columnas y claves.

![Diagrama entidad-relación en notación Chen](https://raw.githubusercontent.com/duran-ni/web-educAlba-backend/main/assets/images/diagrama-entidad-relacion-chen.png)

---

## 📋 Las 16 tablas

### Usuarios y acceso

| Tabla | Entidad | Para qué sirve |
|-------|---------|----------------|
| `users` | `UserEntity` | Cuentas de acceso: email, contraseña cifrada con BCrypt y si está activa (`enabled`) |
| `roles` | `RoleEntity` | Los dos roles: `ADMINISTRADOR` y `ALUMNO_FAMILIA` |
| `user_roles` | (tabla intermedia) | Relación muchos a muchos entre usuarios y roles |
| `password_reset_tokens` | `PasswordResetToken` | Token de un solo uso para recuperar la contraseña, con fecha de caducidad |

### Academia

| Tabla | Entidad | Para qué sirve |
|-------|---------|----------------|
| `students` | `Student` | Alumnos. Pueden tener cuenta (`user_id`) o no, si se inscribieron desde un formulario público |
| `workshops` | `Workshop` | Talleres: nombre, descripción, fecha, hora, edad recomendada, aula y si está activo |
| `enrollments` | `Enrollment` | Inscripción de un alumno en un taller, con fecha y progreso |
| `agenda_events` | `AgendaEvent` | Actividades de la agenda, opcionalmente asociadas a un taller |
| `teachers` | `Teacher` | Equipo de profesores, con la URL de su foto en Cloudinary |
| `materials` | `Material` | Materiales asignados a un alumno |
| `notes` | `Note` | Notas sobre un alumno, escritas por un usuario (autor) y que se pueden fijar |

### Comunicación

| Tabla | Entidad | Para qué sirve |
|-------|---------|----------------|
| `announcements` | `Announcement` | Avisos publicados por un usuario (autor) |
| `contact_messages` | `ContactMessage` | Mensajes del formulario de contacto |
| `interest_submissions` | `InterestSubmission` | Formulario rápido de interés de la página de inicio |

### Galería

| Tabla | Entidad | Para qué sirve |
|-------|---------|----------------|
| `gallery_folders` | `GalleryFolder` | Carpetas de la galería, con su foto de portada |
| `gallery_photos` | `GalleryPhoto` | Fotos y vídeos: URL y `public_id` de Cloudinary, tipo (`PHOTO` o `VIDEO`) y pie de foto |

---

## 🔗 Relaciones

| Relación | Tipo | Detalle |
|----------|------|---------|
| Usuario ↔ Rol | N:M | `@ManyToMany(fetch = EAGER)` con la tabla `user_roles`. Se carga siempre junto al usuario porque Spring Security necesita los roles en cada petición |
| Usuario → Alumno | 1:1 opcional | `students.user_id`. Un alumno inscrito desde el formulario público aún no tiene cuenta |
| Usuario → Token de recuperación | 1:1 opcional | Como mucho un token activo por usuario: al pedir uno nuevo se borra el anterior |
| Alumno ↔ Taller | N:M con atributos | Se resuelve con la entidad `Enrollment`, porque la inscripción tiene datos propios (fecha y progreso) |
| Taller → Actividad de agenda | 1:N | `agenda_events.workshop_id` |
| Alumno → Materiales / Notas | 1:N | `student_id` obligatorio |
| Usuario → Notas / Avisos | 1:N | Columna `author_id`: quién los escribió |
| Carpeta → Fotos | 1:N | `gallery_photos.folder_id` |
| Carpeta → Foto de portada | N:1 opcional | `gallery_folders.cover_photo_id`. Una referencia circular entre las dos tablas; por eso al borrar una foto que es portada primero se desmarca |

### ¿Por qué `Enrollment` es una entidad y no un `@ManyToMany`?

Un `@ManyToMany` entre `Student` y `Workshop` solo guardaría las dos claves. Pero una inscripción tiene información propia (cuándo se inscribió y cómo va su progreso), así que se modela como una entidad con dos `@ManyToOne`. Esto también permite gestionar las inscripciones como un recurso de la API (`/api/admin/enrollments`).

---

## 🏷️ Enumerados

Se guardan como texto (`@Enumerated(EnumType.STRING)`), no como número. Así la base de datos se puede leer directamente y añadir un valor nuevo no desordena los existentes.

| Enum | Valores | Uso |
|------|---------|-----|
| `EducationalStage` | `INFANTIL`, `PRIMARIA`, `ESO` | Etapa educativa del alumno |
| `StudentStatus` | `PENDING`, `ACTIVE` | `PENDING`: creado desde un formulario público, sin cuenta. `ACTIVE`: con cuenta (registro o alta del administrador) |
| `GalleryMediaType` | `PHOTO`, `VIDEO` | Para que el frontend sepa si pintar `<img>` o `<video>` |

---

## 🌱 Datos iniciales

| Origen | Qué crea | Cuándo |
|--------|----------|--------|
| `data.sql` | Talleres de ejemplo y la carpeta de galería "Nuestra academia". También mueve a esa carpeta cualquier foto antigua sin carpeta | En cada arranque, después de que Hibernate cree las tablas (`defer-datasource-initialization=true`) |
| `DataSeeder` | Los roles `ADMINISTRADOR` y `ALUMNO_FAMILIA` y el administrador inicial | En cada arranque, cuando la aplicación ya está lista (`CommandLineRunner`) |

Ambos son **idempotentes**: se pueden ejecutar mil veces sin duplicar nada. `data.sql` protege cada `INSERT` con `WHERE NOT EXISTS` y `DataSeeder` comprueba primero si el rol o el administrador ya existen.

---

## ⚠️ Lo que `ddl-auto=update` no hace

`update` es cómodo en desarrollo, pero solo **añade**: crea tablas y columnas nuevas, nunca borra ni renombra.

**Caso real del proyecto:** al renombrar columnas de `Enrollment` para unificar los nombres en inglés, Hibernate creó las columnas nuevas, pero las antiguas siguieron en la tabla. La solución fue borrar la tabla para que Hibernate la regenerara:

```bash
docker exec -it educalba-postgres psql -U educalba -d educalba
```

```sql
DROP TABLE enrollments;
```

Al reiniciar la aplicación, la tabla se vuelve a crear con las columnas correctas (los datos de esa tabla se pierden).

En un entorno de producción esto se resolvería con una herramienta de migraciones versionadas como **Flyway** o **Liquibase**, y `ddl-auto` en `validate`.
