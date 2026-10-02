# Contacto — Formulario "¿Hablamos?"

## Vista

Esta API recibe los mensajes del formulario **"¿Hablamos?"** de la **Home**. Cualquier visitante puede enviarlo sin iniciar sesión.

El formulario tiene dos botones, que indican cómo prefiere la persona que el restaurante la contacte:

- **"Quiero que me llaméis"** → `CALL`
- **"Enviar email"** → `EMAIL`

## Responsable y tareas

**Responsable:** [Gema Miguel](https://github.com/gmp395)

| Tarea Jira | Descripción | Estado |
| ---------- | ----------- | ------ |
| GC-265 | Back: API de mensajes de contacto (`POST /api/contact-messages`) | Listo |

## Entidades involucradas

| Archivo | Tipo | Función |
| ------- | ---- | ------- |
| `ContactMessageController` | Controlador REST | Expone los endpoints de mensajes (`/api/contact-messages`) |
| `ContactMessageService` | Servicio | Lógica de negocio: guardar un mensaje y listar todos |
| `ContactMessageRepository` | Repositorio JPA | Acceso a datos; usa los métodos heredados de `JpaRepository` (`save`, `findAll`) |
| `ContactMessageEntity` | Entidad JPA | Representa la tabla `contact_messages` |
| `ContactMessageMapper` | Mapper | Convierte entre entidad y DTO (`toEntity`, `toDTO`) |
| `ContactPreference` | Enum | Preferencia de contacto: `CALL` o `EMAIL` |
| `ContactMessageDTORequest` | DTO (record) | Datos que envía el formulario, con validaciones |
| `ContactMessageDTOResponse` | DTO (record) | Datos que se devuelven al cliente, incluido el id |

### Campos del mensaje

| Campo | Tipo | Obligatorio | Descripción |
| ----- | ---- | ----------- | ----------- |
| `id` | `Long` | — | Identificador (columna `id_contact_message`), generado automáticamente |
| `fullName` | `String` | Sí | Nombre completo |
| `email` | `String` | Sí | Correo electrónico. No es único: una persona puede enviar varios mensajes |
| `phone` | `String` | Sí | Teléfono, guardado como texto para conservar el prefijo `+` y los espacios |
| `message` | `String` | Sí | Texto del mensaje (máx. 1000 caracteres) |
| `contactPreference` | `ContactPreference` | Sí | `CALL` o `EMAIL`. Se guarda como texto (`@Enumerated(EnumType.STRING)`) |

## Endpoints

| Método | Ruta | Acceso | Descripción |
| ------ | ---- | ------ | ----------- |
| `POST` | `/api/contact-messages` | Público | Guarda un mensaje del formulario (responde `201 Created`) |
| `GET` | `/api/contact-messages` | Autenticado | Lista todos los mensajes, para administración |

### Ejemplo de petición (`POST /api/contact-messages`)

```json
{
  "fullName": "María García",
  "email": "maria@example.com",
  "phone": "+34 600 123 456",
  "message": "Me gustaría reservar para un grupo de 10 personas.",
  "contactPreference": "CALL"
}
```

La respuesta devuelve el mismo objeto con su `id`.

## Flujo de lógica

```mermaid
sequenceDiagram
    actor Visitante
    participant Ctrl as ContactMessageController
    participant Serv as ContactMessageService
    participant Map as ContactMessageMapper
    participant Repo as ContactMessageRepository
    participant BD as MySQL

    Visitante->>Ctrl: POST /api/contact-messages (JSON)
    Note over Ctrl: @Valid comprueba el DTO<br/>Si falla → 400 Bad Request
    Ctrl->>Serv: createMessage(dto)
    Serv->>Map: toEntity(dto)
    Serv->>Repo: save(entidad)
    Repo->>BD: INSERT INTO contact_messages
    BD-->>Repo: Fila con id generado
    Repo-->>Serv: ContactMessageEntity
    Serv->>Map: toDTO(entidad)
    Serv-->>Ctrl: ContactMessageDTOResponse
    Ctrl-->>Visitante: 201 Created + JSON
```

### Validaciones de `ContactMessageDTORequest`

Replican las del formulario del front, para que los dos lados acepten y rechacen los mismos datos.

| Campo | Regla |
| ----- | ----- |
| `fullName` | Obligatorio (`@NotBlank`) |
| `email` | Obligatorio y con formato de correo válido (`@Email`) |
| `phone` | Obligatorio; prefijo `+` opcional y entre 9 y 15 dígitos o espacios (`@Pattern`) |
| `message` | Obligatorio, máximo 1000 caracteres |
| `contactPreference` | Obligatoria (`@NotNull`, porque un enum no es un texto) |

### Manejo de errores

| Escenario | Respuesta |
| --------- | --------- |
| Datos no válidos al enviar | `400 Bad Request` |
| `GET` sin token | `401 Unauthorized` |

## Cómo probarlo

### Con la aplicación arrancada

1. Abre Docker Desktop y arranca `GoxuApplication` (perfil `mysql`).
2. **Desde el front:** rellena el formulario "¿Hablamos?" de la Home y pulsa uno de los dos botones.
3. **Con Postman:** `POST http://localhost:8080/api/contact-messages` con el JSON de ejemplo en el *body*. No hace falta token.
4. **Para ver los mensajes guardados**, hace falta token:
   - `POST /api/auth/token` con *Basic Auth* → copia el `token`.
   - `GET /api/contact-messages` con *Bearer Token*.

### Tests

| Clase | Tests | Qué comprueba |
| ----- | ----- | ------------- |
| `ContactMessageControllerTest` | 2 | Códigos de estado y contenido de los dos endpoints |
| `ContactMessageServiceTest` | 3 | Guardado con id, listado y lista vacía |
| `ContactMessageMapperTest` | 3 | Conversión entidad ↔ DTO, sin asignar id |
| `ContactMessageDTORequestTest` | 8 | Validaciones: nombre, correo, teléfono, mensaje y preferencia |

Para ejecutar solo los tests de contacto:

```bash
./mvnw test -Dtest="ContactMessage*"
```

## Decisiones

- **Enviar es público, leer no.** El formulario está en la Home, a la vista de cualquier visitante, así que el `POST` no exige sesión (`permitAll()` en `SecurityConfiguration`). Consultar los mensajes sí requiere autenticación.
- **El teléfono se guarda como texto**, no como número, para conservar el prefijo `+` y los espacios.
- **La preferencia de contacto es un enum** guardado como texto (`CALL`, `EMAIL`), no como número de posición. Así la base de datos se entiende sin mirar el código, y no se rompe si se reordena el enum.
- **El email no es único**: una misma persona puede enviar varios mensajes.
- **Las validaciones del back replican las del front**, para que nadie pueda saltárselas llamando directamente a la API.

## Limitaciones

- **No hay protección contra spam** (por ejemplo, reCAPTCHA): como el `POST` es público, cualquiera podría enviar muchos mensajes seguidos.
- **Leer los mensajes solo exige estar autenticado**, no tener rol `ADMIN`.
- **No hay `DELETE` ni forma de marcar un mensaje como atendido.**
- **No se envía ningún aviso por email** al restaurante cuando llega un mensaje: hay que consultarlos con el `GET`.