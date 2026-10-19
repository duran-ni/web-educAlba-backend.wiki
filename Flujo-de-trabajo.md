# 🔄 Flujo de trabajo

Cómo se ha organizado el desarrollo: planificación en Jira, control de versiones con Git y comprobación automática con GitHub Actions.

---

## 📋 Planificación en Jira

El proyecto se gestionó con metodología ágil en Jira, asumiendo en solitario los papeles de *Product Owner*, diseño, desarrollo y QA.

| Nivel | Cantidad | Ejemplo |
|-------|----------|---------|
| Épicas | 17 | Infraestructura, seguridad, una por cada vista de la web… |
| Historias de usuario | 59 | Con criterios de aceptación en formato Gherkin (*Dado / Cuando / Entonces*) |
| Tareas y subtareas | 217 | Cada subtarea es una unidad de trabajo pequeña |
| Sprints | 3 | |

Cada subtarea se corresponde con **una rama** y sus **commits atómicos**.

---

## 🌿 Ramas

```mermaid
gitGraph
    commit id: "inicio"
    branch dev
    checkout dev
    commit id: "integración"
    branch feature/gallery-folders
    checkout feature/gallery-folders
    commit id: "feat: entidad"
    commit id: "feat: endpoints"
    commit id: "test: integración"
    checkout dev
    merge feature/gallery-folders
    branch feature/gallery-folder-cover
    checkout feature/gallery-folder-cover
    commit id: "feat: portada"
    commit id: "test: portada"
    checkout dev
    merge feature/gallery-folder-cover
    checkout main
    merge dev id: "versión estable"
```

| Rama | Para qué | Se sube a GitHub |
|------|----------|------------------|
| `main` | Código estable, con todos los tests en verde | Sí |
| `dev` | Integración: aquí se fusiona cada tarea terminada | Sí |
| `feature/…`, `fix/…`, `test/…`, `refactor/…`, `docs/…`, `chore/…` | Una rama por tarea, con el prefijo según el tipo de trabajo (por ejemplo `feature/gallery-folder-cover` o `docs/backend-readme`) | No: viven solo en local y se borran al fusionarlas |

### El ciclo de una tarea

```bash
# 1. Partir de dev y crear la rama de la tarea
git checkout dev
git checkout -b feature/teacher-photo-upload

# 2. Trabajar en commits atómicos: un cambio lógico por commit
git add src/main/java/.../TeacherController.java
git commit -m "feat(teacher): add photo upload endpoint to TeacherController"

git add src/test/java/.../TeacherControllerTest.java
git commit -m "test(teacher): add integration tests for the photo upload endpoint"

# 3. Fusionar en dev y subir
git checkout dev
git merge feature/teacher-photo-upload
git push origin dev

# 4. Borrar la rama local, ya fusionada
git branch -d feature/teacher-photo-upload
```

Como es un proyecto individual, nadie más sube cambios a `dev`, así que no hace falta un `git pull` antes de fusionar. Y como las ramas de tarea nunca se suben, tampoco hay que borrarlas en el remoto.

### Pasar a `main`

Cuando `dev` tiene un conjunto de funcionalidades terminadas y todos los tests en verde:

```bash
git checkout main
git merge dev
git push origin main
git checkout dev
```

---

## ✍️ Conventional Commits

Todos los mensajes siguen el formato [Conventional Commits](https://www.conventionalcommits.org/es/), en inglés:

```
<tipo>(<módulo opcional>): <descripción en imperativo>
```

| Tipo | Cuándo | Ejemplo real del repositorio |
|------|--------|------------------------------|
| `feat` | Funcionalidad nueva | `feat(teacher): add photo upload endpoint to TeacherController` |
| `test` | Añadir o cambiar tests | `test(teacher): add Cloudinary photo unit tests to TeacherServiceTest` |
| `fix` | Corregir un error | `fix(gallery): increase multipart upload size limit to support phone photos` |
| `refactor` | Mejorar el código sin cambiar lo que hace | `refactor: rename enrollment foreign key columns to English` |
| `docs` | Documentación | `docs: update README with current features, diagrams and test stats` |
| `build` | Dependencias y configuración de la compilación | `build: add JaCoCo with 70% minimum line coverage check` |
| `ci` | Integración continua | `ci: setup GitHub Actions pipeline for backend` |
| `chore` | Mantenimiento | `chore: update Java version in test classes` |

En el repositorio del backend hay más de 300 commits; la mayoría son `feat` y `test`, porque cada funcionalidad se acompaña de sus tests.

---

## 🤖 Integración continua

El workflow `.github/workflows/ci.yml` se ejecuta en cada `push` y *pull request* hacia `main` y `dev`:

```mermaid
flowchart LR
    A[push a dev o main] --> B[Instalar JDK 25<br/>Temurin + caché Maven]
    B --> C[./mvnw test<br/>203 tests con Testcontainers]
    C --> D[./mvnw package<br/>genera el .jar]
    C -- falla --> X[❌ Aviso en GitHub]
```

Si algún test falla, GitHub marca el commit con una ❌ y el problema se ve antes de pasar el código a `main`.

> ℹ️ Es **integración continua (CI)**, no despliegue continuo (CD): el workflow comprueba y empaqueta, pero todavía no publica la aplicación en ningún servidor.
