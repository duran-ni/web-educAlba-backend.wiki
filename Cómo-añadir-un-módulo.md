# 🧩 Cómo añadir un módulo

Receta para añadir un recurso nuevo a la API siguiendo las mismas convenciones que el resto del proyecto. Como ejemplo se usa un módulo de **aulas** (`Classroom`) con un CRUD de administración.

> El código va en inglés y los comentarios en español, como en todo el proyecto.

---

## 🗂️ Archivos que hay que crear

Todo va en un mismo paquete, `academy/classroom`:

```
academy/classroom
├── Classroom.java                     # Entidad JPA
├── ClassroomRepository.java           # Acceso a datos
├── ClassroomRequest.java              # DTO de entrada (record + validación)
├── ClassroomResponse.java             # DTO de salida (record)
├── ClassroomNotFoundException.java    # Error 404
├── ClassroomService.java              # Lógica de negocio
└── ClassroomController.java           # Endpoints REST
```

---

## 1. Entidad

```java
// Aula de la academia donde se imparten los talleres
@Entity
@Table(name = "classrooms")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@EqualsAndHashCode(of = "id")
public class Classroom {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private Integer capacity;
}
```

- `@EqualsAndHashCode(of = "id")`: dos entidades son iguales si tienen el mismo id. Sin esto, Lombok compararía todos los campos, incluidas las relaciones, lo que puede provocar bucles y consultas innecesarias.
- Al arrancar, Hibernate crea la tabla `classrooms` automáticamente.

## 2. Repositorio

```java
public interface ClassroomRepository extends JpaRepository<Classroom, Long> {
}
```

`JpaRepository` ya aporta `findAll`, `findById`, `save`, `delete`… Solo hay que añadir métodos si se necesitan consultas propias.

## 3. DTOs

```java
// Datos de entrada para crear o actualizar un aula
public record ClassroomRequest(

    @NotBlank
    String name,

    @NotNull
    @Positive
    Integer capacity
) {
}
```

```java
// Datos de salida de un aula
public record ClassroomResponse(Long id, String name, Integer capacity) {
}
```

## 4. Excepción

```java
// Se lanza cuando se pide un aula que no existe; GlobalExceptionHandler
// lee el @ResponseStatus y responde con un 404
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ClassroomNotFoundException extends RuntimeException {
    public ClassroomNotFoundException(Long id) {
        super("No existe ningun aula con id " + id);
    }
}
```

No hay que tocar `GlobalExceptionHandler`.

## 5. Servicio

```java
@Service
public class ClassroomService {

    private final ClassroomRepository classroomRepository;

    // Inyeccion por constructor: dependencias explicitas y faciles de simular en los tests
    public ClassroomService(ClassroomRepository classroomRepository) {
        this.classroomRepository = classroomRepository;
    }

    @Transactional(readOnly = true)
    public List<ClassroomResponse> getAll() {
        return classroomRepository.findAll().stream()
                .map(this::toResponse)
                .toList();
    }

    @Transactional
    public ClassroomResponse create(ClassroomRequest request) {
        Classroom classroom = Classroom.builder()
                .name(request.name())
                .capacity(request.capacity())
                .build();

        return toResponse(classroomRepository.save(classroom));
    }

    @Transactional
    public void delete(Long id) {
        Classroom classroom = findClassroomOrThrow(id);
        classroomRepository.delete(classroom);
    }

    private Classroom findClassroomOrThrow(Long id) {
        return classroomRepository.findById(id)
                .orElseThrow(() -> new ClassroomNotFoundException(id));
    }

    // Convierte la entidad en el DTO de salida: la entidad nunca sale de la API
    private ClassroomResponse toResponse(Classroom classroom) {
        return new ClassroomResponse(classroom.getId(), classroom.getName(), classroom.getCapacity());
    }
}
```

## 6. Controlador

```java
@RestController
@RequestMapping("/api/admin/classrooms")
public class ClassroomController {

    private final ClassroomService classroomService;

    public ClassroomController(ClassroomService classroomService) {
        this.classroomService = classroomService;
    }

    @GetMapping
    public List<ClassroomResponse> getAll() {
        return classroomService.getAll();
    }

    // 201 Created: se ha creado un recurso nuevo
    @PostMapping
    public ResponseEntity<ClassroomResponse> create(@Valid @RequestBody ClassroomRequest request) {
        ClassroomResponse response = classroomService.create(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    // 204 No Content: borrado correcto, sin cuerpo de respuesta
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        classroomService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

## 7. Seguridad

**No hay que tocar nada.** Como la ruta empieza por `/api/admin/`, ya queda protegida para el rol `ADMINISTRADOR` y exenta de CSRF por las reglas de `SecurityConfiguration`.

- Si el recurso fuera público, iría bajo `/api/public/`.
- Si fuera del panel de la familia, bajo `/api/dashboard/`, obteniendo el usuario con `@AuthenticationPrincipal SecurityUser` en vez de recibir un id.

## 8. Tests

Como mínimo, un test de integración por endpoint con el caso correcto y los de error:

```java
@Import(TestcontainersConfiguration.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ClassroomControllerTest {

    // ... configuracion de MockMvc igual que en el resto de ControllerTest

    @Test
    @DisplayName("Creating a valid classroom returns 201 with the saved data")
    void testCreate_ValidRequest_ReturnsCreated() throws Exception {
        mockMvc.perform(post("/api/admin/classrooms")
                .with(httpBasic(ADMIN_EMAIL, ADMIN_PASSWORD))
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"name\":\"Aula 1\",\"capacity\":12}"))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.name").value("Aula 1"));
    }

    @Test
    @DisplayName("Creating a classroom without a name returns 400")
    void testCreate_BlankName_ReturnsBadRequest() throws Exception { /* ... */ }

    @Test
    @DisplayName("Deleting a classroom that does not exist returns 404")
    void testDelete_UnknownId_ReturnsNotFound() throws Exception { /* ... */ }

    @Test
    @DisplayName("Listing classrooms without a session returns 401")
    void testGetAll_Anonymous_ReturnsUnauthorized() throws Exception { /* ... */ }
}
```

Ejecuta `mvnw.cmd verify` para comprobar que todo pasa y que la cobertura sigue por encima del 70 %.

---

## ✅ Lista de comprobación

- [ ] Paquete propio dentro de `academy` (o `user`)
- [ ] Entidad con `@EqualsAndHashCode(of = "id")`
- [ ] DTOs `record` con Bean Validation en el `Request`
- [ ] Excepciones con `@ResponseStatus`
- [ ] `@Transactional` en las escrituras y `readOnly = true` en las lecturas
- [ ] Ruta bajo `/api/public`, `/api/dashboard` o `/api/admin` según quién la use
- [ ] Tests de integración: caso correcto, validación, 404 y sin sesión
- [ ] Si afecta a los indicadores del administrador, llamar a `dashboardEventsService.notifyChange()` (ver [Tiempo real con SSE](Tiempo-real-con-SSE))
- [ ] Documentar los endpoints en [API REST](API-REST)
- [ ] Una rama `feature/…` y commits atómicos (ver [Flujo de trabajo](Flujo-de-trabajo))
