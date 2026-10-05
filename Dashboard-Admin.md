# Dashboard Admin

*Vista documentada a dos bandas: back (`goxu` / Spring Boot) y front (`goxu-frontend` / Vue), código en repos separados.*

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea
**Jira:** [GC-XX] — Panel de administración con un resumen agregado del negocio: pedidos totales, ingresos totales, pedidos y ingresos del día, pedidos agrupados por estado, y los 5 productos más vendidos.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
<img width="1280" height="1312" alt="dashboard-admin" src="https://github.com/user-attachments/assets/d7f0ce08-20b1-40fa-9f5d-d649cfe28f28" />

**Ruta (front):** `/admin` (nombre de ruta `admin-dashboard`, dentro del layout `AdminLayout`). Protegida en el router por `meta: { roles: ["ADMIN"] }`.

## Entidades

### Backend

| Archivo | Tipo | Función |
|---|---|---|
| `DashboardController.java` | Controller | Expone `GET /api/dashboard/summary`; delega en `DashboardService` |
| `DashboardService.java` | Service | Recorre **todos** los pedidos (`orderRepository.findAll()`) y calcula los totales, el desglose por estado y el top-5 de productos |
| `DashboardDTOResponse.java` | DTO (response) | `totalOrders` (long), `totalRevenue` (BigDecimal), `todayOrders` (long), `todayRevenue` (BigDecimal), `ordersByStatus` (Map\<OrderStatus,Long\>), `topProducts` (List\<TopProductDTO\>) |
| `TopProductDTO.java` | DTO (response) | `productId` (Long), `productName` (String), `unitsSold` (long) |
| `OrderRepository` | Repository (reutilizado) | Fuente de datos de la que `DashboardService` lee todos los pedidos |

### Frontend

| Archivo | Tipo | Función |
|---|---|---|
| `src/Views/Admin/Dashboard/AdminDashboardView.vue` | View | Página del resumen: tarjetas de ventas, gráfico de barras semanal, estado de pedidos y tabla de productos estrella |
| `src/layouts/AdminLayout.vue` | Layout | Sidebar de navegación entre las secciones de Admin (Resumen, Productos, Pedidos, Facturación) y cabecera con el usuario Admin logueado (vía `useAuth`), con opción de cerrar sesión |
| `src/utils/formatCurrency.js` | Util | Formatea números como moneda (`1245` → `1.245,00 €`) |
| `lucide-vue-next` | Librería externa | Iconos usados en las tarjetas (TrendingUp, Wallet, BarChart3, LineChart, Clock, ChefHat, CheckCircle2) |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/dashboard/summary` | Autenticado (JWT) | Sin parámetros ni body. Devuelve `200 OK` con `DashboardDTOResponse`. `401 Unauthorized` sin JWT válido |

**Consumido desde el front:** sí. `AdminDashboardView.vue` llama a `GET /api/dashboard/summary` al montar, y `stats`, `orderStatus` y `starProducts` son `computed()` derivados de esa respuesta real. El gráfico semanal (`weeklySales`) usa además `GET /api/billing/report` (ver módulo de Facturación) para obtener los ingresos día a día.

## Flujo de lógica

### Backend

1. `DashboardController.getSummary()` recibe la petición ya autenticada por el filtro JWT.
2. Delega en `DashboardService.getSummary()`.
3. El service pide **todos** los pedidos con `orderRepository.findAll()` (no hay filtro por fecha).
4. Calcula: total de pedidos e ingresos, pedidos e ingresos de hoy, un `Map<OrderStatus, Long>` por estado, y el top-5 de productos por unidades vendidas.
5. Construye y devuelve el `DashboardDTOResponse`.

### Frontend

1. Al montar (`onMounted`), `cargarDashboard()` llama a `getAdminDashboardSummary()` (`GET /api/dashboard/summary`) y guarda la respuesta en `summary`.
2. A continuación llama a `cargarGrafica()`, que pide `GET /api/billing/report` para la semana actual y construye `weeklySales` (ingresos por día, Lunes a Domingo) a partir de `revenueByDay`.
3. `stats`, `orderStatus` y `starProducts` son `computed()` que derivan de `summary` (tarjetas de ventas, desglose por estado, y los `topProducts` del back).
4. `maxSale` (computed) escala la altura de las barras del gráfico semanal.
5. Se renderizan las 4 tarjetas de ventas, el gráfico de barras, las tarjetas de estado de pedidos y la tabla/lista de productos estrella (tabla en escritorio, tarjetas en móvil según el breakpoint `md`).
6. Hay estado de carga (`cargando`) y de error (`error`) mientras se resuelven las dos peticiones.

## Cómo probarlo

1. **Backend:** arrancar (`./mvnw spring-boot:run`) con la base de datos con pedidos ya creados. Conseguir un JWT (`POST /api/auth/token`). En Postman, `GET /api/dashboard/summary` con `Authorization: Bearer <token>` y comprobar que el JSON trae `totalOrders`, `totalRevenue`, `todayOrders`, `todayRevenue`, `ordersByStatus` y `topProducts` coherentes.
2. **Frontend:** `npm install` y `npm run dev` en el repo de frontend, loguearse con un usuario con rol ADMIN y navegar a `/admin`. Comprobar que las tarjetas, el gráfico semanal y el estado de pedidos coinciden con los datos reales del paso 1.
3. Reducir el ancho de ventana por debajo de `md` y comprobar que "Productos Estrella" pasa a tarjetas con scroll horizontal.

## Decisiones

- El resumen del back se calcula siempre sobre el histórico completo de pedidos (no admite rango de fechas), a diferencia del informe de Facturación — es un resumen "de un vistazo", no un informe filtrable.
- El top de productos se limita a 5, calculado en memoria a partir de las líneas de todos los pedidos.
- En el front, `AdminLayout` centraliza la navegación lateral a las 4 secciones de Admin, para que cada vista solo se ocupe de su propio contenido.
- El front separa explícitamente vista de escritorio (tabla) y móvil (tarjetas con scroll) para "Productos Estrella".

## Limitaciones

- No hay restricción de rol en el back (`@PreAuthorize`) — cualquier usuario autenticado puede llamar al endpoint `/api/dashboard/summary`, aunque conceptualmente es solo para Admin. La protección real está solo en el frontend (guard de ruta por rol).
- Cobertura de tests: `DashboardControllerTest` cubre el caso principal en el back. En el front no existe `AdminDashboardView.test.js` (a diferencia de `AdminOrdersView`/`AdminProductsView`, que sí tienen tests).

