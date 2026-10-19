# 🎓 Wiki del backend de EducAlba

Bienvenida a la documentación del backend de **EducAlba**, la plataforma web de una academia de refuerzo escolar y talleres infantiles. Es una API REST con **Spring Boot 4.1** y **Java 25** que usa **PostgreSQL 17** en Docker, **Spring Security** con sesión por cookie, **Cloudinary** para la galería y **Mailtrap** para los correos.

El [README](https://github.com/duran-ni/web-educAlba-backend#readme) es un resumen del proyecto. **Aquí está toda la documentación**: instalación, API, diagramas, seguridad, tests y decisiones técnicas.

---

## 📚 Contenido

| Página | Qué encontrarás |
|--------|-----------------|
| [Guía de instalación](Guía-de-instalación) | Requisitos, variables de entorno, arranque y comprobaciones |
| [Gestión del proyecto](Gestión-del-proyecto) | Jira: épicas, historias de usuario con criterios Gherkin, tareas y sprints |
| [Arquitectura](Arquitectura) | Tecnologías, organización por módulos, capas, DTOs, patrón Facade y gestión de errores |
| [Modelo de datos](Modelo-de-datos) | Las 16 tablas, sus relaciones, enumerados y datos iniciales |
| [Diagramas](Diagramas) | Casos de uso, entidad-relación (Chen), base de datos, clases y secuencia |
| [API REST](API-REST) | Todos los endpoints, con ejemplos de petición y respuesta |
| [Seguridad](Seguridad) | Login HTTP Basic con sesión, roles, remember-me, CORS, CSRF y recuperación de contraseña |
| [Tiempo real con SSE](Tiempo-real-con-SSE) | Cómo se actualizan solos los indicadores del panel de administración |
| [Galería y Cloudinary](Galería-y-Cloudinary) | Subida de fotos y vídeos, portadas y paginación |
| [Testing](Testing) | Estrategia de tests, Testcontainers y cobertura con JaCoCo |
| [Cómo añadir un módulo](Cómo-añadir-un-módulo) | Receta para crear un recurso nuevo siguiendo las convenciones del proyecto |
| [Decisiones técnicas](Decisiones-técnicas) | Por qué se eligió cada solución y qué alternativas había |
| [Flujo de trabajo](Flujo-de-trabajo) | Ramas, Conventional Commits e integración continua |
| [Limitaciones y próximos pasos](Limitaciones-y-próximos-pasos) | Lo que queda por hacer y lo que se puede mejorar |
| [Solución de problemas](Solución-de-problemas) | Errores frecuentes y cómo resolverlos |

---

## 👥 Roles de la aplicación

| Rol | Quién es | Qué puede hacer |
|-----|----------|-----------------|
| Visitante (sin cuenta) | Cualquier persona | Ver talleres, galería y profesores, inscribirse en un taller y enviar los formularios de contacto e interés |
| `ALUMNO_FAMILIA` | Familia que se registra | Consultar su panel con los datos del alumno y los talleres en los que está inscrito |
| `ADMINISTRADOR` | Dirección de la academia | Gestionar talleres, agenda, alumnos, inscripciones, materiales, notas, avisos, galería y profesores, y ver los indicadores en tiempo real |

---

## ⚡ El proyecto en cifras

| | |
|---|---|
| Tablas en PostgreSQL | 16 |
| Tests | 203 (129 de integración, 19 de repositorio y 55 unitarios) |
| Cobertura | 99,5 % de instrucciones · 100 % de ramas (JaCoCo) |
| Backlog en Jira | 17 épicas · 59 historias · 217 tareas y subtareas · 3 sprints |

---

## 🔗 Enlaces

- 💻 [Repositorio del frontend](https://github.com/duran-ni/web-educAlba-frontend) y su [wiki](https://github.com/duran-ni/web-educAlba-frontend/wiki)
- 📄 [README del backend](https://github.com/duran-ni/web-educAlba-backend#readme)

**Autora:** Nieves Durán · Proyecto final del Bootcamp Java Fullstack de Factoría F5
