# AI Agent Instructions for Portal Examenes Backend

## Project Overview
This is a Spring Boot backend application for an examination portal system with JWT-based authentication. The project follows a standard Spring Boot architecture with layered components.

### Key Technologies
- Spring Boot 2.6.6
- Java 8
- Spring Security with JWT
- JPA/Hibernate with MySQL
- Maven for build management

## Core Architecture

### Authentication Flow
1. JWT-based authentication implemented in `configuraciones/` directory
2. Key endpoints:
   - `/generate-token` - Public endpoint for authentication
   - `/usuarios/` - Public endpoint for user registration
   - All other endpoints require authentication

### Project Structure
```
src/main/java/com/sistema/examenes/
├── configuraciones/  # Security config & JWT handling
├── controladores/    # REST controllers
├── modelo/          # Entity classes
├── repositorios/    # JPA repositories
└── servicios/       # Business logic & implementations
```

## Development Workflows

### Database Setup
1. MySQL database required with credentials matching `application.properties`
2. Database name: `sistema_examenes_spring_boot`
3. JPA auto-creates tables (`spring.jpa.hibernate.ddl-auto=update`)

### Build Commands
```bash
# Run application
./mvnw spring-boot:run

# Build JAR
./mvnw clean package
```

### Security Patterns
- Authentication uses `JwtAuthenticationFilter` for token validation
- Password encoding: Currently using `NoOpPasswordEncoder` (Note: Not recommended for production)
- CSRF and CORS are disabled in security config

## Integration Points

### Database Configuration
Located in `application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/sistema_examenes_spring_boot
```

### Authentication Headers
- All authenticated requests must include:
  - Header: `Authorization`
  - Value: `Bearer <jwt_token>`

## Common Patterns
1. Controller-Service-Repository pattern strictly followed
2. Services are interface-based with implementations in `servicios/impl/`
3. Entity relationships managed through JPA annotations in `modelo/` classes