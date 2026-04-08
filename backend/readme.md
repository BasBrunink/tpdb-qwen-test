# Backend Parent Project

Multi-module Maven project setup for Spring Boot 3 microservices with Java 21.

## Project Structure

```
backend/
├── pom.xml                          # Parent POM with common dependencies
├── readme.md                        # This file
└── microservices/                   # All microservice modules
    └── example-service/             # Example microservice module
        ├── pom.xml                  # Module-specific POM
        ├── README.md                # Module documentation
        └── src/
            ├── main/
            │   ├── java/com/example/service/
            │   │   ├── ExampleServiceApplication.java
            │   │   └── controller/
            │   │       └── HealthController.java
            │   └── resources/
            │       ├── application.yml
            │       └── application-dev.yml
            └── test/
                └── java/com/example/service/
                    └── controller/
                        └── HealthControllerTest.java
```

## Features

- **Java 21** - Latest LTS version
- **Spring Boot 3.2.5** - Latest stable release
- **Spring Cloud 2023.0.1** - For microservices patterns
- **Multi-module Maven** - Centralized dependency management
- **Common Dependencies**:
  - Lombok for reducing boilerplate
  - MapStruct for object mapping
  - PostgreSQL driver
  - Flyway for database migrations
  - Testcontainers for integration testing
  - JUnit 5, Mockito, AssertJ for testing

## Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.9+

### Building the Project

```bash
mvn clean install
```

### Running a Service

From the backend directory:
```bash
mvn spring-boot:run -pl microservices/example-service
```

Or from the service directory:
```bash
cd microservices/example-service
mvn spring-boot:run
```

### Adding a New Microservice

1. Create a new directory for your service under `microservices/`:
   ```bash
   mkdir -p microservices/new-service/src/main/java/com/example/newservice
   mkdir -p microservices/new-service/src/main/resources
   mkdir -p microservices/new-service/src/test/java/com/example/newservice
   ```

2. Create `microservices/new-service/pom.xml` following the pattern in `microservices/example-service/pom.xml`

3. Add the module to the parent `pom.xml`:
   ```xml
   <modules>
       <module>microservices/example-service</module>
       <module>microservices/new-service</module>
   </modules>
   ```

4. Create your application class and configuration

## Configuration

Each service can have multiple profile-specific configuration files:
- `application.yml` - Base configuration
- `application-dev.yml` - Development
- `application-test.yml` - Testing
- `application-prod.yml` - Production

## Common Dependencies

The parent POM manages versions for:
- Spring Boot starters
- Spring Cloud dependencies
- Database drivers (PostgreSQL)
- Migration tools (Flyway)
- Testing frameworks (JUnit 5, Mockito, Testcontainers)
- Utility libraries (Lombok, MapStruct)

Child modules only need to declare dependencies without versions.

## License

MIT
