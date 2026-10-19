# 🧯 Solución de problemas

Errores frecuentes al arrancar o desarrollar el backend, y cómo resolverlos.

---

## Al arrancar

### ❌ La aplicación no arranca: error de conexión con Docker o con la base de datos

**Causa:** Docker Desktop no está abierto. `spring-boot-docker-compose` necesita Docker para levantar PostgreSQL.

**Solución:** abre Docker Desktop, espera a que indique que está en marcha y vuelve a arrancar la aplicación.

### ❌ `Port 5432 is already in use` o el contenedor no puede arrancar

**Causa:** otro PostgreSQL (instalado en el equipo o de otro proyecto) ya está usando el puerto 5432.

**Solución:** detén el otro servicio o contenedor. Para ver qué contenedores están en marcha:

```bash
docker ps
```

### ❌ `Port 8080 was already in use`

**Causa:** ya hay otra instancia del backend en marcha (por ejemplo, en otra terminal o en VS Code).

**Solución:** ciérrala, o busca el proceso que usa el puerto y termínalo:

```powershell
netstat -ano | findstr :8080
taskkill /PID <número_de_proceso> /F
```

### ❌ `mvnw` no se reconoce como comando

**Causa:** en Windows, PowerShell no ejecuta archivos de la carpeta actual sin `.\` delante.

**Solución:** usa `.\mvnw.cmd spring-boot:run` en PowerShell, o `mvnw.cmd spring-boot:run` en CMD.

---

## Base de datos

### ❌ He renombrado o borrado un campo de una entidad y la columna antigua sigue en la tabla

**Causa:** `ddl-auto=update` solo añade columnas, nunca las borra ni las renombra.

**Solución:** borra la tabla para que Hibernate la vuelva a crear al arrancar (se pierden sus datos):

```bash
docker exec -it educalba-postgres psql -U educalba -d educalba
```

```sql
DROP TABLE nombre_de_la_tabla;
```

Si la tabla tiene otras que dependen de ella, PostgreSQL no dejará borrarla. Más contexto en [Modelo de datos](Modelo-de-datos).

### ❌ Quiero empezar con la base de datos vacía

Borra el contenedor **y su volumen** (se pierden todos los datos) y arranca de nuevo:

```bash
docker compose down -v
```

Al arrancar, Hibernate recrea las tablas, y `data.sql` y `DataSeeder` vuelven a cargar los datos iniciales.

---

## Funcionalidades

### ❌ El formulario de contacto o "He olvidado mi contraseña" devuelve `500`

**Causa:** faltan las variables `MAIL_USERNAME` y `MAIL_PASSWORD`, o son incorrectas. El envío del correo falla y, como va dentro de la misma transacción, tampoco se guarda el mensaje.

**Solución:** define las variables (ver [Guía de instalación](Guía-de-instalación#3-variables-de-entorno)) y **reinicia la terminal** si usaste `setx`.

> ℹ️ En "He olvidado mi contraseña" el correo solo se intenta enviar si el email existe. Por eso, con el correo mal configurado, un email registrado devuelve `500` y uno no registrado devuelve `204`. Con el correo bien configurado, los dos devuelven `204`.

### ❌ Subir una foto o un vídeo devuelve `502 Bad Gateway`

**Causa:** Cloudinary rechazó la petición. Casi siempre es porque faltan las variables `CLOUDINARY_*` o son incorrectas.

**Solución:** revisa las tres variables en el *Dashboard* de Cloudinary y reinicia la terminal.

### ❌ Subir un archivo grande devuelve un error

**Causa:** el límite es de **15 MB** por archivo y por petición.

**Solución:** reduce el tamaño del archivo. Si hiciera falta más, se cambian `spring.servlet.multipart.max-file-size` y `max-request-size` en `application.properties`.

### ❌ No puedo borrar un taller, un alumno o una carpeta: `409 Conflict`

**No es un error**, es una protección: el taller o el alumno tiene inscripciones, o la carpeta tiene fotos. Borra antes lo que depende de él.

---

## Tests

### ❌ Los tests fallan al arrancar con un error de Docker o de Testcontainers

**Causa:** Docker Desktop no está abierto.

**Solución:** ábrelo y vuelve a lanzar los tests. Los unitarios sí funcionan sin Docker; los de integración y de repositorio, no.

### ❌ `mvnw verify` falla aunque todos los tests pasan

**Causa:** la cobertura de líneas ha bajado del 70 % y la regla de JaCoCo hace fallar el *build*.

**Solución:** abre `target/site/jacoco/index.html`, busca el código en rojo y añade los tests que faltan.

### ❌ Los tests tardan mucho la primera vez

Es normal: Testcontainers tiene que descargar la imagen de PostgreSQL. Las siguientes ejecuciones la reutilizan.
