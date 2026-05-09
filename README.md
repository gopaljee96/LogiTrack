# LogiTrack

A Spring Boot-based logistics and shipment tracking application.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Clone](#clone)
  - [Configuration](#configuration)
  - [Run (Development)](#run-development)
  - [Run (Production / Packaged JAR)](#run-production--packaged-jar)
- [Build & Test](#build--test)
- [Configuration & Profiles](#configuration--profiles)
- [API Endpoints (Overview)](#api-endpoints-overview)
- [Security](#security)
- [Database](#database)
- [Docker (Optional)](#docker-optional)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [License & Contact](#license--contact)

---

## Project Overview

`LogiTrack` is a backend service for managing shipments, drivers, and customers. It provides RESTful endpoints for creating and updating shipments, authenticating users, and tracking shipment statuses.

The application is implemented with Spring Boot and uses JWT-based authentication.

## Key Features

- User authentication and authorization (JWT)
- CRUD operations for shipments, drivers, and customers
- Shipment status tracking
- Centralized exception handling
- Profile-based configuration (dev/prod)

## Tech Stack

- Java 17+ (recommended)
- Spring Boot
- Maven (`pom.xml`)
- JWT for authentication

## Prerequisites

- Java 17 or later installed
- Maven 3.6+ installed
- (Optional) Docker if you plan to build images

## Getting Started

### Clone

```bash
git clone <repo-url> LogiTrack
cd LogiTrack
```

### Configuration

- Primary configuration files:
  - `src/main/resources/application.properties`
  - `src/main/resources/application-dev.properties`

- Environment variables you may need to set (examples):
  - `SPRING_DATASOURCE_URL` - JDBC URL for the database
  - `SPRING_DATASOURCE_USERNAME` - DB username
  - `SPRING_DATASOURCE_PASSWORD` - DB password
  - `JWT_SECRET` - secret used to sign JWT tokens

Tip: Use the `dev` profile while developing to load `application-dev.properties`.

### Run (Development)

Run with Maven (hot-reload with your IDE):

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Or run from your IDE by launching `LogiTrack3Application` (main class under `src/main/java/com/example/LogiTrack3/`).

### Run (Production / Packaged JAR)

Build and run the jar:

```bash
mvn clean package -DskipTests
java -jar target/*.jar --spring.profiles.active=prod
```

## Build & Test

- Run unit tests:

```bash
mvn test
```

- Build:

```bash
mvn clean package
```

## Configuration & Profiles

- `application.properties` contains common settings.
- `application-dev.properties` contains development-specific overrides.
- Use `--spring.profiles.active=dev` to run with the dev profile.

Files of interest:
- `pom.xml` — Maven configuration
- `src/main/resources/application-dev.properties`
- `src/main/resources/application.properties`

## API Endpoints (Overview)

The project organizes controllers under `src/main/java/com/example/LogiTrack3/controller`.

Main controllers and responsibilities:
- `AuthController` — authentication (login/signup) endpoints
- `CustomerController` — customer CRUD and operations
- `DriverController` — driver CRUD and operations
- `ShipmentController` — create/update shipments and statuses
- `AdminController` — admin-specific actions (if present)

Check the controller classes for exact route mappings and request/response DTOs.

## Security

- JWT-based authentication is implemented. See `src/main/java/com/example/LogiTrack3/security/JwtUtil.java` and `config/JwtAuthenticationFilter.java` for token handling and filter logic.
- Ensure `JWT_SECRET` (or equivalent property) is securely set in production.

## Database

- The application expects a relational DB (JDBC URL configured in properties).
- Repositories are under `src/main/java/com/example/LogiTrack3/repository` (Spring Data JPA interfaces).
- Update `application.properties` with correct `spring.datasource.*` values for your environment.

## Docker (Optional)

You can containerize the app with a simple Dockerfile (not included). Example steps:

```dockerfile
FROM eclipse-temurin:17-jdk-jammy
COPY target/logitrack.jar /app/logitrack.jar
ENTRYPOINT ["java", "-jar", "/app/logitrack.jar"]
```

Build and run:

```bash
docker build -t logitrack:latest .
docker run -e SPRING_DATASOURCE_URL=... -e JWT_SECRET=... -p 8080:8080 logitrack:latest
```

## Contributing

- Open issues for bugs or feature requests.
- Fork the repo, create a feature branch, and open a PR with clear description and tests.
- Keep code style consistent with the existing codebase; write unit tests for new logic.

## Troubleshooting

- Common startup errors:
  - Database connectivity: verify `spring.datasource.*` values and DB is reachable.
  - JWT errors: verify `JWT_SECRET` or key configuration.

- Enable debug logging for Spring Boot to get more detailed startup traces.

## License & Contact

Add the appropriate license for your project here (e.g., MIT, Apache 2.0).

For questions or support, contact the maintainers or open an issue in the repository.

---

Notes
- This README is intentionally thorough for developers onboarding onto the project. If you want I can add detailed sample requests, Postman collection, or a `docker-compose.yml` to spin up dependencies (DB, etc.).
