# Facturación e Informes (Billing)

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea
**Jira:** [GC-XX] — Informes de ventas por rango de fechas (JSON y PDF descargable) y la factura de un pedido concreto.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
| [captura] | [captura] |

**Ruta (front):** `/admin/facturacion` (nombre de ruta `admin-billing`), dentro de `AdminLayout`. Protegida por `meta: { roles: ["ADMIN"] }` (heredada de `/admin`). Archivo: `src/Views/Admin/Billing/AdminBillingView.vue`.

## Entidades

| Archivo | Tipo | Función |
|---|---|---|
| `BillingController.java` | Controller | Expone el informe JSON, el informe PDF y la factura de un pedido |
| `BillingService.java` | Service | Calcula el informe agregado por rango de fechas |
| `BillingReportPdfGenerator` | Componente | Genera el PDF del informe |
| Cliente Supabase Storage (config/servicio) | Integración externa | Sube el PDF generado a Supabase Storage y devuelve el enlace público |
| `BillingReportDTOResponse.java` | DTO (response) | *(pendiente confirmar campos exactos — total de pedidos, ingresos, desglose por estado y producto top, filtrado por fechas)* |
| `BillingReportFileDTOResponse.java` | DTO (response) | `fileName` (String), `url` (String — enlace público en Supabase) |
| `InvoiceDTOResponse.java` | DTO (response) | *(pendiente confirmar campos exactos — factura de un pedido concreto)* |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/billing/report?startDate=...&endDate=...` | Autenticado (JWT) | `startDate`/`endDate` obligatorios (`yyyy-MM-dd`). Informe agregado |
| GET | `/api/billing/report/pdf?startDate=...&endDate=...` | Autenticado (JWT) | Genera el PDF, lo sube a Supabase y devuelve `{fileName, url}` |
| GET | `/api/billing/invoice/{orderId}` | Autenticado (JWT) | Factura de ese pedido concreto |

`400 Bad Request` si faltan `startDate`/`endDate` o el formato no es válido. `401 Unauthorized` sin JWT. `404 Not Found` en `/invoice/{orderId}` si el pedido no existe.

**Consumido desde el front:** sí, los tres, vía `src/services/billingService.js` (`getBillingReport`, `getBillingReportPdf`, `getInvoice`), usados por `AdminBillingView.vue`. El informe JSON (`getBillingReport`) lo usa también `AdminDashboardView.vue` para el gráfico semanal de ventas (ver Dashboard Admin).

## Flujo de lógica (Back)

1. **Informe JSON:** `BillingController.getReport()` valida `startDate`/`endDate` → `BillingService` filtra los pedidos en ese rango y agrega totales, ingresos, desglose por estado y producto top → devuelve `BillingReportDTOResponse`.
2. **Informe PDF:** mismo cálculo que el JSON, pero el resultado se pasa a `BillingReportPdfGenerator` para construir el PDF → el PDF se sube a Supabase Storage → se devuelve `{fileName, url}` con el enlace público.
3. **Factura de un pedido:** `BillingController.getInvoice(orderId)` busca el pedido por `id` (`404` si no existe) y construye el `InvoiceDTOResponse` con sus datos.

## Cómo probarlo

1. Arrancar el backend, loguearse y conseguir un JWT.
2. Tener al menos un pedido creado y pagado dentro del rango de fechas a probar.
3. `GET /api/billing/report?startDate=2026-09-01&endDate=2026-09-30` y comprobar que los totales coinciden con los pedidos reales.
4. `GET /api/billing/report/pdf` con las mismas fechas y comprobar que devuelve `fileName` y `url`, y que el enlace abre un PDF válido.
5. `GET /api/billing/invoice/{orderId}` de un pedido existente y comprobar los datos de la factura.

## Decisiones

- El PDF, una vez generado, se sube a Supabase Storage en vez de devolverse como binario directamente, para poder compartir un enlace público reutilizable.
- Los tres endpoints exigen JWT, a diferencia de `products`, porque la información de facturación es sensible.

## Limitaciones

- **Pendiente/en curso:** la subida del PDF a Supabase Storage falla en desarrollo con `403 signature verification failed` al llamar a la API con la clave `service_role`. El PDF se genera correctamente; el problema está solo en el paso de subida.
- Pendiente revisar y documentar los campos exactos de `BillingReportDTOResponse` e `InvoiceDTOResponse` (en los tests actuales se usan como mocks).
- Cobertura de tests: `BillingControllerTest`, `BillingServiceTest` y `BillingReportPdfGeneratorTest` cubren los tres endpoints a nivel de controller/servicio (con mocks), pero el flujo real de subida a Supabase no tiene test automatizado por el problema anterior.
