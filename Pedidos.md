# Pedidos (Orders)

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea
**Jira:** [GC-XX] — Gestión completa del ciclo de vida de un pedido (crear, consultar, cambiar estado, marcar como pagado, eliminar). Base de la que dependen el Dashboard de Usuario y la Facturación.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
| [captura] | [captura] |

**Ruta (front):** no hay una única vista — este módulo lo consumen varias: `CartView.vue`/`PaymentView.vue` (`/cart`, `/payment`, crear y pagar pedidos), `AdminOrdersView.vue` (`/admin/pedidos`, gestión completa), las vistas de Reparto (`/motorista/entregas`, vía `deliveryService.js`) y `OrderTrackingView.vue` (`/rastreo`, seguimiento de un pedido).

## Entidades

| Archivo | Tipo | Función |
|---|---|---|
| `OrderController.java` | Controller | Expone el CRUD completo de pedidos y los cambios de estado/pago |
| `OrderService.java` | Service | Lógica de creación, filtrado, cambio de estado, pago y borrado de pedidos |
| `OrderMapper.java` | Mapper | Convierte entre `Order`/`OrderItem` y sus DTOs |
| `OrderDTORequest.java` | DTO (request) | `userId` (Long), `items` (List\<OrderItemDTORequest\>: `productId` + `quantity`) |
| `OrderDTOResponse.java` | DTO (response) | `id`, `userId`, `userName`, `tableNumber`, `status` (OrderStatus), `total` (BigDecimal), `items` (List\<OrderItemDTOResponse\>) |
| `OrderStatus` (enum) | Enum | Estados posibles del pedido (PENDING, ON_THE_WAY, PAID...) |
| `src/services/orderService.js` | Service (front) | `createOrder`, `payOrder`, `getOrderById`, `getAllOrders`, `updateOrderStatus`, `deleteOrder` — usado por `CartView`/`PaymentView`/`AdminOrdersView` |
| `src/services/deliveryService.js` | Service (front) | `getReadyOrders`/`getOrdersOnTheWay` (`GET /api/orders?status=...`) — usado por las vistas de Reparto |
| `src/services/orderTrackingService.js` | Service (front) | `getOrderTracking(orderId)` (`GET /api/orders/{id}/tracking`) — usado por `OrderTrackingView` |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/orders` | Autenticado (JWT) | Query params opcionales `status` (enum) y `userId` (Long); sin filtros devuelve todos |
| GET | `/api/orders/{id}` | Autenticado (JWT) | Un pedido concreto |
| POST | `/api/orders` | Autenticado (JWT) | Crea un pedido a partir de `OrderDTORequest`. `201 Created` |
| PUT | `/api/orders/{id}/status?status=X` | Autenticado (JWT) | Cambia el estado del pedido (mismo endpoint genérico usado para `ON_THE_WAY`, etc.) |
| PUT | `/api/orders/{id}/pay` | Autenticado (JWT) | Marca el pedido como pagado. El front (`payOrder`) envía los datos de pago en el body, aunque el detalle exacto de ese body está pendiente de documentar |
| DELETE | `/api/orders/{id}` | Autenticado (JWT) | Elimina el pedido. `204 No Content` |
| GET | `/api/orders/{id}/tracking` | Autenticado (JWT) | Seguimiento del pedido, usado por `OrderTrackingView`. DTO de respuesta pendiente de documentar |

Todos devuelven `401 Unauthorized` sin JWT válido y `404 Not Found` si el `id` no existe.

## Flujo de lógica (Back)

1. **Crear:** `OrderController.create()` recibe `OrderDTORequest` → `OrderService.create()` valida los `items`, busca cada producto en `ProductRepository`, calcula subtotales y `total`, guarda el `Order` con estado inicial → `OrderMapper` devuelve el `OrderDTOResponse`.
2. **Consultar/filtrar:** `OrderController.getAll()` decide la prioridad de filtros (`status` > `userId` > todos) y delega en `OrderService`.
3. **Cambiar estado/pagar:** `OrderController` recibe el `id` (y `status` como query param en el caso de estado) → `OrderService` busca el pedido, valida que exista, actualiza el campo `status` (o marca `paid`) y guarda.
4. **Eliminar:** `OrderService.delete()` comprueba que el pedido existe y lo borra del repositorio.

## Cómo probarlo

1. Arrancar el backend, registrar/loguear un usuario (`POST /api/register`, `POST /api/auth/token`).
2. Crear un pedido con `POST /api/orders` (con `userId` y al menos un `item`).
3. Cambiar su estado con `PUT /api/orders/{id}/status?status=ON_THE_WAY`.
4. Marcarlo como pagado con `PUT /api/orders/{id}/pay`.
5. Comprobar en cada paso que `status` y `total` son correctos, y que `GET /api/orders/{id}` refleja el último estado.

## Decisiones

- El cambio a `ON_THE_WAY` (y a cualquier otro estado) usa el mismo endpoint genérico `PUT /{id}/status`; no hizo falta crear uno nuevo para el tracking de reparto.
- El mismo endpoint `GET /api/orders` se reutiliza para "mis pedidos" (Dashboard Usuario) y para la vista administrativa, mediante los query params `userId`/`status`.

## Limitaciones

- Ver la nota de seguridad del **Dashboard de Usuario**: el filtro `userId` en `GET /api/orders` no viene del token, se pasa como query param.
- Pendiente documentar el body exacto de `PUT /{id}/pay` y la respuesta de `GET /{id}/tracking` (ambos usados ya por el front, pero sin revisar en detalle sus DTOs).
- Cobertura de tests: `OrderControllerTest`, `OrderServiceTest` y `OrderMapperTest` cubren creación, filtros, cambio de estado, pago y borrado.
