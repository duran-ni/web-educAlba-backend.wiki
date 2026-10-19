# 🔮 Limitaciones y próximos pasos

Lo que queda por hacer y lo que se sabe que se puede mejorar. Documentarlo forma parte de un trabajo honesto: así cualquiera que continúe el proyecto sabe por dónde empezar.

---

## 🚀 Próximos pasos

| Prioridad | Tarea | Detalle |
|-----------|-------|---------|
| 1 | **Despliegue** | Publicar el backend y la base de datos en la nube y añadir el dominio de producción a la configuración de CORS |
| 2 | **Interfaz para el resto de módulos** | La API de materiales, notas, avisos y agenda ya está hecha y probada; falta su interfaz en el frontend |
| 3 | **Subida real de archivos para los materiales** | Ahora un material guarda solo su nombre, tamaño y ruta; habría que subir el archivo (por ejemplo, a Cloudinary, como la galería) |
| 4 | **Avisos por correo a las familias** | Enviar un email cuando se publique un aviso |

---

## ⚠️ Limitaciones conocidas

### Funcionales

| Limitación | Dónde | Posible solución |
|------------|-------|------------------|
| Si la portada de una carpeta es una foto antigua, la octava foto más reciente no aparece en ninguna página y la portada sale dos veces al pulsar "Cargar más" | `GalleryFolderService.placeCoverFirstOnFirstPage` | Excluir la portada de la consulta paginada y añadirla solo delante de la primera página. Detalle en [Galería y Cloudinary](Galería-y-Cloudinary#-paginación-de-la-web-pública) |
| Si el correo no está configurado, el formulario de contacto y la recuperación de contraseña responden `500`. En la recuperación, eso permitiría distinguir un email registrado (`500`) de uno que no lo está (`204`) | `ContactMessageService`, `PasswordResetService` | Enviar el correo de forma asíncrona (`@Async`) o capturar el error de envío y registrarlo sin cambiar la respuesta |

### Técnicas

| Limitación | Por qué importa | Posible solución |
|------------|-----------------|------------------|
| `ddl-auto=update` en lugar de migraciones | No borra ni renombra columnas, y en producción no se debe dejar que Hibernate modifique el esquema | Flyway con `ddl-auto=validate` |
| Excepciones de CSRF en `/api/admin/**` y `/api/public/**` | Simplifica la SPA, pero deja esas rutas protegidas solo por CORS y por la política de la cookie | `CookieCsrfTokenRepository` y enviar el token en una cabecera desde el frontend |
| CORS solo para `http://localhost:5173` | Al desplegar, el frontend real no podría llamar a la API | Leer los orígenes permitidos de una variable de entorno |
| Conexiones SSE guardadas en memoria | Con varias instancias del backend, un cambio en una no avisaría a los administradores conectados a otra | Mensajería compartida, como Redis Pub/Sub |
| Sesiones en memoria del servidor | Mismo problema al escalar a varias instancias | Spring Session con Redis o JDBC |
| Tests con `postgres:latest` y desarrollo con `postgres:17` | Una versión nueva de PostgreSQL podría cambiar los resultados de los tests sin avisar | Fijar `postgres:17` en `TestcontainersConfiguration` |
| No hay tests del `403` | Se prueba el `401` sin sesión, pero no que una familia no pueda entrar en `/api/admin/**` | Un test por zona protegida autenticándose con el rol equivocado |

---

## ✅ Ya resuelto durante el desarrollo

Problemas que aparecieron y quedaron solucionados, como referencia:

- **Fotos del móvil de más de 1 MB daban error `500`**: se subió el límite de subida a 15 MB.
- **Columnas de `enrollments` con nombres mezclados en español e inglés**: se renombraron en inglés y se regeneró la tabla (ver [Modelo de datos](Modelo-de-datos)).
- **Borrar una foto que era portada dejaba una referencia rota**: ahora se desmarca la portada antes de borrar la foto.
- **Borrar vídeos de Cloudinary**: Cloudinary busca imágenes por defecto, así que hay que indicar `resource_type: video` al borrar. Por eso se guarda el tipo de cada archivo (`PHOTO` o `VIDEO`).
- **El token de recuperación caducado no se borraba**: se elimina en su propia transacción (`REQUIRES_NEW`) para que no se deshaga junto con el error.
