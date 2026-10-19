# 📐 Diagramas

Todos los diagramas técnicos del proyecto. Los de base de datos, clases y secuencia están escritos en **Mermaid**, así que GitHub los dibuja a partir del texto y se actualizan editando la página. Los de casos de uso y entidad-relación se hicieron en **draw.io** y se muestran como imagen.

| Diagrama | Qué muestra |
|----------|-------------|
| [Casos de uso](#-diagrama-de-casos-de-uso) | Qué puede hacer cada actor |
| [Entidad-relación (Chen)](#-diagrama-entidad-relación-chen) | El modelo conceptual: entidades, atributos y relaciones |
| [Base de datos (pata de gallo)](#️-diagrama-de-base-de-datos) | Las tablas reales con sus columnas y claves |
| [Clases](#-diagrama-de-clases) | El modelo de dominio y las capas de un módulo |
| [Secuencia](#-diagramas-de-secuencia) | Login, inscripción pública, tiempo real y subida a la galería |

La explicación de cada tabla y relación está en [Modelo de datos](Modelo-de-datos).

---

## 🎭 Diagrama de casos de uso

Qué puede hacer cada actor en la aplicación. `Familia` y `Administrador` heredan de `Visitante`, así que también pueden usar todo lo público.

![Diagrama de casos de uso](https://raw.githubusercontent.com/duran-ni/web-educAlba-backend/main/assets/images/diagrama-casos-de-uso.png)

---

## 🔷 Diagrama entidad-relación (Chen)

Modelo conceptual en notación Chen: entidades (rectángulos), atributos (elipses, con la clave primaria subrayada) y relaciones (rombos) con su cardinalidad. La inscripción aparece como la relación N:M `se inscribe` entre `Student` y `Workshop`, con sus propios atributos.

![Diagrama entidad-relación en notación Chen](https://raw.githubusercontent.com/duran-ni/web-educAlba-backend/main/assets/images/diagrama-entidad-relacion-chen.png)

---

## 🗄️ Diagrama de base de datos

Esquema relacional con las tablas, columnas y claves, en notación pata de gallo (_crow's foot_).

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : tiene
    ROLES ||--o{ USER_ROLES : "asignado a"
    USERS ||--o| STUDENTS : "cuenta de"
    USERS ||--o| PASSWORD_RESET_TOKENS : solicita
    STUDENTS ||--o{ ENROLLMENTS : "se inscribe"
    WORKSHOPS ||--o{ ENROLLMENTS : recibe
    WORKSHOPS ||--o{ AGENDA_EVENTS : genera
    STUDENTS ||--o{ MATERIALS : "tiene asignado"
    STUDENTS ||--o{ NOTES : recibe
    USERS ||--o{ NOTES : escribe
    USERS ||--o{ ANNOUNCEMENTS : publica
    GALLERY_FOLDERS ||--o{ GALLERY_PHOTOS : contiene
    GALLERY_FOLDERS }o--o| GALLERY_PHOTOS : "portada"

    USERS {
        bigint id PK
        varchar email
        varchar password
        boolean enabled
    }
    ROLES {
        bigint id PK
        varchar name
    }
    USER_ROLES {
        bigint user_id PK,FK
        bigint role_id PK,FK
    }
    PASSWORD_RESET_TOKENS {
        bigint id PK
        varchar token
        timestamp expires_at
        bigint user_id FK
    }
    STUDENTS {
        bigint id PK
        varchar first_name
        varchar last_name
        varchar service_of_interest
        int age
        varchar phone
        varchar educational_stage "INFANTIL | PRIMARIA | ESO"
        varchar status "PENDING | ACTIVE"
        bigint user_id FK "nullable"
    }
    WORKSHOPS {
        bigint id PK
        varchar name
        varchar description
        date date
        time time
        varchar recommended_age
        varchar room
        boolean active
    }
    ENROLLMENTS {
        bigint id PK
        bigint student_id FK
        bigint workshop_id FK
        date enrollment_date
        varchar progress
    }
    AGENDA_EVENTS {
        bigint id PK
        date date
        time time
        varchar activity
        varchar room
        bigint workshop_id FK "nullable"
    }
    MATERIALS {
        bigint id PK
        varchar name
        varchar subject
        bigint file_size
        varchar file_path
        bigint student_id FK
    }
    NOTES {
        bigint id PK
        varchar content
        date date
        boolean pinned
        bigint student_id FK
        bigint author_id FK
    }
    ANNOUNCEMENTS {
        bigint id PK
        varchar title
        varchar content
        date date
        bigint author_id FK
    }
    GALLERY_FOLDERS {
        bigint id PK
        varchar name
        timestamp created_at
        bigint cover_photo_id FK "nullable"
    }
    GALLERY_PHOTOS {
        bigint id PK
        varchar image_url
        varchar public_id
        varchar media_type "PHOTO | VIDEO"
        varchar caption
        timestamp uploaded_at
        bigint folder_id FK
    }
    TEACHERS {
        bigint id PK
        varchar name
        varchar specialty
        varchar photo_url "nullable"
        varchar photo_public_id "nullable"
    }
    CONTACT_MESSAGES {
        bigint id PK
        varchar name
        varchar email
        varchar subject
        varchar message
        timestamp sent_at
    }
    INTEREST_SUBMISSIONS {
        bigint id PK
        varchar student_name
        varchar course_to_reinforce
        timestamp submitted_at
    }
```

> `TEACHERS`, `CONTACT_MESSAGES` e `INTEREST_SUBMISSIONS` son tablas independientes: no dependen de ningún usuario. Las fotos de la galería pertenecen siempre a una carpeta, y cada carpeta puede señalar una de sus fotos como portada.

---

## 🧩 Diagrama de clases

### Modelo de dominio (entidades JPA)

```mermaid
classDiagram
    direction LR

    class UserEntity {
        -Long id
        -String email
        -String password
        -boolean enabled
        -Set~RoleEntity~ roles
    }
    class RoleEntity {
        -Long id
        -String name
    }
    class PasswordResetToken {
        -Long id
        -String token
        -LocalDateTime expiresAt
        -UserEntity user
    }
    class Student {
        -Long id
        -String firstName
        -String lastName
        -String serviceOfInterest
        -Integer age
        -String phone
        -EducationalStage educationalStage
        -StudentStatus status
        -UserEntity user
    }
    class EducationalStage {
        <<enumeration>>
        INFANTIL
        PRIMARIA
        ESO
    }
    class StudentStatus {
        <<enumeration>>
        PENDING
        ACTIVE
    }
    class Workshop {
        -Long id
        -String name
        -String description
        -LocalDate date
        -LocalTime time
        -String recommendedAge
        -String room
        -boolean active
    }
    class Enrollment {
        -Long id
        -Student student
        -Workshop workshop
        -LocalDate enrollmentDate
        -String progress
    }
    class AgendaEvent {
        -Long id
        -LocalDate date
        -LocalTime time
        -String activity
        -String room
        -Workshop workshop
    }
    class Material {
        -Long id
        -String name
        -String subject
        -Long fileSize
        -String filePath
        -Student student
    }
    class Note {
        -Long id
        -String content
        -LocalDate date
        -boolean pinned
        -Student student
        -UserEntity author
    }
    class Announcement {
        -Long id
        -String title
        -String content
        -LocalDate date
        -UserEntity author
    }
    class GalleryFolder {
        -Long id
        -String name
        -LocalDateTime createdAt
        -GalleryPhoto coverPhoto
    }
    class GalleryPhoto {
        -Long id
        -String imageUrl
        -String publicId
        -GalleryMediaType mediaType
        -String caption
        -LocalDateTime uploadedAt
        -GalleryFolder folder
    }
    class GalleryMediaType {
        <<enumeration>>
        PHOTO
        VIDEO
    }
    class Teacher {
        -Long id
        -String name
        -String specialty
        -String photoUrl
        -String photoPublicId
    }

    UserEntity "*" --> "*" RoleEntity : roles
    PasswordResetToken "0..1" --> "1" UserEntity
    Student "0..1" --> "0..1" UserEntity : user
    Student --> EducationalStage
    Student --> StudentStatus
    Enrollment "*" --> "1" Student
    Enrollment "*" --> "1" Workshop
    AgendaEvent "*" --> "0..1" Workshop
    Material "*" --> "1" Student
    Note "*" --> "1" Student
    Note "*" --> "1" UserEntity : author
    Announcement "*" --> "1" UserEntity : author
    GalleryPhoto "*" --> "1" GalleryFolder : folder
    GalleryFolder "*" --> "0..1" GalleryPhoto : coverPhoto
    GalleryPhoto --> GalleryMediaType
```

### Capas y seguridad (ejemplo con el módulo de talleres)

Todos los módulos siguen la misma estructura que `workshop`.

```mermaid
classDiagram
    direction TB

    class WorkshopController {
        <<RestController>>
        +getAll() List~WorkshopResponse~
        +getById(Long id) WorkshopResponse
        +create(WorkshopRequest) WorkshopResponse
        +update(Long id, WorkshopRequest) WorkshopResponse
        +delete(Long id)
    }
    class PublicWorkshopController {
        <<RestController>>
        +getAllActive() List~WorkshopResponse~
        +getNext() ResponseEntity~WorkshopResponse~
    }
    class WorkshopService {
        <<Service>>
        +getAll() List~WorkshopResponse~
        +getById(Long id) WorkshopResponse
        +create(WorkshopRequest) WorkshopResponse
        +update(Long id, WorkshopRequest) WorkshopResponse
        +delete(Long id)
        +getNextUpcoming() Optional~WorkshopResponse~
        +getAllActive() List~WorkshopResponse~
    }
    class WorkshopRepository {
        <<interface>>
    }
    class JpaRepository {
        <<interface>>
    }
    class DashboardEventsService {
        <<Service>>
        +subscribe() SseEmitter
        +notifyChange()
    }
    class WorkshopRequest {
        <<record>>
    }
    class WorkshopResponse {
        <<record>>
    }

    WorkshopController --> WorkshopService
    PublicWorkshopController --> WorkshopService
    WorkshopService --> WorkshopRepository
    WorkshopService --> DashboardEventsService : notifica cambios
    WorkshopRepository --|> JpaRepository : Workshop, Long
    WorkshopController ..> WorkshopRequest
    WorkshopController ..> WorkshopResponse

    class SecurityUser {
        +getUsername() String
        +getPassword() String
        +getAuthorities() Collection
        +getUser() UserEntity
    }
    class UserDetails {
        <<interface>>
    }
    class JpaUserDetailsService {
        +loadUserByUsername(String) UserDetails
    }
    class UserDetailsService {
        <<interface>>
    }
    SecurityUser ..|> UserDetails
    JpaUserDetailsService ..|> UserDetailsService
    JpaUserDetailsService ..> SecurityUser : crea

    class IEncryptFacade {
        <<interface>>
        +encode(String type, String data) String
    }
    class IDecryptFacade {
        <<interface>>
        +decode(String type, String data) String
    }
    class EncryptFacade
    class DecryptFacade
    class BcryptSystem {
        +encode(String data) String
    }
    class Base64System {
        +decode(String data) String
    }
    EncryptFacade ..|> IEncryptFacade
    DecryptFacade ..|> IDecryptFacade
    EncryptFacade --> BcryptSystem
    DecryptFacade --> Base64System
```

---

## 🔁 Diagramas de secuencia

Cómo colaboran frontend, backend y servicios externos en los cuatro flujos principales.

### 1. Inicio de sesión (HTTP Basic + sesión por cookie)

```mermaid
sequenceDiagram
    autonumber
    actor U as Familia / Administrador
    participant LF as LoginForm.vue
    participant ST as authStore (Pinia)
    participant SV as services/auth.js
    participant SEC as Spring Security
    participant UDS as JpaUserDetailsService
    participant DB as PostgreSQL
    participant AC as AuthController

    U->>LF: email, contraseña y "recordarme"
    LF->>ST: login(credentials)
    ST->>SV: login(credentials)
    SV->>SEC: GET /api/auth/me (Authorization: Basic)
    SEC->>UDS: loadUserByUsername(email)
    UDS->>DB: findByEmail(email)
    DB-->>UDS: UserEntity
    UDS-->>SEC: SecurityUser
    SEC->>SEC: compara la contraseña con BCrypt
    alt credenciales correctas
        SEC->>AC: me(securityUser)
        AC-->>SV: 200 UserSummaryResponse + cookie JSESSIONID (y remember-me)
        SV-->>ST: id, email y roles
        ST-->>LF: usuario guardado en la store
        LF->>LF: router.push a /admin o /dashboard según el rol
    else credenciales incorrectas
        SEC-->>SV: 401 sin cabecera WWW-Authenticate
        SV-->>LF: error
        LF-->>U: "Usuario o contraseña incorrectos."
    end
```

### 2. Inscripción pública a un taller

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitante
    participant WF as WorkshopEnrollmentForm.vue
    participant SV as services/enrollments.js
    participant C as PublicEnrollmentController
    participant S as EnrollmentService
    participant DB as PostgreSQL
    participant EV as DashboardEventsService

    V->>WF: nombre, edad, teléfono y talleres elegidos
    WF->>WF: valida los campos
    WF->>SV: submitEnrollment(payload)
    SV->>C: POST /api/public/enrollments
    C->>C: valida PublicEnrollmentRequest (@Valid)
    C->>S: createPublic(request)
    S->>DB: save(Student)
    loop por cada taller elegido
        S->>DB: findById(workshopId)
        S->>DB: save(Enrollment)
    end
    S->>EV: notifyChange()
    S-->>C: List<EnrollmentResponse>
    C-->>SV: 201 Created
    SV-->>WF: inscripciones creadas
    WF-->>V: mensaje de éxito
```

### 3. Indicadores del panel de administración en tiempo real (Server-Sent Events)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant V as AdminDashboardView.vue
    participant CO as useDashboardSummaryStream
    participant DC as DashboardController
    participant DS as DashboardService
    participant EV as DashboardEventsService
    participant WS as WorkshopService / EnrollmentService

    A->>V: abre /admin
    V->>DC: GET /api/admin/dashboard/summary
    DC->>DS: getSummary()
    DS-->>V: alumnos inscritos y talleres activos
    V->>CO: useDashboardSummaryStream(loadSummary)
    CO->>DC: EventSource GET /api/admin/dashboard/summary/stream
    DC->>EV: subscribe()
    EV-->>CO: conexión SSE abierta (SseEmitter)
    Note over A,WS: Alguien crea o borra un taller, o se inscribe un alumno
    WS->>EV: notifyChange()
    EV-->>CO: evento "summary-changed"
    CO->>V: loadSummary()
    V->>DC: GET /api/admin/dashboard/summary
    DC-->>V: indicadores actualizados, sin recargar la página
    A->>V: sale del panel
    CO->>CO: onUnmounted → eventSource.close()
```

### 4. Subida de fotos y vídeos a la galería (Cloudinary)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant F as GalleryPhotoUploadForm.vue
    participant SV as services/gallery.js
    participant C as GalleryPhotoController
    participant S as GalleryPhotoService
    participant FS as GalleryFolderService
    participant CL as Cloudinary
    participant DB as PostgreSQL

    A->>F: elige una carpeta y uno o varios archivos
    loop por cada archivo
        F->>SV: uploadGalleryPhoto({ image, caption, folderId })
        SV->>C: POST /api/admin/gallery (multipart/form-data)
        C->>S: upload(image, caption, folderId)
        S->>FS: findFolderOrThrow(folderId)
        S->>CL: upload(bytes, resource_type: auto)
        CL-->>S: secure_url, public_id y resource_type
        S->>S: resolveMediaType → PHOTO o VIDEO
        S->>DB: save(GalleryPhoto)
        C-->>F: 201 GalleryPhotoResponse
        F->>F: emit("photo-uploaded")
    end
    opt si falla la subida de un archivo
        F-->>A: aviso de error, se detiene la subida y los archivos ya subidos se mantienen
    end
```
