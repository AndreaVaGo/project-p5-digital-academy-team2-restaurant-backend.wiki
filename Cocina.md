# Cocina — Gestión de Pedidos (Backend)

> Soporte en el backend para que cocina pueda cambiar el estado de un pedido, incluido el estado "con retraso".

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

Soporte de backend para el cambio de estado de pedidos desde Cocina, incluido el nuevo estado "con retraso". No se trata de una vista propia, sino de una pieza del módulo `orders` (`factoriaf5.team2.goxu.orders`) que ya existía.

[Volver al índice](#índice)

---

## Responsable y tareas

**Responsable:** [Jenny Sánchez](https://github.com/Jennydev-25)

| Tarea Jira | Descripción | Estado |
| ---------- | ----------- | ------ |
| GC-178 | [HU-20] Ver el tablero de pedidos por estado | Listo |
| GC-179 | [HU-21] Cambiar el estado de un pedido | Listo |

[Volver al índice](#índice)

---

## Entidades involucradas

| Archivo | Tipo | Función |
| ------- | ---- | ------- |
| `OrderStatus` | Enum | Estados posibles de un pedido: `PENDING`, `IN_KITCHEN`, `DELAYED`, `READY`, `ON_THE_WAY`, `DELIVERED`, `CANCELLED` |
| `OrderController` | Controlador REST | Expone `PUT /api/orders/{id}/status` |
| `OrderService` | Servicio | `updateStatus` — cambia el estado del pedido, incluido a `DELAYED` |

[Volver al índice](#índice)

---

## Endpoints

| Método | Ruta | Acceso | Descripción |
| ------ | ---- | ------ | ----------- |
| `GET` | `/api/orders` | Autenticado | Lista pedidos, con filtros opcionales por `status` y `userId` |
| `GET` | `/api/orders/{id}` | Autenticado | Devuelve el detalle de un pedido |
| `PUT` | `/api/orders/{id}/status` | Autenticado | Cambia el estado del pedido (incluido `DELAYED`). Query param `status` |

Desde el panel de Cocina se usan principalmente `GET /api/orders` (para cargar el tablero) y `PUT /api/orders/{id}/status` (para mover un pedido entre columnas, incluido pasarlo a `DELAYED`).

[Volver al índice](#índice)

---

## Flujo de lógica

```mermaid
sequenceDiagram
    actor Cocina
    participant Ctrl as OrderController
    participant Serv as OrderService
    participant BD as MySQL

    Cocina->>Ctrl: PUT /api/orders/{id}/status?status=DELAYED
    Ctrl->>Serv: updateStatus(id, DELAYED)
    Serv->>BD: busca el pedido y actualiza status
    BD-->>Serv: pedido actualizado
    Serv-->>Ctrl: OrderDTOResponse
    Ctrl-->>Cocina: 200 OK + JSON
```

No hay lógica de negocio adicional específica para `DELAYED`: `updateStatus` es genérico y trata este estado igual que cualquier otro valor del enum.

[Volver al índice](#índice)

---

## Cómo probarlo

### Con la aplicación arrancada

1. Abre Docker Desktop y arranca `GoxuApplication` (perfil `mysql`).
2. Consigue un token: `POST /api/auth/token` con *Basic Auth* (email y contraseña).
3. Con ese token (*Bearer*): `PUT /api/orders/{id}/status?status=DELAYED`.

### Tests

| Clase | Test | Qué comprueba |
| ----- | ---- | -------------- |
| `OrderServiceTest` | `updateStatus_shouldChangeStatus_whenOrderExistsAndIsDelayed` | El pedido cambia correctamente a `DELAYED` |
| `OrderControllerTest` | `updateStatus_returns200WithUpdatedOrder_whenStatusIsDelayed` | El endpoint responde `200 OK` con el pedido actualizado |

Para ejecutar solo estos tests:

```bash
./mvnw test -Dtest="OrderServiceTest,OrderControllerTest"
```

[Volver al índice](#índice)

---

## Decisiones

- Al ser `updateStatus` ya genérico (acepta cualquier valor de `OrderStatus`), no hizo falta tocar `OrderController` ni `OrderService` — bastó con añadir el valor al enum, entre `IN_KITCHEN` y `READY`.
- Rama con TDD (Red→Green), commits atómicos con Conventional Commits.

[Volver al índice](#índice)

---

## Limitaciones

- No existe ninguna transición automática a `DELAYED` por tiempo de preparación: el cambio de estado siempre lo hace una persona a mano, vía `PUT /orders/{id}/status`. No hay campo de "tiempo objetivo" ni ningún proceso programado que revise los pedidos.

[Volver al índice](#índice)