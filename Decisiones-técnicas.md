# 🧠 Decisiones técnicas

Registro de las decisiones importantes del backend: qué se eligió, qué alternativas había y por qué. Cada decisión tiene sus ventajas y también sus costes, que se indican para ser honestos con lo que se ha sacrificado.

---

## 1. Sesión por cookie en lugar de JWT

**Decisión:** login con HTTP Basic una sola vez y, después, sesión de servidor con la cookie `JSESSIONID`.

| Alternativa | Por qué no |
|-------------|-----------|
| JWT guardado en `localStorage` | Accesible desde JavaScript: si se colara un script malicioso (XSS), podría robar el token. Además, un JWT no se puede invalidar antes de que caduque sin montar una lista negra |
| HTTP Basic en cada petición | La contraseña viajaría en todas las peticiones y el frontend tendría que guardarla en algún sitio |

**Ventajas:** la cookie es `HttpOnly`, el logout invalida la sesión al instante y Spring Security lo soporta sin librerías extra.

**Costes:** el servidor guarda estado (la sesión). Para escalar a varias instancias habría que compartir las sesiones, por ejemplo con Spring Session y Redis.

---

## 2. Server-Sent Events para el tiempo real

**Decisión:** SSE con `SseEmitter`. Comparativa completa en [Tiempo real con SSE](Tiempo-real-con-SSE).

**En resumen:** solo hace falta comunicación del servidor al cliente; SSE es HTTP normal, viaja con la cookie de sesión y el navegador reconecta solo. WebSockets habría sido excesivo y el *polling*, ineficiente.

---

## 3. Testcontainers en lugar de H2

**Decisión:** los tests de integración y de repositorio usan un PostgreSQL real en Docker.

**Por qué:** H2 imita a PostgreSQL pero no se comporta exactamente igual. Probar contra el motor real evita sorpresas.

**Coste:** los tests tardan más en arrancar y necesitan Docker abierto.

---

## 4. `ddl-auto=update` + `data.sql` en lugar de migraciones

**Decisión:** Hibernate genera el esquema a partir de las entidades, y `data.sql` + `DataSeeder` cargan los datos iniciales.

**Por qué:** en un proyecto en desarrollo, con el modelo cambiando a menudo, evita escribir una migración por cada cambio.

**Coste:** `update` no borra ni renombra columnas (ver el caso real al final de [Modelo de datos](Modelo-de-datos)). Antes de ir a producción habría que pasar a **Flyway** con `ddl-auto=validate`.

---

## 5. Organización por funcionalidad

**Decisión:** un paquete por área (`workshop`, `gallery`, `student`…) con todas sus capas dentro, en lugar de un paquete por capa (`controllers`, `services`…).

**Por qué:** todo lo relacionado con una funcionalidad está junto, cada módulo es casi independiente y la estructura coincide con las épicas de Jira.

---

## 6. DTOs con `record`

**Decisión:** la API nunca devuelve entidades; cada módulo tiene sus `Request` y `Response` como `record`.

**Por qué:** no se filtran datos sensibles (como el hash de la contraseña), se evitan bucles infinitos al convertir a JSON relaciones en las dos direcciones, y el contrato de la API no depende del esquema de la base de datos. Los `record` son inmutables y muy concisos.

**Coste:** hay que escribir la conversión (`toResponse`) a mano en cada servicio. Con el tamaño actual del proyecto es asumible; si creciera mucho, una librería de mapeo como MapStruct podría generarla automáticamente.

---

## 7. Patrón Facade para las contraseñas

**Decisión:** los servicios no usan BCrypt ni Base64 directamente, sino las fachadas `IEncryptFacade` y `IDecryptFacade`.

**Por qué:** si se cambia el algoritmo, solo se toca la configuración. Detalle en [Arquitectura](Arquitectura#-patrón-facade-para-las-contraseñas).

---

## 8. Cloudinary para los archivos

**Decisión:** las fotos y vídeos se guardan en Cloudinary y en la base de datos solo su URL y su `public_id`.

**Por qué:** no ocupan disco del servidor, no se pierden al recrear un contenedor, se sirven desde una CDN y Cloudinary detecta y procesa los vídeos. Detalle en [Galería y Cloudinary](Galería-y-Cloudinary).

**Coste:** dependencia de un servicio externo; por eso sus fallos se traducen a un `502` claro y en los tests se sustituye por un *mock*.

---

## 9. Integridad delegada en la base de datos

**Decisión:** para impedir borrar un taller con inscripciones (o un alumno, o una carpeta con fotos) no se consulta antes; se intenta borrar y se traduce el error de clave foránea a un `409`.

**Por qué:** la base de datos es la única que puede garantizarlo de verdad. Una comprobación previa podría quedar desfasada si otra petición inserta algo entre la consulta y el borrado.

---

## 10. Spring Boot Docker Compose

**Decisión:** la dependencia `spring-boot-docker-compose` levanta PostgreSQL automáticamente al arrancar la aplicación.

**Por qué:** "cero fricción" para quien clona el proyecto: no hace falta acordarse de ejecutar `docker compose up` ni configurar la conexión, Spring Boot la detecta sola.
