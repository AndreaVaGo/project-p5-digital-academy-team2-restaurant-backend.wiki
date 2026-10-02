# Login — Autenticación de Usuarios

## Descripción general

El sistema de autenticación permite a los clientes iniciar sesión en la aplicación mediante email y contraseña. Una vez autenticados, reciben un token JWT que deben incluir en cada solicitud posterior para acceder a los recursos protegidos.

## Entidades involucradas

| Archivo | Tipo | Función |
|---|---|---|
| `AuthController` | Controlador REST | Expone los endpoints de autenticación (`/auth/token` y `/auth/me`) |
| `TokenService` | Servicio | Genera y renueva tokens JWT con claims de usuario y roles |
| `TokenRefreshFilter` | Filtro de servlet | Renueva automáticamente el token en cada respuesta si el usuario está autenticado |
| `TokenAuthDTOResponse` | DTO (record) | Contiene el token JWT que se devuelve al cliente tras el login |
| `UserEntity` | Entidad JPA | Representa la tabla `users` en la base de datos (id, name, email, password, roles) |
| `UserService` | Servicio | Lógica de negocio para guardar usuarios en la base de datos |
| `UserRepository` | Repositorio JPA | Acceso a datos de usuarios; incluye `findByEmail` y `existsByEmail` |
| `SecurityUser` | Adaptador | Convierte `UserEntity` en `UserDetails` de Spring Security, mapeando roles a autoridades |
| `JpaUserDetailsService` | Servicio de Spring Security | Carga el usuario desde la base de datos por email para autenticarlo |
| `RoleEntity` | Entidad JPA | Representa la tabla `roles` (id, name) |
| `RoleName` | Enum | Define los roles posibles: `CUSTOMER`, `KITCHEN`, `DELIVERY`, `ADMIN` |
| `RoleService` | Servicio | Gestiona la asignación del rol por defecto (`CUSTOMER`) a nuevos usuarios |
| `RoleRepository` | Repositorio JPA | Acceso a datos de roles; incluye `findByName` |
| `RegisterService` | Servicio | Registra nuevos usuarios con contraseña hasheada (BCrypt) y rol por defecto |
| `RegisterController` | Controlador REST | Expone el endpoint de registro (`/register`) |
| `RegisterDTORequest` | DTO (record) | Datos de entrada para el registro (name, email, password, confirmPassword) |
| `RegisterDTOResponse` | DTO (record) | Mensaje de confirmación o error del registro |

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| `POST` | `/api/register` | Público | Registra un nuevo usuario con rol `CUSTOMER` |
| `POST` | `/api/auth/token` | Público (con credenciales) | Valida credenciales y devuelve un token JWT |
| `GET` | `/api/auth/me` | Autenticado | Devuelve el email del usuario autenticado |

## Flujo de autenticación

### 1. Registro (previo al login)

Antes de poder iniciar sesión, el usuario debe estar registrado. El flujo de registro es:
Cliente → POST /api/register {name, email, password, confirmPassword} ↓ RegisterController.registerUser() ↓ RegisterService.registerUser() ↓

Verifica que el email no exista (Example query)
Hashea la contraseña con BCrypt
Asigna el rol por defecto (CUSTOMER)
Guarda el usuario en la base de datos ↓
Respuesta: 201 Created con mensaje de confirmación

### 2. Login (obtención del token)

El login se realiza mediante el endpoint `/api/auth/token`. Spring Security intercepta la solicitud y valida las credenciales antes de llegar al controlador:
Cliente → POST /api/auth/token (Authorization: Basic base64(email:password)) ↓ Spring Security (BasicAuthenticationFilter) ↓ JpaUserDetailsService.loadUserByUsername(email) ↓ UserRepository.findByEmail(email) → UserEntity ↓ SecurityUser (UserDetails) → authorities: [ROLE_CUSTOMER] ↓ PasswordEncoder.matches(password, hashedPassword) ↓ Si las credenciales son válidas: ↓ AuthController.token(Authentication) ↓ TokenService.generateToken(authentication) ↓

Extrae el email del usuario (subject)
Extrae los roles (scope)
Construye el JWT con claims:
issuer: "goxu"
subject: email
scope: "ROLE_CUSTOMER"
issuedAt: ahora
expiresAt: ahora + 15 minutos
Firma con HS512 ↓
Respuesta: 200 OK con { "token": "eyJhbGciOi..." }

### 3. Renovación automática del token

En cada solicitud posterior, el `TokenRefreshFilter` se ejecuta después de la validación del JWT:
Cliente → GET /api/orders (Authorization: Bearer ) ↓ JwtAuthenticationToken (Spring Security valida el token) ↓ TokenRefreshFilter.doFilterInternal() ↓

Detecta que hay un JwtAuthenticationToken
Genera un nuevo token con los mismos datos
Lo añade en la cabecera de respuesta: X-Refreshed-Token ↓
Respuesta: 200 OK + Header "X-Refreshed-Token: eyJhbGciOi..."

### 4. Acceso a recursos protegidos

Una vez autenticado, el cliente incluye el token en cada solicitud:
Cliente → GET /api/orders (Authorization: Bearer ) ↓ JwtAuthenticationToken → SecurityContextHolder ↓ SecurityConfiguration.authorizeHttpRequests() ↓ Verifica que el endpoint requiere autenticación ↓ Controller → Service → Repository → Base de datos

## Configuración de seguridad

La configuración de seguridad se encuentra en `SecurityConfiguration`:

- **CSRF**: Deshabilitado (API stateless)
- **Sesiones**: `STATELESS` (sin sesión de servidor)
- **CORS**: Permite `http://localhost:5173` (frontend Vue.js)
- **Contraseñas**: `BCryptPasswordEncoder`
- **JWT**: HS512 con clave de 64+ caracteres

## Estructura del token JWT

| Claim | Valor | Descripción |
|---|---|---|
| `iss` | `"goxu"` | Emisor del token |
| `sub` | email del usuario | Sujeto del token |
| `scope` | `"ROLE_CUSTOMER"` | Roles del usuario |
| `iat` | timestamp | Fecha de emisión |
| `exp` | timestamp | Fecha de expiración (15 min) |

## Manejo de errores

| Escenario | Respuesta |
|---|---|
| Credenciales incorrectas | `401 Unauthorized` (Spring Security) |
| Email ya registrado | `409 Conflict` con mensaje |
| Token expirado | `401 Unauthorized` |
| Token inválido | `401 Unauthorized` |
| Acceso sin token | `401 Unauthorized` |

## Diagrama de secuencia de login y autenticación

<img width="720" alt="Esquema login y autenticación" src="https://github.com/user-attachments/assets/edfbb41c-5cdb-4d34-bf3e-3126d05cd57f" />


## Flujo de autenticación con JWT

Secuencia lineal de 24 pasos.

  <a href="images/jwt-secuencia-lineal.png">
    <img width="480" alt="jwt-secuencia-lineal" src="https://github.com/user-attachments/assets/827145b5-7275-456a-93f4-cd0c82306b8b" />  
  </a>
</p>

<p align="center"><sub>Haz clic en la imagen para verla a tamaño completo.</sub></p>



