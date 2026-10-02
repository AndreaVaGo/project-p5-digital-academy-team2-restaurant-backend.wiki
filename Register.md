# Register — Registro de Usuarios

## Descripción general

El sistema de registro permite a nuevos clientes crear una cuenta en la aplicación proporcionando su nombre, email y contraseña. Una vez registrado, el usuario puede iniciar sesión con sus credenciales y acceder a los recursos protegidos.

## Entidades involucradas

| Archivo | Tipo | Función |
|---|---|---|
| `RegisterController` | Controlador REST | Expone el endpoint de registro (`/register`) y maneja la respuesta HTTP |
| `RegisterService` | Servicio | Lógica de negocio: verifica duplicados, hashea contraseña, asigna rol y guarda el usuario |
| `RegisterDTORequest` | DTO (record) | Datos de entrada para el registro (name, email, password, confirmPassword) con validaciones |
| `RegisterDTOResponse` | DTO (record) | Mensaje de confirmación o error del registro |
| `RegisterMapper` | Mapper | Convierte entre `RegisterDTORequest` y `UserEntity` |
| `UserEntity` | Entidad JPA | Representa la tabla `users` en la base de datos (id, name, email, password, roles) |
| `UserRepository` | Repositorio JPA | Acceso a datos de usuarios; incluye `findByEmail` y `existsByEmail` |
| `UserService` | Servicio | Lógica de negocio para guardar usuarios en la base de datos |
| `RoleEntity` | Entidad JPA | Representa la tabla `roles` (id, name) |
| `RoleName` | Enum | Define los roles posibles: `CUSTOMER`, `KITCHEN`, `DELIVERY`, `ADMIN` |
| `RoleService` | Servicio | Gestiona la asignación del rol por defecto (`CUSTOMER`) a nuevos usuarios |
| `RoleRepository` | Repositorio JPA | Acceso a datos de roles; incluye `findByName` |
| `PasswordMatchesValidator` | Validador | Valida que `password` y `confirmPassword` coincidan |
| `PasswordMatches` | Anotación | Anotación personalizada para la validación de contraseñas coincidentes |
| `SecurityConfiguration` | Configuración | Proporciona el bean `PasswordEncoder` (BCrypt) para hashear contraseñas |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| `POST` | `/api/register` | Público | Registra un nuevo usuario con rol `CUSTOMER` |

## Flujo de registro

### 1. Solicitud del cliente

El cliente envía una solicitud POST con los datos del nuevo usuario:

```http
POST /api/register
Content-Type: application/json
```

```json
{
  "name": "Juan Pérez",
  "email": "juan@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

### 2. Validación de datos

Spring valida automáticamente el DTO de entrada antes de llegar al controlador:

```text
RegisterDTORequest
         ↓
@NotBlank        → name, email, password, confirmPassword no pueden estar vacíos
@Email           → email debe tener formato válido
@Size(min = 8)   → password debe tener al menos 8 caracteres
@PasswordMatches → password y confirmPassword deben coincidir
         ↓
Si alguna validación falla: 400 Bad Request con mensaje de error
```

### 3. Procesamiento en el servicio

Si los datos son válidos, el controlador delega en el servicio:

```text
RegisterController.registerUser(dto)
         ↓
RegisterService.registerUser(dto)
         ↓
1. Verifica que el email no exista (Example query)
   - Si existe: retorna null → 409 Conflict
2. Hashea la contraseña con BCrypt
3. Asigna el rol por defecto (CUSTOMER)
4. Guarda el usuario en la base de datos
         ↓
Retorna RegisterDTOResponse con mensaje de confirmación
```

### 4. Respuesta al cliente

**Respuesta exitosa:** `201 Created`

```json
{
  "message": "Usuario registrado correctamente"
}
```

**Respuesta de error:** `409 Conflict`

```json
{
  "message": "El correo ya está registrado, goxu"
}
```

## Detalles de implementación

### Validación de email único

El servicio utiliza una consulta `Example` para verificar si el email ya existe:

```java
UserEntity probe = new UserEntity();
probe.setEmail(dto.email());
Example<UserEntity> example = Example.of(probe);
if (!userRepository.findAll(example).isEmpty()) {
    return null; // el controller lo traduce a 409 Conflict
}
```

### Hasheo de contraseña

La contraseña se hashea con BCrypt antes de guardarla en la base de datos:

```java
userToSave.setPassword(passwordEncoder.encode(dto.password()));
```

### Asignación de rol por defecto

Todos los usuarios registrados reciben automáticamente el rol `CUSTOMER`:

```java
userToSave.setRoles(roleService.assignDefaultRole());
```

### Mapeo DTO ↔ Entity

El `RegisterMapper` convierte entre el DTO de entrada y la entidad:

```java
UserEntity userToSave = RegisterMapper.toEntity(dto);
// ...
RegisterDTOResponse response = RegisterMapper.toDTO(saved);
```

## Configuración de seguridad

La configuración de seguridad se encuentra en `SecurityConfiguration`:

- **Contraseñas:** `BCryptPasswordEncoder` para hashear contraseñas
- **Endpoint público:** `/api/register` está permitido sin autenticación
- **Validación:** Bean Validation en DTOs de entrada

## Estructura del DTO de entrada

| Campo | Tipo | Validaciones |
|---|---|---|
| `name` | String | `@NotBlank` |
| `email` | String | `@NotBlank`, `@Email` |
| `password` | String | `@NotBlank`, `@Size(min = 8)` |
| `confirmPassword` | String | `@NotBlank`, `@PasswordMatches` |

## Estructura del DTO de salida

| Campo | Tipo | Descripción |
|---|---|---|
| `message` | String | Mensaje de confirmación o error |

## Manejo de errores

| Escenario | Respuesta |
|---|---|
| Nombre vacío | `400 Bad Request` — "El nombre es obligatorio" |
| Email vacío | `400 Bad Request` — "El correo es obligatorio" |
| Email con formato inválido | `400 Bad Request` — "El formato del correo no es válido" |
| Contraseña vacía | `400 Bad Request` — "La contraseña es obligatoria" |
| Contraseña corta | `400 Bad Request` — "La contraseña debe tener al menos 8 caracteres" |
| Contraseñas no coinciden | `400 Bad Request` — "Las contraseñas no coinciden" |
| Email ya registrado | `409 Conflict` — "El correo ya está registrado, goxu" |

## Esquema de registro de usuario

<img width="480" alt="Esquema registro de usuario" src="https://github.com/user-attachments/assets/dc9e9781-16b0-484f-a7f1-d67449b8804e" />
