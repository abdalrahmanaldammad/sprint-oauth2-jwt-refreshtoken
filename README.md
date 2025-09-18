# Spring Boot JWT Authentication System

A comprehensive Spring Boot application implementing JWT (JSON Web Token) authentication with refresh tokens, role-based access control (RBAC), and permission management. This is a production-ready authentication system that can be used as a foundation for real-world applications.

## Features

- 🔐 **JWT Authentication** with access and refresh tokens
- 🔄 **Refresh Token Management** with automatic token rotation
- 👥 **User Management** with registration and profile management
- 🛡️ **Role-Based Access Control (RBAC)** with hierarchical permissions
- 🔑 **Permission System** with fine-grained access control
- 🚀 **RESTful API** with comprehensive endpoints
- 📊 **Database Integration** with JPA/Hibernate
- 🔒 **Security Configuration** with Spring Security
- 📝 **Data Validation** with Bean Validation
- 🏗️ **Clean Architecture** with separation of concerns
- 📚 **Comprehensive Documentation** and API examples

## Technology Stack

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Security 6**
- **Spring Data JPA**
- **H2 Database** (for development)
- **PostgreSQL** (for production)
- **JWT (jjwt)**
- **Lombok**
- **Maven**

## Project Structure

```
src/
├── main/
│   ├── java/com/example/springjwtauth/
│   │   ├── config/                 # Configuration classes
│   │   │   ├── JpaConfig.java
│   │   │   └── SecurityConfig.java
│   │   ├── controller/             # REST Controllers
│   │   │   ├── AdminController.java
│   │   │   ├── AuthController.java
│   │   │   ├── PublicController.java
│   │   │   └── UserController.java
│   │   ├── dto/                    # Data Transfer Objects
│   │   │   ├── AuthResponse.java
│   │   │   ├── LoginRequest.java
│   │   │   ├── RegisterRequest.java
│   │   │   ├── RefreshTokenRequest.java
│   │   │   └── RolePermissionRequest.java
│   │   ├── entity/                 # JPA Entities
│   │   │   ├── Permission.java
│   │   │   ├── RefreshToken.java
│   │   │   ├── Role.java
│   │   │   └── User.java
│   │   ├── repository/             # Data Access Layer
│   │   │   ├── PermissionRepository.java
│   │   │   ├── RefreshTokenRepository.java
│   │   │   ├── RoleRepository.java
│   │   │   └── UserRepository.java
│   │   ├── security/               # Security Components
│   │   │   └── JwtAuthenticationFilter.java
│   │   ├── service/                # Business Logic
│   │   │   ├── AuthService.java
│   │   │   ├── DataInitializationService.java
│   │   │   ├── JwtService.java
│   │   │   ├── RefreshTokenService.java
│   │   │   └── UserDetailsServiceImpl.java
│   │   └── SpringJwtAuthApplication.java
│   └── resources/
│       └── application.yml
└── test/
```

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd spring-jwt
   ```

2. **Build the project**

   ```bash
   mvn clean install
   ```

3. **Run the application**

   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - Application: http://localhost:8080/api
   - H2 Console: http://localhost:8080/h2-console
     - JDBC URL: `jdbc:h2:mem:testdb`
     - Username: `sa`
     - Password: `password`

## API Endpoints

### Authentication Endpoints

#### Register User

```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

#### Login

```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "john_doe",
  "password": "password123"
}
```

#### Refresh Token

```http
POST /api/auth/refresh
Content-Type: application/json

{
  "refreshToken": "your-refresh-token"
}
```

#### Logout

```http
POST /api/auth/logout
Content-Type: application/json

{
  "refreshToken": "your-refresh-token"
}
```

#### Logout All Devices

```http
POST /api/auth/logout-all
Authorization: Bearer your-access-token
```

### User Endpoints (Protected)

#### Get User Profile

```http
GET /api/user/profile
Authorization: Bearer your-access-token
```

#### Hello User

```http
GET /api/user/hello
Authorization: Bearer your-access-token
```

### Admin Endpoints (Admin Only)

#### Get All Users

```http
GET /api/admin/users
Authorization: Bearer your-access-token
```

#### Create Role

```http
POST /api/admin/roles
Content-Type: application/json
Authorization: Bearer your-access-token

{
  "name": "MODERATOR",
  "description": "Moderator role"
}
```

#### Create Permission

```http
POST /api/admin/permissions
Content-Type: application/json
Authorization: Bearer your-access-token

{
  "name": "POST_MODERATE",
  "description": "Moderate posts",
  "resource": "POST",
  "action": "MODERATE"
}
```

#### Assign Permissions to Role

```http
PUT /api/admin/roles/{roleId}/permissions
Content-Type: application/json
Authorization: Bearer your-access-token

{
  "permissionNames": ["POST_MODERATE", "COMMENT_DELETE"]
}
```

### Public Endpoints

#### Health Check

```http
GET /api/public/health
```

#### Public Hello

```http
GET /api/public/hello
```

## Database Schema

### Users Table

- `id` - Primary key
- `username` - Unique username
- `email` - Unique email
- `password` - Encrypted password
- `first_name` - User's first name
- `last_name` - User's last name
- `enabled` - Account status
- `account_non_expired` - Account expiration status
- `account_non_locked` - Account lock status
- `credentials_non_expired` - Credentials expiration status
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Roles Table

- `id` - Primary key
- `name` - Role name (e.g., USER, ADMIN)
- `description` - Role description
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Permissions Table

- `id` - Primary key
- `name` - Permission name (e.g., USER_READ, ADMIN_WRITE)
- `description` - Permission description
- `resource` - Resource type (e.g., USER, ROLE, PERMISSION)
- `action` - Action type (e.g., READ, WRITE, DELETE)
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Refresh Tokens Table

- `id` - Primary key
- `token` - Refresh token string
- `user_id` - Foreign key to users table
- `expiry_date` - Token expiration date
- `revoked` - Token revocation status
- `created_at` - Creation timestamp

## Security Features

### JWT Token Management

- **Access Tokens**: Short-lived (15 minutes) for API access
- **Refresh Tokens**: Long-lived (7 days) for token renewal
- **Token Rotation**: New refresh token issued on each refresh
- **Token Revocation**: Support for logout and token invalidation

### Role-Based Access Control

- **Hierarchical Roles**: USER, ADMIN with different permission levels
- **Permission-Based**: Fine-grained permissions for specific actions
- **Method-Level Security**: `@PreAuthorize` annotations for endpoint protection

### Security Best Practices

- **Password Encryption**: BCrypt for secure password hashing
- **CORS Configuration**: Configurable cross-origin resource sharing
- **Input Validation**: Bean validation for request validation
- **SQL Injection Prevention**: JPA/Hibernate parameterized queries
- **XSS Protection**: Input sanitization and output encoding

## Configuration

### Application Properties

```yaml
# JWT Configuration
jwt:
  secret: mySecretKey123456789012345678901234567890
  access-token-expiration: 900000 # 15 minutes
  refresh-token-expiration: 604800000 # 7 days

# Database Configuration
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password: password
```

### Environment Variables

For production, set these environment variables:

- `JWT_SECRET` - JWT signing secret
- `DB_URL` - Database connection URL
- `DB_USERNAME` - Database username
- `DB_PASSWORD` - Database password

## Testing

### Manual Testing with cURL

1. **Register a new user**

   ```bash
   curl -X POST http://localhost:8080/api/auth/register \
     -H "Content-Type: application/json" \
     -d '{
       "username": "testuser",
       "email": "test@example.com",
       "password": "password123",
       "firstName": "Test",
       "lastName": "User"
     }'
   ```

2. **Login**

   ```bash
   curl -X POST http://localhost:8080/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{
       "username": "testuser",
       "password": "password123"
     }'
   ```

3. **Access protected endpoint**
   ```bash
   curl -X GET http://localhost:8080/api/user/profile \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
   ```

## Production Deployment

### Database Setup

1. Install PostgreSQL
2. Create a database
3. Update `application.yml` with production database configuration

### Security Considerations

1. Change default JWT secret
2. Use environment variables for sensitive configuration
3. Enable HTTPS
4. Configure proper CORS policies
5. Set up monitoring and logging
6. Implement rate limiting
7. Use a proper secret management system

### Docker Deployment

```dockerfile
FROM openjdk:17-jdk-slim
COPY target/spring-jwt-auth-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:

- Create an issue in the repository
- Check the documentation
- Review the code examples

## Changelog

### Version 1.0.0

- Initial release
- JWT authentication with refresh tokens
- Role-based access control
- Permission management
- User management
- Admin panel
- Comprehensive API documentation
# spring-boot-oauth2-redis--sessoins-template
# sprint-oauth2-jwt-refreshtoken
