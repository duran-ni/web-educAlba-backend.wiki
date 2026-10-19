# 📋 Gestión del proyecto

EducAlba es un proyecto individual: he asumido todos los roles, desde la planificación y el diseño hasta el desarrollo del backend y el frontend y el testing. El trabajo se organizó con metodología ágil en **Jira**, en el proyecto **ED — EducAlba**, que agrupa el backend y el frontend.

---

## 📊 Estructura del backlog

| Elemento | Cantidad |
|----------|----------|
| Épicas | **17** |
| Historias de usuario | **59** |
| Tareas y subtareas | **217** (40 tareas + 177 subtareas) |
| Sprints | **3** |

```mermaid
flowchart TB
    E[17 épicas] --> H[59 historias de usuario<br/>con criterios Gherkin]
    E --> T[40 tareas técnicas]
    H --> S[177 subtareas]
    S --> G[1 subtarea = 1 rama + commits atómicos]
```

### Las épicas

| Tipo | Épicas |
|------|--------|
| Técnicas (con tareas) | Configuración e infraestructura · Modelado de datos · Autenticación y seguridad · API REST · Despliegue |
| Funcionales (con historias) | Componentes globales · Inicio · Talleres · Refuerzo · Quiénes somos · Qué hacemos · Galería · Contacto · Registro · Login · Panel del administrador · Panel de la familia |

- Las épicas **técnicas** agrupan trabajo que no se ve directamente en la web (configurar Docker, modelar las entidades, la seguridad…). Se organizan en **tareas**, sin criterios de aceptación.
- Las épicas **funcionales** siguen las vistas de la web: una por pantalla, más una de componentes comunes (cabecera, menú, pie…). Se organizan en **historias de usuario** con sus criterios de aceptación y sus subtareas.

---

## 📝 Historias de usuario

Cada historia sigue el formato **Como… quiero… para…**, y sus criterios de aceptación usan el formato **Gherkin** (*Dado / Cuando / Entonces*), que describe un comportamiento comprobable.

**Ejemplo: Iniciar sesión**

> **Como** usuario registrado, **quiero** iniciar sesión con mi email y contraseña, **para** acceder a mi panel privado.
>
> - **Dado** que estoy en Login, **cuando** introduzco un email y una contraseña correctos y pulso "Entrar a clase", **entonces** accedo a mi panel (de familia o de administración, según mi rol).
> - **Dado** que estoy en Login, **cuando** introduzco credenciales incorrectas, **entonces** veo un mensaje de error y permanezco en la pantalla de Login.
>
> **Subtareas:**
> - Maquetar el formulario de Login.
> - Conectar el envío con el endpoint de autenticación del backend.
> - Redirigir según el rol del usuario tras un login correcto.
> - Mostrar un mensaje de error ante credenciales incorrectas.

Los criterios de aceptación se trasladan después a los tests. Este ejemplo se comprueba en los tests *end-to-end* del login (`e2e/auth/login.spec.js` en el frontend) y en `AuthControllerSecurityTest` en el backend.

---

## 🔄 Cómo se ha trabajado

```mermaid
flowchart LR
    B[Backlog en Jira] --> SP[Sprint]
    SP --> ST[Subtarea]
    ST --> R[Rama de Git]
    R --> C[Commits atómicos + tests]
    C --> D[Fusión en dev]
    D --> M[main al cerrar un bloque estable]
```

- **3 sprints**: el backlog se repartió en tres iteraciones.
- **Cada subtarea es una rama de Git** con sus commits atómicos. Ver [Flujo de trabajo](Flujo-de-trabajo).
- **El backlog no es fijo.** Creció durante el desarrollo con historias nuevas, como la gestión de la galería desde el panel de administración, las carpetas con portada o el soporte de vídeos.
- **Las tareas se cierran** cuando la funcionalidad cumple sus criterios de aceptación y sus tests están en verde.

---

## 💡 Lo aprendido

- Planificar un proyecto completo yo sola: backend y frontend.
- Gestionar Jira de principio a fin: backlog, criterios de aceptación y priorización.
- Resolver yo sola los problemas que iban surgiendo.
- Adaptarme a los cambios que surgen durante el desarrollo: ajustes de estilo al ver el resultado en el navegador y nuevas historias de usuario que no estaban previstas.
