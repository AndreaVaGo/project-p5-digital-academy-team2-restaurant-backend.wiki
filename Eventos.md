# Eventos — Agenda de eventos gastronómicos

## Vista

Esta API alimenta dos vistas del front:

- **Home** — sección "Próximos eventos": muestra los eventos destacados que aún no se han celebrado.
- **Calendario de eventos** (`/calendario-eventos`): muestra todos los eventos agrupados por mes.

Las dos son públicas: cualquier visitante puede consultar los eventos sin iniciar sesión.

## Responsable y tareas

**Responsable:** [Gema Miguel](https://github.com/gmp395)

| Tarea Jira | Descripción | Estado |
| ---------- | ----------- | ------ |
| GC-264 | Back: API de eventos (`GET /api/events`, `GET /api/events/featured`, `POST /api/events`) | Listo |
| GC-266 | Back: datos iniciales de eventos con fechas futuras | Listo |

## Entidades involucradas

| Archivo | Tipo | Función |
| ------- | ---- | ------- |
| `EventController` | Controlador REST | Expone los endpoints de eventos (`/api/events`) |
| `EventService` | Servicio | Lógica de negocio: listar todos, listar destacados y crear |
| `EventRepository` | Repositorio JPA | Acceso a datos; incluye `findAllByOrderByEventDateAsc` y `findByFeaturedTrueOrderByEventDateAsc` |
| `EventEntity` | Entidad JPA | Representa la tabla `events` |
| `EventMapper` | Mapper | Convierte entre entidad y DTO (`toEntity`, `toDTO`) |
| `EventDTORequest` | DTO (record) | Datos de entrada para crear un evento, con validaciones |
| `EventDTOResponse` | DTO (record) | Datos que se devuelven al cliente, incluido el id |

### Campos del evento

| Campo | Tipo | Obligatorio | Descripción |
| ----- | ---- | ----------- | ----------- |
| `id` | `Long` | — | Identificador (columna `id_event`), generado automáticamente |
| `title` | `String` | Sí | Título del evento |
| `description` | `String` | Sí | Descripción (máx. 1000 caracteres) |
| `eventDate` | `LocalDateTime` | Sí | Fecha y hora del evento |
| `image` | `String` | Sí | Ruta de la imagen en el front (por ejemplo, `/events-img/events-pairing.jpeg`) |
| `details` | `String` | No | Detalle breve: "18 plazas exclusivas", "Terraza exterior"… |
| `price` | `BigDecimal` | No | Precio por persona. Si es `null`, el evento es gratuito |
| `featured` | `boolean` | No (por defecto `false`) | Si aparece en "Próximos eventos" de la Home |

## Endpoints

| Método | Ruta | Acceso | Descripción |
| ------ | ---- | ------ | ----------- |
| `GET` | `/api/events` | Público | Todos los eventos, ordenados por fecha (del más próximo al más lejano) |
| `GET` | `/api/events/featured` | Público | Solo los eventos destacados, ordenados por fecha |
| `POST` | `/api/events` | Autenticado | Crea un evento (responde `201 Created`) |

### Ejemplo de petición (`POST /api/events`)

```json
{
  "title": "Noche de Sidra Bajo las Estrellas",
  "description": "Cena al aire libre en nuestra terraza, con escanciado tradicional y música en directo.",
  "eventDate": "2027-06-15T21:00:00",
  "image": "/events-img/events-pairing.jpeg",
  "details": "Terraza exterior",
  "price": 55.00,
  "featured": false
}
```

La respuesta devuelve el mismo objeto con su `id`.

## Flujo de lógica

```mermaid
sequenceDiagram
    actor Cliente
    participant Ctrl as EventController
    participant Serv as EventService
    participant Repo as EventRepository
    participant BD as MySQL

    Cliente->>Ctrl: GET /api/events
    Ctrl->>Serv: getAllEvents()
    Serv->>Repo: findAllByOrderByEventDateAsc()
    Repo->>BD: SELECT * FROM events ORDER BY event_date
    BD-->>Repo: Filas
    Repo-->>Serv: List<EventEntity>
    Serv-->>Ctrl: List<EventDTOResponse> (vía EventMapper)
    Ctrl-->>Cliente: 200 OK + JSON
```

Al crear un evento (`POST`), `@Valid` comprueba las validaciones del DTO **antes** de entrar en el método. Si alguna falla, responde `400 Bad Request`. Si son correctas, el servicio convierte el DTO en entidad, la guarda y devuelve el evento con el `id` generado.

### Validaciones de `EventDTORequest`

| Campo | Regla |
| ----- | ----- |
| `title` | Obligatorio (`@NotBlank`) |
| `description` | Obligatoria, máximo 1000 caracteres |
| `eventDate` | Obligatoria (`@NotNull`, porque una fecha no es un texto) |
| `image` | Obligatoria |
| `price` | Opcional; si se indica, no puede ser negativo (`@PositiveOrZero`) |

### Manejo de errores

| Escenario | Respuesta |
| --------- | --------- |
| Datos no válidos al crear | `400 Bad Request` |
| `POST` sin token | `401 Unauthorized` |

### Datos iniciales (`data.sql`)

Se cargan **5 eventos**, 3 de ellos destacados, con fechas entre octubre de 2026 y septiembre de 2027. Uno es gratuito (`price = NULL`).

Cada inserción usa `WHERE NOT EXISTS (... WHERE title = '...')` para que no se dupliquen, ya que `data.sql` se ejecuta en cada arranque. Las imágenes están en `public/events-img/` del repositorio del front.

## Cómo probarlo

### Con la aplicación arrancada

1. Abre Docker Desktop y arranca `GoxuApplication` (perfil `mysql`).
2. Como los `GET` son públicos, se pueden probar directamente en el navegador:
   - `http://localhost:8080/api/events`
   - `http://localhost:8080/api/events/featured`
3. Para el `POST` hace falta un token. Con Postman:
   - `POST /api/auth/token` con *Basic Auth* (email y contraseña) → copia el `token` de la respuesta.
   - `POST /api/events` con *Bearer Token* y el JSON de ejemplo en el *body*.

### Tests

| Clase | Tests | Qué comprueba |
| ----- | ----- | ------------- |
| `EventControllerTest` | 3 | Códigos de estado y contenido de los tres endpoints |
| `EventServiceTest` | 4 | Listados, lista vacía y creación con id |
| `EventMapperTest` | 4 | Conversión entidad ↔ DTO, sin asignar id y con precio nulo |
| `EventDTORequestTest` | 7 | Validaciones: título, descripción, fecha, imagen y precio |

Para ejecutar solo los tests de eventos:

```bash
./mvnw test -Dtest="Event*"
```

## Decisiones

- **La fecha es `LocalDateTime`, no un texto.** Permite ordenar por fecha y agrupar por meses en el calendario. El formato visible ("28 MARZO · 20:30H") lo pone el front.
- **El precio es `BigDecimal` y opcional.** `BigDecimal` evita errores de redondeo con dinero, y `null` significa "entrada gratuita".
- **La ordenación se hace en el repositorio** con *query methods* (`OrderByEventDateAsc`), así que el front recibe los eventos ya ordenados.
- **La lectura es pública** (`permitAll()` para `GET /api/events/**` en `SecurityConfiguration`), porque la Home y el calendario son páginas abiertas. Crear eventos sí exige autenticación.
- **El servicio devuelve siempre DTOs**, nunca entidades, para no exponer la estructura interna de la base de datos.

## Limitaciones

- **No hay `PUT` ni `DELETE`**: los eventos solo se pueden crear, no modificar ni borrar desde la API.
- **No hay `GET /api/events/{id}`** para consultar un evento concreto.
- **Crear eventos solo exige estar autenticado**, no tener rol `ADMIN`.
- **`/api/events/featured` devuelve también eventos pasados.** El front no usa este endpoint: pide todos con `GET /api/events` y filtra él los destacados futuros.
- **Las fechas de `data.sql` son fijas**: con el tiempo quedarán en el pasado y habrá que actualizarlas.