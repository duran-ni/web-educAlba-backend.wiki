# 🖼️ Galería y Cloudinary

La galería permite al administrador organizar **fotos y vídeos en carpetas**, elegir la **portada** de cada carpeta y mostrarlas en la web pública con **paginación**. Los archivos no se guardan en nuestra base de datos ni en nuestro servidor: se suben a **Cloudinary**, y en PostgreSQL solo se guarda su URL.

---

## ☁️ Por qué Cloudinary

| Guardar en el servidor | Guardar en Cloudinary ✅ |
|------------------------|--------------------------|
| Los archivos ocupan disco y se pierden si se recrea el servidor o el contenedor | Almacenamiento externo y permanente |
| Hay que servir los archivos con nuestro propio backend | Cloudinary los sirve desde su CDN, rápido desde cualquier sitio |
| Los vídeos pesan y hay que procesarlos | Detecta y procesa imágenes y vídeos automáticamente |

El cliente se configura una sola vez como *bean* en `CloudinaryConfig`, con las credenciales de las variables de entorno `CLOUDINARY_*`, y se inyecta en los servicios que lo necesitan (`GalleryPhotoService` y `TeacherService`).

---

## ⬆️ Subida de un archivo

`POST /api/admin/gallery` recibe un `multipart/form-data` con tres campos: `image` (el archivo), `caption` (opcional) y `folderId`.

```mermaid
sequenceDiagram
    autonumber
    participant C as GalleryPhotoController
    participant S as GalleryPhotoService
    participant FS as GalleryFolderService
    participant CL as Cloudinary
    participant DB as PostgreSQL

    C->>S: upload(image, caption, folderId)
    S->>FS: findFolderOrThrow(folderId)
    Note right of FS: 404 si la carpeta no existe
    S->>CL: upload(bytes, resource_type: auto)
    CL-->>S: secure_url, public_id, resource_type
    S->>S: resource_type "video" → VIDEO, si no → PHOTO
    S->>DB: save(GalleryPhoto)
    S-->>C: GalleryPhotoResponse (201)
```

Detalles importantes:

- **`resource_type: auto`**: Cloudinary decide por sí mismo si el archivo es una imagen o un vídeo. Así el mismo endpoint sirve para los dos.
- **Se guardan `secure_url` y `public_id`**: la URL (HTTPS) para mostrar el archivo y el identificador para poder borrarlo después.
- **El tipo se traduce a un enum propio** (`GalleryMediaType`) en vez de guardar el texto de Cloudinary. El resto de la aplicación no depende del formato de respuesta de un servicio externo.
- **Límite de 15 MB** por archivo y por petición (`spring.servlet.multipart.*`). El límite por defecto de Spring Boot es 1 MB, que se quedaba corto para las fotos de un móvil y provocaba un error `500`.
- **Varios archivos a la vez**: el frontend llama al endpoint una vez por archivo. Si uno falla, los anteriores ya están guardados.

---

## 🗑️ Borrado

Al borrar una foto (`DELETE /api/admin/gallery/{id}`) el orden importa:

1. Si era la **portada** de su carpeta, se desmarca primero (`clearCoverIfMatches`), para no dejar una referencia rota.
2. Se borra de **Cloudinary**, indicando el `resource_type` correcto: Cloudinary asume `image` por defecto y, si es un vídeo y no se le dice, no lo encuentra.
3. Se borra de la **base de datos**.

Si Cloudinary falla al subir o al borrar, el servicio lanza `GalleryUploadException`, que el gestor global de errores convierte en un **`502 Bad Gateway`**: el error no es nuestro, sino del servicio externo.

Una **carpeta** solo se puede borrar si está vacía; si tiene fotos, `409 Conflict`.

---

## ⭐ Portada de una carpeta

`PUT /api/admin/gallery/folders/{id}/cover` con `{ "photoId": … }`.

- Comprueba que la foto pertenezca a esa carpeta; si no, `400`.
- En la web pública, la portada aparece **siempre la primera** en su carpeta.

---

## 📄 Paginación de la web pública

| Endpoint | Devuelve | Orden |
|----------|----------|-------|
| `GET /api/public/gallery?page=0&size=8` | Carpetas con sus fotos | De la más antigua a la más reciente |
| `GET /api/public/gallery/{id}?page=0&size=8` | Las fotos de una carpeta | De la más reciente a la más antigua, con la portada primero |

`page` empieza en 0 y `size` vale 8 por defecto. Cada respuesta incluye un campo `hasMore` que indica si quedan más páginas. El frontend lo usa para mostrar u ocultar el botón "Cargar más". Se usa `Page.hasNext()` de Spring Data en lugar de devolver el total, porque es todo lo que necesita la interfaz.

### El caso de la portada en la primera página

La portada debe salir la primera, pero las páginas se calculan en la base de datos por fecha. ¿Qué pasa si la portada es una foto antigua que estaría en la página 3?

`placeCoverFirstOnFirstPage` actúa solo sobre la **primera página**:

1. Si la portada ya está entre las fotos de la página, la mueve al principio.
2. Si no está, la pone al principio y **saca la última foto** de la página para mantener el tamaño.

> ⚠️ **Limitación conocida (caso 2):** las páginas se siguen calculando por posición en la base de datos (`offset`), así que la página 2 empieza en la foto número 9. Si la portada es una foto antigua (fuera de las 8 más recientes):
> - la foto número 8, la que se sacó para dejar sitio a la portada, **no aparece en ninguna página**;
> - la portada **aparece dos veces**: al principio y otra vez en la página que le toca por fecha al pulsar "Cargar más".
>
> Los tests unitarios de `GalleryFolderServiceTest` comprueban cada página por separado, pero no la secuencia de varias páginas seguidas, por eso no lo detectan. Una solución sencilla es **excluir la portada de la consulta paginada** (un método de repositorio que filtre `id <> coverId`) y añadirla delante solo en la primera página, aunque esa página tenga una foto más que las demás. Así ninguna foto se salta y la portada no se repite.

---

## 👩‍🏫 Fotos de los profesores

`POST /api/admin/teachers/{id}/photo` usa el mismo Cloudinary con dos diferencias:

- Fuerza `resource_type: image`, porque la foto de un profesor siempre es una imagen.
- Si el profesor ya tenía foto, **borra la antigua de Cloudinary** antes de subir la nueva, y al borrar un profesor también se borra su foto. Así no se acumulan archivos huérfanos.

Los errores de Cloudinary aquí lanzan `TeacherUploadException` (`502`).

---

## 🧪 Tests

Los tests nunca suben archivos de verdad: Cloudinary se sustituye por un *mock* para no depender de internet, no gastar la cuota de la cuenta y poder simular fallos (`502`). Las consultas de paginación y orden se prueban contra PostgreSQL real en `GalleryPhotoRepositoryTest` y `GalleryFolderRepositoryTest`.
