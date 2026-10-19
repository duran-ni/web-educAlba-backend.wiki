# 🛠️ Guía de instalación

Guía completa para poner en marcha el backend en local, con especial detalle para Windows, que es el entorno donde se ha desarrollado el proyecto. El [README](https://github.com/duran-ni/web-educAlba-backend#readme) tiene un resumen rápido de estos pasos.

---

## 1. Requisitos

| Herramienta | Versión | Para qué |
|-------------|---------|----------|
| JDK | 25 | Compilar y ejecutar la aplicación |
| Docker Desktop | Cualquiera reciente, **abierto** | Base de datos PostgreSQL y tests con Testcontainers |
| Git | Cualquiera | Clonar el repositorio |

No hace falta instalar Maven: el proyecto incluye el *Maven Wrapper* (`mvnw` / `mvnw.cmd`), que descarga la versión correcta la primera vez.

Para comprobar que Java está bien instalado:

```bash
java -version
```

---

## 2. Clonar el repositorio

```bash
git clone https://github.com/duran-ni/web-educAlba-backend.git
cd web-educAlba-backend
```

---

## 3. Variables de entorno

Las credenciales nunca se escriben en `application.properties`: se leen de variables de entorno del sistema con la sintaxis `${NOMBRE:valor_por_defecto}`. Sin ellas la aplicación arranca igualmente, pero fallarán las funciones que las necesitan.

| Variable | Si falta… |
|----------|-----------|
| `MAIL_USERNAME`, `MAIL_PASSWORD` | No se pueden enviar el formulario de contacto ni el correo de recuperación de contraseña |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | No se pueden subir fotos y vídeos a la galería ni fotos de profesores |
| `REMEMBER_ME_KEY` | Se usa una clave por defecto, válida solo para desarrollo |
| `FRONTEND_BASE_URL` | Se usa `http://localhost:5173` en el enlace del correo de recuperación |

### Cómo definirlas en Windows

**Opción A: de forma permanente (recomendada).** Se ejecuta una vez en PowerShell y queda guardada para tu usuario:

```powershell
setx MAIL_USERNAME "tu_usuario_de_mailtrap"
setx MAIL_PASSWORD "tu_contraseña_de_mailtrap"
setx CLOUDINARY_CLOUD_NAME "tu_cloud_name"
setx CLOUDINARY_API_KEY "tu_api_key"
setx CLOUDINARY_API_SECRET "tu_api_secret"
```

> ⚠️ `setx` no afecta a las terminales que ya están abiertas. Después de ejecutarlo hay que **cerrar y volver a abrir** la terminal (y VS Code, si lanzas la aplicación desde ahí).

**Opción B: solo para la terminal actual.** Desaparecen al cerrarla:

```powershell
$env:MAIL_USERNAME = "tu_usuario_de_mailtrap"
$env:MAIL_PASSWORD = "tu_contraseña_de_mailtrap"
```

### Cómo definirlas en Linux, macOS o Git Bash

```bash
export MAIL_USERNAME="tu_usuario_de_mailtrap"
export MAIL_PASSWORD="tu_contraseña_de_mailtrap"
```

### Dónde conseguir las credenciales

- **Mailtrap**: en *Email Testing → Inboxes → tu bandeja → SMTP Settings*. Es un buzón de pruebas: los correos no llegan a nadie de verdad, se quedan en esa bandeja para revisarlos.
- **Cloudinary**: en el *Dashboard* de tu cuenta aparecen el *cloud name*, la *API key* y el *API secret*.

---

## 4. Arrancar la aplicación

```bash
# Windows (PowerShell o CMD)
mvnw.cmd spring-boot:run

# Linux / macOS / Git Bash
./mvnw spring-boot:run
```

Al arrancar ocurre lo siguiente, en este orden:

```mermaid
sequenceDiagram
    autonumber
    participant SB as Spring Boot
    participant DC as Docker Compose
    participant PG as PostgreSQL 17
    participant H as Hibernate
    participant SQL as data.sql
    participant DS as DataSeeder

    SB->>DC: lee compose.yaml (spring-boot-docker-compose)
    DC->>PG: levanta el contenedor educalba-postgres
    SB->>H: ddl-auto=update
    H->>PG: crea o actualiza las tablas según las entidades
    SB->>SQL: ejecuta data.sql (talleres de ejemplo y carpeta "Nuestra academia")
    SB->>DS: ejecuta DataSeeder al terminar el arranque
    DS->>PG: crea los roles y el administrador inicial si no existen
```

- **Nadie crea las tablas a mano**: Hibernate las genera a partir de las clases `@Entity`.
- **Los datos iniciales no se duplican** al reiniciar: cada `INSERT` de `data.sql` va protegido con `WHERE NOT EXISTS`, y `DataSeeder` comprueba si el administrador ya existe.
- Los datos se guardan en el volumen de Docker `postgres-data`, así que **sobreviven a los reinicios** del contenedor.

---

## 5. Comprobar que funciona

La API queda en `http://localhost:8080/api`. La forma más rápida de comprobarlo es pedir un endpoint público desde el navegador:

```
http://localhost:8080/api/public/workshops
```

Debe devolver un JSON con los talleres de ejemplo.

Para comprobar el login, pide `/api/auth/me` con las credenciales del administrador inicial (definidas en `DataSeeder`). Sin credenciales devuelve `401`; con ellas, el usuario y sus roles.

---

## 6. Conectarse a la base de datos (opcional)

Para mirar las tablas directamente, sin instalar nada más:

```bash
docker exec -it educalba-postgres psql -U educalba -d educalba
```

Algunos comandos útiles dentro de `psql`:

| Comando | Qué hace |
|---------|----------|
| `\dt` | Lista las tablas |
| `\d workshops` | Muestra las columnas de una tabla |
| `SELECT * FROM workshops;` | Consulta los datos |
| `\q` | Sale de `psql` |

---

## 7. Ejecutar los tests

```bash
mvnw.cmd test      # Windows
./mvnw test        # Linux / macOS / Git Bash
```

Docker Desktop debe estar abierto: los tests de integración y de repositorio levantan su propio PostgreSQL temporal con Testcontainers. Más detalles en [Testing](Testing).

---

¿Algo no funciona? Consulta [Solución de problemas](Solución-de-problemas).
