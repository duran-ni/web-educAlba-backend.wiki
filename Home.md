# 🎓 Wiki del backend de EducAlba

Bienvenida a la wiki técnica del backend de **EducAlba**, la plataforma web de una academia de refuerzo escolar y talleres infantiles. Es una API REST con **Spring Boot 4.1.1** y **Java 25** que usa **PostgreSQL 17** en Docker, **Spring Security** con sesión por cookie, **Cloudinary** para la galería y **Mailtrap** para los correos.

El [README](https://github.com/duran-ni/web-educAlba-backend#readme) es la puerta de entrada al proyecto: qué es, cómo se instala, la lista de endpoints y los diagramas. Esta wiki va un paso más allá y explica **cómo está construido por dentro y por qué**.

---

## 📚 Contenido

| Página | Qué encontrarás |
|--------|-----------------|
| [Guía de instalación](Guía-de-instalación) | Puesta en marcha paso a paso, variables de entorno en Windows y comprobaciones |
| [Arquitectura](Arquitectura) | Organización por módulos, capas, DTOs, patrón Facade y gestión de errores |
| [Modelo de datos](Modelo-de-datos) | Las 16 tablas, sus relaciones, enumerados y datos iniciales |
| [Seguridad](Seguridad) | Login HTTP Basic con sesión, roles, remember-me, CORS, CSRF y recuperación de contraseña |
| [Tiempo real con SSE](Tiempo-real-con-SSE) | Cómo se actualizan solos los indicadores del panel de administración |
| [Galería y Cloudinary](Galería-y-Cloudinary) | Subida de fotos y vídeos, portadas y paginación |
| [Testing](Testing) | Estrategia de tests, Testcontainers, cobertura con JaCoCo |
| [Cómo añadir un módulo](Cómo-añadir-un-módulo) | Receta para crear un recurso nuevo siguiendo las convenciones del proyecto |
| [Decisiones técnicas](Decisiones-técnicas) | Por qué se eligió cada solución y qué alternativas se descartaron |
| [Flujo de trabajo](Flujo-de-trabajo) | Git Flow, Conventional Commits, Jira e integración continua |
| [Solución de problemas](Solución-de-problemas) | Errores frecuentes y cómo resolverlos |

---

## ⚡ El proyecto en cifras

| | |
|---|---|
| Endpoints REST | Públicos, de familia (`/api/dashboard`) y de administración (`/api/admin`) |
| Tablas en PostgreSQL | 16 |
| Tests | 203 (129 de integración, 19 de repositorio y 55 unitarios) |
| Cobertura | 99,5 % de instrucciones · 100 % de ramas (JaCoCo) |
| Roles | `ADMINISTRADOR` y `ALUMNO_FAMILIA` |

---

## 🔗 Enlaces

- 💻 [Repositorio del frontend](https://github.com/duran-ni/web-educAlba-frontend) y su [wiki](https://github.com/duran-ni/web-educAlba-frontend/wiki)
- 📄 [README del backend](https://github.com/duran-ni/web-educAlba-backend#readme)

**Autora:** Nieves Durán · Proyecto final del Bootcamp Java Fullstack de Factoría F5
