# Motorista — Notificaciones y Seguimiento de Pedido (Backend)

> Emails al cliente al cambiar el estado del pedido, y sistema propio de tracking para el seguimiento de la entrega.

## Índice

- [Vista](#vista)
- [Responsable y tareas](#responsable-y-tareas)
- [Entidades involucradas](#entidades-involucradas)
- [Endpoints](#endpoints)
- [Flujo de lógica](#flujo-de-lógica)
- [Cómo probarlo](#cómo-probarlo)
- [Decisiones](#decisiones)
- [Limitaciones](#limitaciones)

---

## Vista

Dos piezas sobre el módulo `orders` (`factoriaf5.team2.goxu.orders`) ya existente: notificaciones por email al cliente cuando el motorista cambia el estado del pedido, y un sistema de tracking propio para que el cliente siga su entrega. No son vistas propias, sino lógica de backend.

[Volver al índice](#índice)

---

## Responsable y tareas

**Responsable:** [Jenny Sánchez](https://github.com/Jennydev-25)

| Tarea Jira | Descripción | Estado |
| ---------- | ----------- | ------ |
| GC-191 | [HU-22] Ver mis rutas activas y pedidos asignados | Listo |
| GC-192 | [HU-23] Ver el mapa de la ruta activa | Listo |
| GC-193 | [HU-24] Marcar un pedido como entregado | Listo |

[Volver al índice](#índice)

---

## Entidades involucradas

| Archivo | Tipo | Función |
| ------- | ---- | ------- |
| `OrderStatusHistoryEntity` | Entidad JPA | Fila del historial de un pedido: `order_id`, `status`, `changedAt` |
| `OrderStatusHistoryRepository` | Repositorio JPA | `findByOrderIdOrderByChangedAtAsc` — historial ordenado de un pedido |
| `OrderStatusHistoryDTOResponse` | DTO (record) | Respuesta de una entrada del historial (`status`, `changedAt`) |
| `OrderNotificationService` | Servicio | Envía los emails al cliente (`sendOrderOnTheWay`, `sendOrderDelivered`) vía `JavaMailSender` |
| `OrderService` | Servicio | `updateStatus` guarda el historial y dispara las notificaciones; `getTracking` devuelve el historial |
| `OrderController` | Controlador REST | Expone `GET /api/orders/{id}/tracking` |
| `OrderMapper` | Mapper | `toResponse(OrderStatusHistoryEntity)` |

[Volver al índice](#índice)

---

## Endpoints

| Método | Ruta | Acceso | Descripción |
| ------ | ---- | ------ | ----------- |
| `GET` | `/api/orders/{id}/tracking` | Autenticado | Devuelve el historial de cambios de estado del pedido (timeline de seguimiento) |
| `PUT` | `/api/orders/{id}/status` | Autenticado | Cambia el estado del pedido. Al pasar a `ON_THE_WAY` o `DELIVERED` dispara el email correspondiente, y en cualquier cambio de estado se guarda una entrada en el historial |

Desde el panel de Motorista se usan principalmente `PUT /api/orders/{id}/status` (para marcar en tránsito/entregado) y `GET /api/orders/{id}/tracking` (para que el cliente vea el seguimiento).

[Volver al índice](#índice)

---

## Flujo de lógica

```mermaid
sequenceDiagram
    actor Motorista
    participant Ctrl as OrderController
    participant Serv as OrderService
    participant Repo as OrderStatusHistoryRepository
    participant Notif as OrderNotificationService
    participant BD as MySQL

    Motorista->>Ctrl: PUT /api/orders/{id}/status?status=ON_THE_WAY
    Ctrl->>Serv: updateStatus(id, ON_THE_WAY)
    Serv->>BD: actualiza el pedido
    Serv->>Repo: guarda entrada en order_status_history
    Serv->>Notif: sendOrderOnTheWay(order)
    Notif-->>Motorista: email "en camino" (al cliente)
    Serv-->>Ctrl: OrderDTOResponse
    Ctrl-->>Motorista: 200 OK + JSON
```

En `GET /api/orders/{id}/tracking`, `OrderController` delega en `OrderService.getTracking(orderId)`, que busca el pedido (404 si no existe) y recupera su historial con `findByOrderIdOrderByChangedAtAsc`; `OrderMapper` convierte cada fila a `OrderStatusHistoryDTOResponse`, devolviendo la lista ordenada cronológicamente.

[Volver al índice](#índice)

---

## Cómo probarlo

### Con la aplicación arrancada

1. Abre Docker Desktop y arranca `GoxuApplication` (perfil `mysql`).
2. Consigue un token: `POST /api/auth/token` con *Basic Auth*.
3. Con ese token (*Bearer*):
   - `PUT /api/orders/{id}/status?status=ON_THE_WAY` → dispara el email "en camino"
   - `PUT /api/orders/{id}/status?status=DELIVERED` → dispara el email "entregado"
   - `GET /api/orders/{id}/tracking` → historial completo del pedido

### Tests

| Clase | Test | Qué comprueba |
| ----- | ---- | -------------- |
| `OrderServiceTest` | `getTracking_shouldReturnHistoryOrderedByChangedAt_whenOrderExists` | El historial se devuelve ordenado por fecha |
| `OrderServiceTest` | `getTracking_shouldThrowNotFound_whenOrderDoesNotExist` | 404 si el pedido no existe |
| `OrderServiceTest` | `updateStatus_shouldSendOnTheWayNotification_whenStatusChangesToOnTheWay` | Se envía el email al pasar a `ON_THE_WAY` |
| `OrderServiceTest` | `updateStatus_shouldSendDeliveredNotification_whenStatusChangesToDelivered` | Se envía el email al pasar a `DELIVERED` |
| `OrderServiceTest` | `updateStatus_shouldSaveStatusHistoryEntry_wheneverStatusChanges` | Se guarda una entrada de historial en cualquier cambio de estado |
| `OrderControllerTest` | `getTracking_returns200WithHistory_whenOrderExists` | El endpoint responde `200 OK` con el historial |
| `OrderMapperTest` | `toResponse_shouldMapOrderStatusHistoryEntityFieldsToDTOResponse` | El mapper convierte bien la entidad de historial a DTO |

Para ejecutar solo estos tests:

```bash
./mvnw test -Dtest="OrderServiceTest,OrderControllerTest,OrderMapperTest"
```

[Volver al índice](#índice)

---

## Decisiones

- **Tracking propio en vez de TrackingMore/EasyPost**: ambos servicios están pensados para transportistas externos (UPS, FedEx…) con un número de envío real que registrar; el restaurante usa motoristas propios, así que no encajan. El backend genera su propio timeline y se lo sirve al front.
- **Gmail SMTP + contraseña de aplicación** para el envío de emails (no un proveedor transaccional tipo SendGrid/SES): suficiente para el MVP del bootcamp dado el plazo de entrega.
- El historial se guarda para cualquier cambio de estado (no solo `ON_THE_WAY`/`DELIVERED`), para que el timeline de seguimiento sea completo desde que se crea el pedido.

[Volver al índice](#índice)

---

## Limitaciones

- `DELETE /orders/{id}` da error 500 si el pedido ya tiene historial de tracking (falta cascada de borrado en la FK `order_status_history.order_id`). Pendiente de que el equipo lo corrija.
- Los emails llegan actualmente a la carpeta de spam del destinatario, por ser una cuenta de Gmail nueva sin reputación — no afecta a la entrega, pero es algo a vigilar.

[Volver al índice](#índice)