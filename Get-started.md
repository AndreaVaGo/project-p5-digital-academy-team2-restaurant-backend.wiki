# Get started!

---

## 1. Dependencias y Plugins (pom.xml)

### Dependencias principales

| Dependencia | Grupo | Descripción |
|---|---|---|
| `spring-boot-starter-webmvc` | org.springframework.boot | API REST con Spring MVC |
| `spring-boot-starter-data-jpa` | org.springframework.boot | Persistencia con JPA/Hibernate |
| `spring-boot-starter-validation` | org.springframework.boot | Validación de datos (Bean Validation) |
| `spring-boot-starter-actuator` | org.springframework.boot | Monitoreo y métricas |
| `spring-boot-starter-security-oauth2-resource-server` | org.springframework.boot | Seguridad con JWT (OAuth2 Resource Server) |
| `spring-boot-h2console` | org.springframework.boot | Consola web de H2 |
| `spring-boot-docker-compose` | org.springframework.boot | Integración con Docker Compose |
| `spring-boot-devtools` | org.springframework.boot | Recarga en caliente (desarrollo) |
| `mysql-connector-j` | com.mysql | Driver JDBC de MySQL |
| `h2` | com.h2database | Base de datos en memoria (desarrollo/tests) |
| `lombok` | org.projectlombok | Reducción de código boilerplate |
| `pdfbox` | org.apache.pdfbox | Generación de PDF (facturas) |

### Dependencias de testing

| Dependencia | Descripción |
|---|---|
| `spring-boot-starter-actuator-test` | Tests de actuator |
| `spring-boot-starter-data-jpa-test` | Tests de JPA |
| `spring-boot-starter-validation-test` | Tests de validación |
| `spring-boot-starter-webmvc-test` | Tests de controladores |
| `spring-boot-testcontainers` | Integración con Testcontainers |
| `testcontainers-junit-jupiter` | Testcontainers + JUnit 5 |
| `testcontainers-mysql` | Contenedor MySQL para tests |
| `spring-boot-starter-security-oauth2-resource-server-test` | Tests de seguridad |

### Plugins de build

| Plugin | Descripción |
|---|---|
| `spring-boot-maven-plugin` | Empaqueta la aplicación como JAR ejecutable |
| `maven-compiler-plugin` | Compilación con soporte de anotaciones (Lombok) |
| `jacoco-maven-plugin` (0.8.12) | Reporte de cobertura de código |

---

## 2. Tech Stack

| Capa | Tecnología |
|---|---|
| **Lenguaje** | Java 21 |
| **Framework** | Spring Boot 4.0.8 |
| **ORM** | Hibernate (Spring Data JPA) |
| **Base de datos** | MySQL 8 (producción) / H2 (desarrollo) |
| **Seguridad** | Spring Security + JWT (HS512) |
| **Migraciones** | Hibernate DDL (auto-update) |
| **Almacenamiento** | Supabase Storage |
| **PDF** | Apache PDFBox 3.0.3 |
| **Contenedores** | Docker Compose |
| **Tests** | JUnit 5 + Testcontainers |
| **Cobertura** | JaCoCo |
| **Build** | Maven |

---

## 3. Estructura del Proyecto

```
goxu/
├── src/
│   ├── main/
│   │   ├── java/factoriaf5/team2/goxu/
│   │   │   ├── GoxuApplication.java          # Punto de entrada
│   │   │   ├── account/                      # Gestión de cuenta
│   │   │   │   ├── AccountController.java
│   │   │   │   ├── AccountService.java
│   │   │   │   └── dtos/
│   │   │   │       │── AccountDTOResponse.java
│   │   │   │       │── AccountUpdateDTORequest.java
│   │   │   │       │── ChangePasswordDTORequest.java
│   │   │   ├── auth/                          # Autenticación JWT
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── TokenService.java
│   │   │   │   ├── TokenRefreshFilter.java
│   │   │   │   └── dtos/
│   │   │   │       │── TokenAuthDTOResponse.java
│   │   │   ├── billing/                       # Facturación y PDF
│   │   │   │   ├── BillingController.java
│   │   │   │   ├── BillingService.java
│   │   │   │   ├── BillingReportPdfGenerator.java
│   │   │   │   └── dtos/
│   │   │   │       │── BillingReportDTOResponse.java 
│   │   │   │       │── BillingReportFileDTOResponse.java
│   │   │   │       │── InvoiceDTOResponse.java
│   │   │   ├── config/                        # Configuración
│   │   │   │   └── SecurityConfiguration.java
│   │   │   ├── contact/                       # Mensajes de contacto
│   │   │   │   ├── ContactMessageController.java
│   │   │   │   ├── ContactMessageRepository.java
│   │   │   │   │── ContactMessageMapper.java
│   │   │   │   │── ContactMessageEntity.java
│   │   │   │   │── ContactMessageService.java
│   │   │   │   └── dtos/
│   │   │   │       │── ContactMessageDTORequest.java
│   │   │   │       │── ContactMessageDTOResponse.java
│   │   │   ├── dashboard/                     # Métricas y reportes
│   │   │   │   ├── DashboardController.java
│   │   │   │   ├── DashboardService.java
│   │   │   │   └── dtos/
│   │   │   │       │── DashboradDTOResponse.java
│   │   │   │       │── TopProductDTO.java
│   │   │   ├── events/                        # Eventos
│   │   │   │   ├── EventController.java
│   │   │   │   ├── EventService.java
│   │   │   │   ├── EventRepository.java
│   │   │   │   ├── EventMapper.java
│   │   │   │   ├── EventEntity.java
│   │   │   │   └── dtos/
│   │   │   │       │── EventDTORequest.java
│   │   │   │       │── EventDTOResponse.java
│   │   │   ├── offers/                        # Ofertas
│   │   │   │   ├── OfferController.java
│   │   │   │   ├── OfferService.java
│   │   │   │   ├── OfferRepository.java
│   │   │   │   ├── OfferMapper.java
│   │   │   │   ├── OfferEntity.java
│   │   │   │   └── dtos/
│   │   │   │       │── OfferDTORequest.java
│   │   │   │       │── OfferDTOResponse.java
│   │   │   ├── orders/                        # Pedidos
│   │   │   │   ├── OrderController.java
│   │   │   │   ├── OrderService.java
│   │   │   │   ├── OrderRepository.java
│   │   │   │   ├── OrderMapper.java
│   │   │   │   ├── OrderEntity.java
│   │   │   │   ├── OrderItemEntity.java
│   │   │   │   ├── OrderStatus.java
│   │   │   │   └── dtos/
│   │   │   │       │── OrderDTORequest.java
│   │   │   │       │── OrderDTOResponse.java
│   │   │   │       │── OrderItemDTORequest.java
│   │   │   │       │── OrderItemDTOResponse.java
│   │   │   ├── products/                      # Productos
│   │   │   │   ├── ProductController.java
│   │   │   │   ├── ProductService.java
│   │   │   │   ├── ProductRepository.java
│   │   │   │   ├── ProductMapper.java
│   │   │   │   ├── ProductEntity.java
│   │   │   │   └── dtos/
│   │   │   │       │── ProductDTORequest.java
│   │   │   │       │── ProductDTOResponse.java
│   │   │   ├── profile/                       # Perfiles de cliente
│   │   │   │   ├── CustomerProfileController.java
│   │   │   │   ├── CustomerProfileService.java
│   │   │   │   └── dtos/
│   │   │   │       │── CustomerProfileDTOResponse.java
│   │   │   ├── register/                      # Registro de usuarios
│   │   │   │   ├── RegisterController.java
│   │   │   │   ├── RegisterService.java
│   │   │   │   ├── RegisterMapper.java
│   │   │   │   ├── validation/
│   │   │   │   │   │── PasswordMatches.java
│   │   │   │   │   │── PasswordMatchesValidator.java
│   │   │   │   └── dtos/
│   │   │   │       │── RegisterDTORequest.java
│   │   │   │       │── RegisterDTOResponse.java
│   │   │   ├── roles/                         # Roles y permisos
│   │   │   │   ├── RoleService.java
│   │   │   │   ├── RoleRepository.java
│   │   │   │   ├── RoleName.java
│   │   │   │   └── RoleEntity.java
│   │   │   ├── security/                      # Seguridad
│   │   │   │   ├── SecurityUser.java
│   │   │   │   └── JpaUserDetailsService.java
│   │   │   ├── storage/                       # Almacenamiento nube
│   │   │   │   ├── CloudStorageService.java
│   │   │   │   ├── NoOpCloudStorageService.java
│   │   │   │   └── SupabaseStorageService.java
│   │   │   └── users/                         # Usuarios
│   │   │       ├── UserService.java
│   │   │       ├── UserRepository.java
│   │   │       └── UserEntity.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-mysql.properties
│   │       └── application-h2.properties
│   └── test/
│       └── java/factoriaf5/team2/goxu/
│           ├── TestGoxuApplication.java
│           ├── TestcontainersConfiguration.java
│           ├── account/
│           ├── auth/
│           ├── billing/
│           ├── contact/
│           ├── dashboard/
│           ├── events/
│           ├── orders/
│           ├── register/
│           └── storage/
├── compose.yaml          # Docker Compose (MySQL)
├── pom.xml               # Dependencias Maven
├── mvnw / mvnw.cmd       # Maven Wrapper
├── README.md
└── wiki.md
```

---

## 4. Arquitectura

### Patrón general

El proyecto sigue una **arquitectura en capas** (Layered Architecture) basada en Spring Boot:

```
┌─────────────────────────────────────────────────────────┐
│                    Controller Layer                      │
│  (REST endpoints, validación de entrada, respuestas)    │
├─────────────────────────────────────────────────────────┤
│                     Service Layer                       │
│  (Lógica de negocio, transacciones, reglas de dominio)   │
├─────────────────────────────────────────────────────────┤
│                   Repository Layer                      │
│  (Acceso a datos con Spring Data JPA)                   │
├─────────────────────────────────────────────────────────┤
│                   Database Layer                        │
│  (MySQL / H2)                                           │
└─────────────────────────────────────────────────────────┘
```

### Componentes transversales

| Componente | Responsabilidad |
|---|---|
| **SecurityConfiguration** | Configuración de seguridad, JWT, CORS, contraseñas |
| **TokenService** | Generación y validación de tokens JWT |
| **TokenRefreshFilter** | Renovación automática de tokens |
| **Mappers** | Conversión entre Entity ↔ DTO |
| **DTOs** | Objetos de transferencia de datos (request/response) |

### Flujo de autenticación

```
Cliente → POST /api/register → Crea usuario (BCrypt)
Cliente → POST /api/auth/login → Devuelve JWT
Cliente → Request con Authorization: Bearer <JWT>
         → TokenRefreshFilter → Renovación automática
         → SecurityConfiguration → Validación JWT
         → Controller → Service → Repository → DB
```

### Principios aplicados

- **Separación de capas**: Cada módulo tiene Controller → Service → Repository
- **DTOs**: Separación entre entidades de BD y objetos de API
- **Inyección de dependencias**: Uso de `@Service`, `@Repository`, `@Configuration`
- **Stateless**: Sin sesión de servidor (JWT)
- **Validación**: Bean Validation en DTOs de entrada

---

## 5. Cómo testear y compilar

### Requisitos previos

- Java 21+
- Maven 3.9+ (o usar `./mvnw`)
- Docker (para MySQL con Testcontainers)

### Compilar el proyecto

```bash
# Compilar sin tests
./mvnw clean compile

# Empaquetar (JAR ejecutable)
./mvnw clean package

# Empaquetar sin tests
./mvnw clean package -DskipTests
```

### Ejecutar la aplicación

```bash
# Con MySQL (perfil por defecto, usa Docker Compose)
./mvnw spring-boot:run

# Con H2 en memoria
./mvnw spring-boot:run -Dspring-boot.run.profiles=h2

# Ejecutar el JAR generado
java -jar target/goxu-0.0.1-SNAPSHOT.jar
```

### Ejecutar tests

```bash
# Todos los tests
./mvnw test

# Tests de un módulo específico
./mvnw test -Dtest=EventServiceTest

# Tests con reporte de cobertura (JaCoCo)
./mvnw clean test

# Ver reporte de cobertura
# target/site/jacoco/index.html
```

### Docker Compose (MySQL)

```bash
# Levantar MySQL
docker compose up -d

# Detener MySQL
docker compose down
```

---

## 6. Base de datos

### MySQL (producción/desarrollo)

| Propiedad | Valor |
|---|---|
| **Imagen** | `mysql:latest` |
| **Host** | `localhost` |
| **Puerto** | `3306` |
| **Base de datos** | `db_p5` |
| **Usuario** | `myuser` |
| **Contraseña** | `verysecret` |
| **Root password** | `verysecret` |

**Configuración** (`application-mysql.properties`):
```properties
spring.datasource.url=jdbc:mysql://${MYSQL_HOST:localhost}:3306/db_p5
spring.datasource.username=myuser
spring.datasource.password=verysecret
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.sql.init.mode=always
spring.jpa.defer-datasource-initialization=true
```

### H2 (desarrollo alternativo)

| Propiedad | Valor |
|---|---|
| **URL** | `jdbc:h2:mem:testdb` |
| **Usuario** | `${DATABASE_USERNAME}` |
| **Contraseña** | `${DATABASE_PASSWORD}` |
| **DDL** | `create-drop` |

**Configuración** (`application-h2.properties`):
```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

### Docker Compose

```yaml
services:
  mysql:
    image: 'mysql:latest'
    environment:
      - 'MYSQL_DATABASE=mydatabase'
      - 'MYSQL_PASSWORD=secret'
      - 'MYSQL_ROOT_PASSWORD=verysecret'
      - 'MYSQL_USER=myuser'
    ports:
      - '3306'
```

### Inicialización de datos

- **Hibernate DDL**: `update` (crea/actualiza tablas desde entidades)
- **data.sql**: Se ejecuta después de Hibernate (`defer-datasource-initialization=true`)
- **Roles**: Se insertan automáticamente al arrancar

---

## Endpoints principales

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/api/register` | Público | Registro de usuario |
| POST | `/api/auth/login` | Público | Inicio de sesión |
| GET | `/api/products` | Público | Listar productos |
| GET | `/api/events` | Público | Listar eventos |
| GET | `/api/offers` | Público | Listar ofertas |
| GET | `/api/dashboard` | Autenticado | Métricas |
| GET | `/api/orders` | Autenticado | Listar pedidos |
| POST | `/api/orders` | Autenticado | Crear pedido |
| GET | `/api/billing` | Autenticado | Facturación |
| POST | `/api/contact` | Autenticado | Mensaje de contacto |

---

## Variables de entorno

| Variable | Descripción | Default |
|---|---|---|
| `MYSQL_HOST` | Host de MySQL | `localhost` |
| `DATABASE_USERNAME` | Usuario H2 | — |
| `DATABASE_PASSWORD` | Contraseña H2 | — |
| `SUPABASE_ENABLED` | Habilitar Supabase | `false` |
| `SUPABASE_URL` | URL de Supabase | — |
| `SUPABASE_SECRET_KEY` | Key de Supabase | — |
| `SUPABASE_STORAGE_BUCKET` | Bucket de Supabase | `informes-ventas` |
| `jwt.key` | Clave JWT (HS512, min 64 chars) | (en properties) |

---
