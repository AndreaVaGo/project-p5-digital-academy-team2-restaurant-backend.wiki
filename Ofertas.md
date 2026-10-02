# Ofertas — Privilegios exclusivos para clientes

## Vista

Esta API alimenta la vista **Ofertas** del front (`/ofertas-eventos`), en la sección "Privilegios Exclusivos":

- La **oferta principal** (la que tiene `featured = true`) se muestra destacada arriba.
- El resto forman la **"Selección de Temporada"**.

## Responsable y tareas

**Responsable:** [Gema Miguel](https://github.com/gmp395)

| Tarea Jira | Descripción | Estado |
| ---------- | ----------- | ------ |
| GC-269 | Back: API de ofertas (`GET /api/offers`, `POST /api/offers`) con tests y datos iniciales | Listo |

## Entidades involucradas

| Archivo | Tipo | Función |
| ------- | ---- | ------- |
| `OfferController` | Controlador REST | Expone los endpoints de ofertas (`/api/offers`) |
| `OfferService` | Servicio | Lógica de negocio: listar todas las ofertas y crear una nueva |
| `OfferRepository` | Repositorio JPA | Acceso a datos; usa los métodos heredados de `JpaRepository` (`findAll`, `save`) |
| `OfferEntity` | Entidad JPA | Representa la tabla `offers` |
| `OfferMapper` | Mapper | Convierte entre entidad y DTO (`toEntity`, `toDTO`) |
| `OfferDTORequest` | DTO (record) | Datos de entrada para crear una oferta, con validaciones |
| `OfferDTOResponse` | DTO (record) | Datos que se devuelven al cliente, incluido el id |

### Campos de la oferta

| Campo | Tipo | Obligatorio | Descripción |
| ----- | ---- | ----------- | ----------- |
| `id` | `Long` | — | Identificador (columna `id_offer`), generado automáticamente |
| `title` | `String` | Sí | Título de la oferta |
| `description` | `String` | Sí | Descripción (máx. 1000 caracteres) |
| `image` | `String` | Sí | Ruta de la imagen en el front |
| `badge` | `String` | Sí | Etiqueta: "Exclusivo para miembros", "Cumpleaños", "Solo Miembros VIP"… |
| `price` | `BigDecimal` | No | Precio por persona. Solo algunas ofertas lo tienen |
| `featured` | `boolean` | No (por defecto `false`) | `true` para la oferta principal de la página |

## Endpoints

| Método | Ruta | Acceso | Descripción |
| ------ | ---- | ------ | ----------- |
| `GET` | `/api/offers` | Público | Todas las ofertas |
| `POST` | `/api/offers` | Autenticado | Crea una oferta (responde `201 Created`) |

### Ejemplo de petición (`POST /api/offers`)

```json
{
  "title": "Dulce Celebración",
  "description": "Un postre artesanal de cortesía y brindis con cava en el mes de su cumpleaños.",
  "image": "/offers-img/dulce_celebracion.png",
  "badge": "Cumpleaños",
  "price": null,
  "featured": false
}
```

La respuesta devuelve el mismo objeto con su `id`.

## Flujo de lógica

```mermaid
sequenceDiagram
    actor Cliente
    participant Ctrl as OfferController
    participant Serv as OfferService
    participant Repo as OfferRepository
    participant BD as MySQL

    Cliente->>Ctrl: GET /api/offers
    Ctrl->>Serv: getAllOffers()
    Serv->>Repo: findAll()
    Repo->>BD: SELECT * FROM offers
    BD-->>Repo: Filas
    Repo-->>Serv: List<OfferEntity>
    Serv-->>Ctrl: List<OfferDTOResponse> (vía OfferMapper)
    Ctrl-->>Cliente: 200 OK + JSON
```

El back devuelve **todas** las ofertas en una sola lista. Es el front quien separa la oferta principal del resto usando el campo `featured`.

Al crear una oferta (`POST`), `@Valid` comprueba las validaciones del DTO **antes** de entrar en el método. Si alguna falla, responde `400 Bad Request`.

### Validaciones de `OfferDTORequest`

| Campo | Regla |
| ----- | ----- |
| `title` | Obligatorio (`@NotBlank`) |
| `description` | Obligatoria, máximo 1000 caracteres |
| `image` | Obligatoria |
| `badge` | Obligatoria |
| `price` | Opcional; si se indica, no puede ser negativo (`@PositiveOrZero`) |

### Manejo de errores

| Escenario | Respuesta |
| --------- | --------- |
| Datos no válidos al crear | `400 Bad Request` |
| `POST` sin token | `401 Unauthorized` |

### Datos iniciales (`data.sql`)

Se cargan **4 ofertas**, una de ellas marcada como principal (`featured = TRUE`): el *Menú Degustación "Mar y Montaña"*.

Cada inserción usa `WHERE NOT EXISTS (... WHERE title = '...')` para que no se dupliquen, ya que `data.sql` se ejecuta en cada arranque. Las imágenes son archivos del repositorio del front (carpeta `public/`).

## Cómo probarlo

### Con la aplicación arrancada

1. Abre Docker Desktop y arranca `GoxuApplication` (perfil `mysql`).
2. Como el `GET` es público, se puede probar en el navegador: `http://localhost:8080/api/offers`
3. Para el `POST` hace falta un token. Con Postman:
   - `POST /api/auth/token` con *Basic Auth* (email y contraseña) → copia el `token` de la respuesta.
   - `POST /api/offers` con *Bearer Token* y el JSON de ejemplo en el *body*.

### Tests

| Clase | Tests | Qué comprueba |
| ----- | ----- | ------------- |
| `OfferControllerTest` | 2 | Códigos de estado y contenido de los dos endpoints |
| `OfferServiceTest` | 2 | Listado y creación con id |
| `OfferMapperTest` | 3 | Conversión entidad ↔ DTO, sin asignar id y con precio nulo |
| `OfferDTORequestTest` | 8 | Validaciones: título, descripción, imagen, etiqueta y precio |

Para ejecutar solo los tests de ofertas:

```bash
./mvnw test -Dtest="Offer*"
```

## Decisiones

- **Las ofertas no tienen fecha**, a diferencia de los eventos: son ventajas con una condición ("los jueves", "en tu cumpleaños"…).
- **La oferta principal se marca con `featured`** en lugar de con un endpoint propio. Así basta con un solo `GET` y el front decide cómo mostrarlas.
- **El repositorio no declara métodos propios**: los heredados de `JpaRepository` cubren todo lo necesario.
- **El precio es `BigDecimal` y opcional**, para evitar errores de redondeo y porque no todas las ofertas tienen precio.
- **El servicio devuelve siempre DTOs**, nunca entidades.

## Limitaciones

- **`GET /api/offers` es público en el back**, aunque el front solo muestra las ofertas con la sesión iniciada. Quien llame directamente a la API puede verlas sin iniciar sesión.
- **No hay `PUT` ni `DELETE`**: las ofertas solo se pueden crear, no modificar ni borrar desde la API.
- **Crear ofertas solo exige estar autenticado**, no tener rol `ADMIN`.
- **No hay `GET /api/offers/{id}`** para consultar una oferta concreta.