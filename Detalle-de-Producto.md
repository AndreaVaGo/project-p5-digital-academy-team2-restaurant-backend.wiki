# Detalle de Producto

*Vista documentada a dos bandas: back (`goxu` / Spring Boot) y front (`goxu-frontend` / Vue), código en repos separados.*

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea
**Jira:** [GC-XX] — Muestra la información completa de un producto de la carta al seleccionarlo, y permite añadirlo al pedido.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
| ![Detalle de Producto — Fabada Asturiana](capturas/detalle-producto.png) | [captura] |

**Ruta (front):** `/product/:id` (nombre de ruta `product-detail`), dentro del `PublicLayout`. Ruta pública, sin restricción de rol.

## Entidades

### Backend

| Archivo | Tipo | Función |
|---|---|---|
| `ProductController.java` | Controller (reutilizado) | Expone `GET /api/products/{id}`, además del listado general de la carta |
| `ProductService.java` | Service (reutilizado) | Busca el producto por `id`; lanza `404` si no existe |
| `ProductEntity.java` | Entity | Entidad JPA del producto |
| `ProductMapper.java` | Mapper | Convierte `ProductEntity` ↔ `ProductDTOResponse`/`ProductDTORequest` |
| `ProductDTOResponse.java` | DTO (response) | `id`, `name`, `description`, `price` (BigDecimal), `image`, `category`, `available` (boolean), `featured` (boolean), `badgeLabel`, `badgeTone` |

### Frontend

| Archivo | Tipo | Función |
|---|---|---|
| `src/Views/Menu/ProductDetailView.vue` | View | Página de detalle: imagen, nombre, precio, descripción, cantidad y resumen/total. Carga el producto real con `fetch` directo (no usa `useProducts.js`, reservado para listados) |
| `src/layouts/PublicLayout.vue` | Layout (reutilizado) | Layout público que envuelve esta ruta |
| `src/composables/useCart.js` | Composable | `addItem()` añade el producto al carrito al pulsar "Añadir al pedido" |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/products/{id}` | Público (`permitAll`) | Devuelve el producto completo por su `id`. `200 OK` con `ProductDTOResponse`; `404 Not Found` si no existe |

**Consumido desde el front:** sí. `ProductDetailView.vue` llama a `GET /api/products/{id}` directamente con `fetch` al montar el componente, usando el `id` de la URL.

## Flujo de lógica

### Backend

1. `ProductController.getById(id)` recibe la petición (no requiere JWT — ruta `permitAll`).
2. Delega en `ProductService.getById(id)`, que busca en `ProductRepository` y lanza `404` si no encuentra el producto.
3. `ProductMapper` convierte la `ProductEntity` a `ProductDTOResponse`.
4. El controller devuelve `200 OK` con el DTO completo.

### Frontend

1. `useRoute()` lee `route.params.id`.
2. Al montar (`onMounted`), `cargarProducto()` hace `fetch` a `GET /api/products/{id}`. Mientras llega la respuesta se muestra "Cargando el plato…"; si falla o el producto no existe, se muestra "No hemos encontrado este plato." con un enlace de vuelta a la carta.
3. Si la carga va bien, el producto se guarda (convirtiendo `price` a `Number` para poder calcular el total).
4. `formattedPrice` y `total` son `computed()` que recalculan precio formateado y total (`precio × cantidad`) en formato español.
5. `increaseQuantity()`/`decreaseQuantity()` modifican `quantity` (mínimo 1).
6. `addToOrder()` añade el producto al carrito tantas veces como indique la cantidad (vía `addItem` de `useCart`) y navega a `/cart`.
7. El botón "AÑADIR AL PEDIDO" se deshabilita (y cambia el texto a "AGOTADO") si `product.available` es `false`.

## Cómo probarlo

1. **Backend:** arrancar (no hace falta token, es público). En Postman, `GET /api/products/{id}` con un `id` real y comprobar `200 OK`; probar con un `id` inexistente (`9999`) y comprobar `404`.
2. **Frontend:** `npm run dev`, navegar a `/product/{id real}` (usando un `id` que exista en la base de datos). Comprobar que se cargan los datos reales de ese producto, y que un `id` inexistente muestra el mensaje de "no encontrado".
3. Ejecutar `npm run test` — `ProductDetailView.test.js` simula (`mock`) la llamada a `fetch` y comprueba que el botón "AÑADIR AL PEDIDO" se deshabilita/habilita según `product.available`, localizándolo por un `data-testid` (para que la prueba no dependa del texto, que cambia a "AGOTADO").

## Decisiones

- El back expone el endpoint como público, coherente con que el listado de la carta también lo es.
- `badgeLabel` y `badgeTone` son opcionales en el back (pueden venir a `null`).
- En el front, el diseño separa dos columnas: información del producto a la izquierda, bloque de acción/resumen a la derecha, según el diseño de Figma referenciado en un comentario del propio componente.
- En el front, la vista hace su propio `fetch` en vez de reutilizar `useProducts.js`, al ser una carga puntual por `id` (no un listado).

## Limitaciones

- `addToOrder()` añade al carrito pero no crea un pedido real en el backend hasta que el usuario completa el flujo de checkout — es responsabilidad de `CartView`/`PaymentView`, no de esta vista.
- El propio código del front tiene un comentario pendiente: *"⚠️ PROVISIONAL: valor aproximado a ojo, pendiente de confirmar con el hex real de Figma"* (color de fondo).
- Cobertura de tests: `ProductControllerTest` cubre el caso encontrado (`200`) en el back; falta test explícito del `404` a nivel de controller. En el front, los tests cubren la carga simulada del producto y el habilitar/deshabilitar del botón, pero no la navegación a `/cart` tras añadir al pedido.
