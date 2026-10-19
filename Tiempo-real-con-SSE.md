# ⚡ Tiempo real con SSE

El panel del administrador muestra dos indicadores: **alumnos inscritos** y **talleres activos**. Se actualizan solos, sin recargar la página, cuando alguien crea o borra un taller o se inscribe un alumno. Esto se consigue con **Server-Sent Events (SSE)**.

---

## 🤔 El problema y las alternativas

| Opción | Cómo funciona | Por qué no / por qué sí |
|--------|---------------|-------------------------|
| Recargar a mano | El administrador pulsa F5 | Mala experiencia |
| *Polling* | El frontend pregunta cada X segundos | Muchas peticiones inútiles cuando no cambia nada, y retraso de hasta X segundos cuando sí cambia |
| WebSockets | Canal bidireccional permanente | Excesivo: aquí solo habla el servidor, y necesita configuración extra en Spring y en el cliente |
| **SSE** ✅ | El navegador abre una conexión HTTP normal que el servidor mantiene abierta para ir enviando avisos | Unidireccional (justo lo que hace falta), funciona sobre HTTP, viaja con la cookie de sesión y el navegador **reconecta solo** si se corta |

---

## 🔄 Cómo funciona

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant V as AdminDashboardView
    participant DC as DashboardController
    participant EV as DashboardEventsService
    participant WS as WorkshopService / EnrollmentService

    A->>V: abre /admin
    V->>DC: GET /api/admin/dashboard/summary
    DC-->>V: { totalEnrolledStudents, totalActiveWorkshops }
    V->>DC: EventSource → GET /api/admin/dashboard/summary/stream
    DC->>EV: subscribe()
    EV-->>V: conexión abierta (SseEmitter)
    Note over WS: alguien crea un taller
    WS->>EV: notifyChange()
    EV-->>V: event: summary-changed
    V->>DC: GET /api/admin/dashboard/summary
    DC-->>V: indicadores actualizados
```

### El aviso no lleva datos

Fíjate en que el evento `summary-changed` **no incluye los nuevos números**: solo dice "ha cambiado algo". El frontend, al recibirlo, vuelve a pedir el resumen con una petición normal.

**¿Por qué?** Es mucho más sencillo y robusto. El resumen se calcula en un único sitio (`DashboardService`), no hay que mantener sincronizado el contenido de cada evento y, si un aviso se pierde, la siguiente petición siempre trae los datos correctos.

---

## 🧩 Las piezas

### `DashboardEventsService`

Guarda las conexiones abiertas en un `ConcurrentHashMap<Long, SseEmitter>`, un mapa seguro para usarse desde varios hilos a la vez (cada petición HTTP se atiende en su propio hilo).

| Método | Qué hace |
|--------|----------|
| `subscribe()` | Crea un `SseEmitter` con un tiempo máximo de **30 minutos**, lo registra con un id único y lo devuelve. Al completarse, caducar o fallar, se quita del mapa solo |
| `notifyChange()` | Envía `summary-changed` a todas las conexiones. Las que fallan (el administrador cerró la pestaña) se recogen y se eliminan **después** de recorrer el mapa, para no modificarlo mientras se itera |

### Quién llama a `notifyChange()`

| Servicio | Acción |
|----------|--------|
| `WorkshopService` | Crear un taller · Borrar un taller |
| `EnrollmentService` | Crear una inscripción (administración) · Borrar una inscripción · Inscripción pública desde la web |

Editar un taller o una inscripción no avisa, porque no cambia ninguno de los dos indicadores.

### `DashboardController`

```java
@GetMapping("/summary/stream")
public SseEmitter streamSummary() {
    return dashboardEventsService.subscribe();
}
```

Al devolver un `SseEmitter`, Spring no cierra la respuesta: la deja abierta y le pone el tipo `text/event-stream`. Como está bajo `/api/admin/**`, **solo un administrador** puede suscribirse.

---

## 🖥️ En el frontend

El composable `useDashboardSummaryStream` abre el `EventSource` con `withCredentials: true` (para enviar la cookie de sesión), escucha `summary-changed` y cierra la conexión en `onUnmounted` al salir del panel. Más detalle en la [wiki del frontend](https://github.com/duran-ni/web-educAlba-frontend/wiki).

---

## 🧪 Tests

- `DashboardEventsServiceTest` (unitario): cada suscripción devuelve un emisor distinto, avisar sin suscriptores no falla, un emisor que no puede recibir el aviso se elimina sin lanzar errores y, al completarse una conexión, se quita del registro.
- `DashboardControllerTest` (integración): el resumen cuenta solo los talleres activos y los alumnos **distintos** (un alumno inscrito en dos talleres cuenta una vez), y el endpoint del stream abre una conexión asíncrona.

---

## ⚠️ Limitaciones conocidas

- Las conexiones se guardan **en memoria**. Si el backend se ejecutara en varias instancias a la vez, un cambio en una instancia no avisaría a los administradores conectados a otra. Para escalar haría falta un sistema de mensajería compartido (por ejemplo, Redis Pub/Sub).
- Cada conexión abierta ocupa un hilo del servidor mientras espera. Para un único panel de administración no es un problema.
