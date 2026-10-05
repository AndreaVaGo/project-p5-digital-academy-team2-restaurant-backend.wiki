# Perfil Cliente (Profile)

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea *(trabajo extra — no era ticket de Jira asignado, se hizo al detectar que le faltaban tests)*
**Jira:** [GC-XX] — Vista con el perfil del cliente: datos de contacto, resumen de pedidos y edición de los campos propios del perfil.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
| [captura] | [captura] |

**Ruta (front):** `/account/profile` (nombre de ruta `customer-profile`), dentro del `PublicLayout`. Protegida en el router por `meta: { roles: ["CUSTOMER"] }`. Archivo: `src/Views/Account/CustomerProfileView.vue`.

## Entidades

### Backend

| Archivo | Tipo | Función |
|---|---|---|
| `CustomerProfileController.java` | Controller | Expone `GET` y `PUT /api/profile/{userId}` |
| `CustomerProfileService.java` | Service | Construye el perfil agregando datos del usuario, del perfil y del historial de pedidos; aplica los cambios en `PUT` |
| `CustomerProfileDTOResponse.java` | DTO (response) | `userId`, `name`, `email` (del usuario) + `surname`, `phone`, `address`, `postalCode`, `city`, `avatar` (del perfil) + `totalOrders` (long), `totalSpent` (BigDecimal), `favoriteProducts` (List\<TopProductDTO\>, top 3), `recentOrders` (List\<OrderDTOResponse\>, los 5 más recientes) |
| `CustomerProfileUpdateDTORequest.java` | DTO (request) | `surname` (`@NotBlank`), `phone`, `address`, `postalCode`, `city` (`@NotBlank`), `avatar` |

### Frontend

| Archivo | Tipo | Función |
|---|---|---|
| `src/Views/Account/CustomerProfileView.vue` | View | Formulario de edición del perfil (nombre, apellidos, email, dirección, código postal, ciudad, teléfono, avatar) |
| `src/services/profileService.js` | Service | `getCustomerProfile(userId)` y `updateCustomerProfile(userId, payload)` |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/profile/{userId}` | Autenticado (JWT) | Devuelve el perfil completo del cliente, incluidos el resumen de pedidos y los favoritos. `200 OK` con `CustomerProfileDTOResponse`. `404 Not Found` si el usuario o el perfil no existen |
| PUT | `/api/profile/{userId}` | Autenticado (JWT) | Actualiza los campos editables del perfil a partir de `CustomerProfileUpdateDTORequest`. `200 OK` con el perfil actualizado. `404 Not Found` si el perfil no existe |

**Consumido desde el front:** sí, los dos. `CustomerProfileView.vue` carga el perfil al montar y guarda los cambios con `updateCustomerProfile`.

## Flujo de lógica

### Backend

1. `GET`: `CustomerProfileService.getProfile(userId)` busca el `UserEntity` y el `CustomerProfileEntity` (`404` si alguno no existe), calcula `totalSpent` sumando el total de todos sus pedidos, calcula los 3 productos favoritos por unidades vendidas y toma los 5 pedidos más recientes, y lo devuelve todo en un único DTO.
2. `PUT`: `CustomerProfileService.updateProfile(userId, request)` busca el perfil (`404` si no existe), actualiza `surname`, `phone`, `address`, `postalCode`, `city` y `avatar`, lo guarda, y devuelve el perfil actualizado (sin recalcular `totalOrders`/`totalSpent`/favoritos/recientes en la respuesta del `PUT`).

### Frontend

1. Al montar, `cargarPerfil()` identifica al usuario logueado (vía `useAuth`) y llama a `getCustomerProfile(currentUser.id)`, y mapea la respuesta a los campos del formulario.
2. `validarFormulario()` comprueba que nombre, apellidos, email, dirección, código postal y ciudad no estén vacíos antes de guardar.
3. Al enviar el formulario, `guardarCambios()` llama a `updateCustomerProfile(currentUser.id, payload)` con los campos editables, y actualiza el formulario con la respuesta.

## Cómo probarlo

1. Registrar/loguear un usuario, conseguir su `id` y su JWT, y crear algún pedido suyo (para ver `totalSpent`/`recentOrders`/favoritos con datos reales).
2. `GET /api/profile/{userId}` con el `Bearer` token y comprobar que devuelve los datos del usuario, del perfil y el resumen de pedidos.
3. `PUT /api/profile/{userId}` con nuevos valores de `surname`/`phone`/`address`/`postalCode`/`city` y comprobar que se actualizan.
4. **Frontend:** `npm run dev`, loguearse y navegar a `/account/profile`. Comprobar que el formulario carga los datos reales y que guardar cambios los persiste.
5. `npm run test` — `CustomerProfileView.test.js` cubre la validación de campos obligatorios y el aviso cuando el navegador no soporta dictado por voz.

## Decisiones

- `name` y `email` vienen del `UserEntity` (no son editables desde este formulario); el resto de campos pertenecen al `CustomerProfileEntity` y sí son editables.
- El resumen de pedidos (`totalOrders`, `totalSpent`, `favoriteProducts`, `recentOrders`) se calcula en el propio `GET`, no en un endpoint aparte — así `MyAccountView.vue` (Dashboard Usuario) puede reutilizar el pedido más reciente sin llamar a `GET /api/orders` directamente.

## Limitaciones

- Este módulo no estaba entre los tickets de Jira confirmados como propios; se añadió y se le hizo test al detectar el hueco en la cobertura. Pendiente confirmar con el equipo si es responsabilidad de Andrea o de otra persona.
- Cobertura de tests: `CustomerProfileControllerTest` cubre `GET`; pendiente confirmar si también cubre `PUT`. En el front, `CustomerProfileView.test.js` no simula (`mock`) la llamada a `fetch`, así que en el entorno de test el perfil nunca llega a cargarse de verdad (se prueban solo la validación del formulario y el aviso de voz, no la carga de datos).
