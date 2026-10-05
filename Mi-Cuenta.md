# Mi Cuenta (Account)

## Responsable/s y tareas (correspondencia Jira)

**Responsable:** Andrea *(trabajo extra — no era ticket de Jira asignado, se hizo al detectar que le faltaban tests)*
**Jira:** [GC-XX] — Vista donde el usuario ve y edita sus datos (nombre, email) y cambia su contraseña.

## Capturas (FRONT)

| Escritorio | Móvil |
|---|---|
| [captura] | [captura] |

**Ruta (front):** ninguna todavía — confirmado que no existe ningún archivo `.vue` ni servicio en el front que llame a `/api/account/{userId}` (ver Limitaciones). No confundir con "Mi Cuenta" como nombre de pantalla: esa pantalla (`/account`, `MyAccountView.vue`) es el Dashboard de Usuario, documentado aparte, y no usa este controller.

## Entidades

| Archivo | Tipo | Función |
|---|---|---|
| `AccountController.java` | Controller | Expone consulta, actualización y cambio de contraseña de la cuenta |
| `AccountService.java` | Service | Actualiza nombre/email; en el cambio de contraseña comprueba la actual con `PasswordEncoder.matches` antes de guardar la nueva cifrada |
| `AccountDTOResponse.java` | DTO (response) | `id` (Long), `name` (String), `email` (String) |
| `AccountUpdateDTORequest.java` | DTO (request) | `name` (`@NotBlank`), `email` (`@NotBlank @Email`) |
| `ChangePasswordDTORequest.java` | DTO (request) | `currentPassword` (`@NotBlank`), `newPassword` (`@NotBlank @Size(min=6)`) |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/api/account/{userId}` | Autenticado (JWT) | Devuelve los datos de la cuenta |
| PUT | `/api/account/{userId}` | Autenticado (JWT) | Actualiza nombre y email |
| PUT | `/api/account/{userId}/password` | Autenticado (JWT) | Cambia la contraseña, comprobando antes la actual |

`GET`/`PUT` de datos devuelven `200 OK` con `AccountDTOResponse`. El cambio de contraseña devuelve `204 No Content` si va bien, `400 Bad Request` ("Contraseña actual incorrecta") si no coincide, y `404 Not Found` si el `userId` no existe.

## Flujo de lógica (Back)

1. `AccountController.get/update()` recibe el `userId` de la ruta → `AccountService` busca la cuenta (`404` si no existe) → aplica cambios de nombre/email si es `PUT` → devuelve `AccountDTOResponse`.
2. `AccountController.changePassword()` recibe `ChangePasswordDTORequest` → `AccountService.changePassword()` comprueba `currentPassword` con `PasswordEncoder.matches()`; si no coincide, lanza `400`; si coincide, cifra `newPassword` con `BCryptPasswordEncoder` y guarda.

## Cómo probarlo

1. Registrar/loguear un usuario y conseguir su `id` y su JWT.
2. `GET /api/account/{userId}` y comprobar que devuelve nombre y email correctos.
3. `PUT /api/account/{userId}` con nombre/email nuevos y comprobar que se actualizan.
4. `PUT /api/account/{userId}/password` primero con la contraseña actual incorrecta (`400`), y luego con la correcta (`204` y permite volver a loguearse con la nueva).

## Decisiones

- El cambio de contraseña exige siempre la contraseña actual, aunque el usuario ya esté autenticado con JWT, como medida extra de seguridad.
- La nueva contraseña se guarda cifrada con `BCryptPasswordEncoder`, igual que en el registro.

## Limitaciones

- Este módulo no estaba entre los tickets de Jira confirmados como propios; se añadió y se le hicieron tests al detectar el hueco en la cobertura. Pendiente confirmar con el equipo si es responsabilidad de Andrea o de otra persona.
- **Back no conectado al front:** confirmado que ninguna vista llama todavía a estos endpoints. La edición de datos de perfil que sí existe en el front (`CustomerProfileView.vue`) usa un controller distinto (`CustomerProfileController`, `/api/profile/{userId}` — ver módulo Perfil Cliente), que no incluye cambio de contraseña. El cambio de contraseña, tal y como está hecho aquí, no tiene todavía ninguna pantalla que lo use.
- Cobertura de tests: `AccountControllerTest` cubre los tres endpoints (consulta, actualización, cambio de contraseña con éxito); falta test explícito del caso `404` (usuario inexistente) a nivel de controller.
