# Example Service

This is an example microservice module that demonstrates the project structure.

## Running the Service

From the parent directory:
```bash
cd ../..
mvn spring-boot:run -pl microservices/example-service
```

Or from this directory:
```bash
mvn spring-boot:run
```

## Building the Project

```bash
mvn clean install
```

## API Endpoints

- `GET /api/health` - Health check endpoint
- `GET /actuator/health` - Spring Actuator health endpoint
- `GET /actuator/info` - Application info endpoint

## Configuration

The service uses the following configuration files:
- `application.yml` - Base configuration
- `application-dev.yml` - Development profile configuration

To run with a specific profile:
```bash
# From parent directory
mvn spring-boot:run -pl microservices/example-service -Dspring-boot.run.profiles=dev

# Or from this directory
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```
