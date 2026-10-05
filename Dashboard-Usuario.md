# Dashboard Usuario

*Vista documentada a dos bandas: back (`goxu` / Spring Boot) y front (`goxu-frontend` / Vue), código en repos separados. En el front esta vista se llama "Mi Cuenta" (`MyAccountView.vue`), pero funciona como el dashboard del cliente.*

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea
**Jira:** [GC-XX] — Vista donde el cliente ve sus propios pedidos y el estado de cada uno.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
| ![Mi Cuenta — Dashboard Usuario](capturas/dashboard-usuario.png) | [captura] |

**Ruta (front):** `/account` (nombre de ruta `account`), dentro del `PublicLayout`. Protegida en el router por `meta: { roles: ["CUSTOMER"] }`.

## Entidades

### Backend

| Archivo | Tipo | Función |
|---|---|---|
| `OrderController.java` | Controller (reutilizado) | Expone `GET /api/orders`, filtrable por `userId`; no existe un controller dedicado a "mis pedidos" |
| `OrderService.java` | Service (reutilizado) | Aplica el filtro por `userId` (o `status`) sobre el repositorio de pedidos |
| `OrderDTOResponse.java` | DTO (response) | `id` (Long), `userId` (Long), `userName` (String), `tableNumber` (String), `status` (OrderStatus), `total` (BigDecimal), `items` (List\<OrderItemDTOResponse\>) |

### Frontend

| Archivo | Tipo | Función |
|---|---|---|
| `src/Views/Account/MyAccountView.vue` | View | Página "Mi Cuenta": tracker del pedido actual, tarjeta de pedido en curso, accesos rápidos y resumen de perfil, todo con datos reales del cliente logueado |
| `src/Views/Account/CustomerProfileView.vue` | View (enlazada) | "Editar Perfil", a donde lleva el acceso rápido "Gestionar →" |
| `src/services/profileService.js` | Service | `getCustomerProfile(userId)` trae el perfil del cliente, incluidos sus `recentOrders` |
| `src/layouts/PublicLayout.vue` | Layout | Layout público que envuelve esta ruta junto con el resto del sitio |
| `lucide-vue-next` | Librería externa | Iconos del tracker y de las tarjetas |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/orders?userId={id}` | Autenticado (JWT) | Devuelve los pedidos de ese usuario. Sin `userId` ni `status` devuelve todos (uso administrativo); con `status` filtra por estado. `200 OK` con array de `OrderDTOResponse`. `401 Unauthorized` sin JWT |
| GET | `/api/profile/{userId}` | Autenticado (JWT) | Es el que realmente consume esta vista: trae el perfil del cliente con sus `recentOrders` incluidos (ver módulo Perfil Cliente) |

**Consumido desde el front:** sí, pero no como se había previsto: en vez de llamar directamente a `GET /api/orders?userId={id}`, `MyAccountView.vue` llama a `getCustomerProfile(userId)` (`GET /api/profile/{userId}`) y toma el pedido en curso de `profile.recentOrders[0]`.

## Flujo de lógica

### Backend

1. El frontend llamaría a `GET /api/orders?userId={id}`, pasando el `id` del usuario logueado desde el propio cliente (no lo extrae el backend del token).
2. `OrderController` recibe el query param `userId` y delega en `OrderService`.
3. El service decide la prioridad de filtros: `status` > `userId` > todos.
4. Se mapean las entidades `Order` a `OrderDTOResponse` y se devuelven como array.

### Frontend

1. Al montar (`onMounted`), `cargarPerfil()` identifica al usuario logueado (vía `useAuth`) y llama a `getCustomerProfile(userId)`.
2. El pedido en curso (`pedidoActual`) se toma de `profile.recentOrders[0]`, si existe.
3. Si hay un pedido en curso, `cargarTracking(pedidoActual.id)` carga su seguimiento y se renderiza el tracker (pasos con su estado `done`/`active`) con datos reales.
4. El botón "VER SEGUIMIENTO" llama a `verSeguimiento()`, que ahora navega de verdad a la ruta `order-tracking` (`/rastreo`), pasando el `id` del pedido por query param — ya no es solo un `console.log`.
5. El acceso rápido "Gestionar →" enlaza a `/account/profile` (funciona). El acceso "Ver historial →" sigue enlazando a `/pedidos`, que no existe como ruta pública en el router (ver Limitaciones).
6. El bloque "Mi perfil" muestra los datos reales del cliente obtenidos del mismo `profile`, con enlace a "Editar Perfil".

## Cómo probarlo

1. **Backend:** arrancar, registrar/loguear un usuario de prueba, crear uno o dos pedidos (`POST /api/orders` con su `userId`), y `GET /api/orders?userId={id}` con el `Bearer` token — comprobar que solo salen los pedidos de ese usuario.
2. **Frontend:** `npm run dev`, loguearse como ese cliente y navegar a `/account`. Comprobar que el tracker, la tarjeta de "Pedido actual" y el resumen de perfil coinciden con los datos reales del paso 1.
3. Pulsar "Gestionar →" (lleva a `/account/profile`, funciona), "VER SEGUIMIENTO" (lleva a `/rastreo?orderId=...`, funciona) y "Ver historial →" (da error de ruta, ver Limitaciones).

## Decisiones

- El endpoint `GET /api/orders` se reutiliza tanto para "mis pedidos" como para la vista administrativa (filtro `status` o sin filtros) — no se creó una ruta exclusiva tipo `/orders/me`.
- En el front, se unificó en una sola vista "Mi Cuenta" el resumen del pedido en curso (lo más parecido a un dashboard de usuario) junto con los accesos rápidos, dejando la edición de datos personales en su propia vista aparte.

## Limitaciones

- **Importante (seguridad, back):** `GET /api/orders` sigue sin extraer el `userId` del JWT (llegaría como query param) — cualquier usuario autenticado podría pedir `?userId=` de otra persona. Ya no afecta a esta vista en concreto (que ahora usa `GET /api/profile/{userId}` para el pedido en curso), pero sigue siendo una limitación real del endpoint. Pendiente valorar `GET /api/orders/me`.
- El enlace "Ver historial →" sigue apuntando a `/pedidos`, una ruta que todavía no existe en `router/index.js`.
- Cobertura de tests: `OrderControllerTest` cubre el filtrado por `userId` y `status` en el back. En el front no existe `MyAccountView.test.js`.
