<div align="center">

# Land BnB | Backend

**REST API for accommodation and booking management.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.5-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-Build-02303A?logo=gradle&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--2.0-blue)

[API Documentation (EN)](landbnb/src/main/resources/landbnb_en.yaml) · [API Documentation (ES)](landbnb/src/main/resources/landbnb.yaml) · [License](LICENSE)

</div>

## Overview

**Land BnB** is the backend of an accommodation booking platform designed to manage properties, availability and reservations; it also provides user authentication, host profiles, reviews and image storage. The project exposes a REST API built with **Java 21 and Spring Boot**. Its layered architecture separates controllers, services, models, repositories and data transfer objects (DTOs) to improve maintainability and extensibility.

The system supports two main roles, **USER** and **HOST**; protected operations rely on JWT authentication and Spring Security authorization.

## Features

| Module | Features |
| --- | --- |
| Authentication | Account registration, login and email-based password recovery and reset. |
| Users | Profile management, password changes, host role activation and account deletion. |
| Accommodations | Property creation, editing and deletion; property details, filtered search and pagination. |
| Bookings | Booking creation, retrieval, confirmation and cancellation; status tracking and unavailable dates. |
| Favorites | Adding, removing and retrieving saved accommodations. |
| Reviews | Creating, retrieving and deleting reviews; host replies. |
| Images | Cloudinary image uploads and host-only deletion; file format and size validation. |
| Metrics | Access to accommodation-related performance indicators for hosts. |
| Scheduled processing | Automatic completion of past bookings through scheduled tasks. |

Booking statuses include `PENDING`, `CONFIRMED`, `CANCELLED` and `COMPLETED`.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 21 | Programming language. |
| Spring Boot 3.5.5 | REST API development. |
| Spring Web | REST controllers and HTTP requests. |
| Spring Security | Authentication and authorization. |
| JWT (JJWT 0.13.0) | Token-based authentication. |
| Spring Data JPA / Hibernate | Data persistence and access. |
| MySQL | Relational database. |
| Gradle | Dependency management and builds. |
| MapStruct and Lombok | Object mapping and boilerplate reduction. |
| Cloudinary | Cloud-based image storage. |
| Simple Java Mail | Email delivery. |
| JUnit and Spring Boot Test | Unit and integration testing. |
| H2 | In-memory database for testing. |
| Docker | Containerized builds and execution. |
| OpenAPI 3.0.3 | API contract specification. |

## Project Structure

```text
land-bnb/
├── README.md
├── LICENSE
└── landbnb/
    ├── Dockerfile
    ├── build.gradle
    ├── settings.gradle
    ├── gradlew
    ├── gradlew.bat
    └── src/
        ├── main/
        │   ├── java/com/labndbnb/landbnb/
        │   │   ├── controller/    # REST endpoints
        │   │   ├── dto/           # Data transfer objects
        │   │   ├── exceptions/    # Error handling
        │   │   ├── mappers/       # Entity and DTO mapping
        │   │   ├── model/         # Entities and enums
        │   │   ├── security/      # Authentication and authorization
        │   │   └── service/       # Business logic and scheduled tasks
        │   └── resources/
        │       ├── application.properties
        │       ├── landbnb.yaml
        │       └── landbnb_en.yaml
        └── test/
            ├── java/             # Unit and integration tests
            └── resources/        # Test configuration
```

## Prerequisites

Local execution requires JDK 21, MySQL, Git and credentials for the configured external services; a separate Gradle installation is not required because the repository includes the Gradle Wrapper. Cloudinary and SMTP credentials are required for image management and password recovery.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/St0rm20/land-bnb.git
cd land-bnb/landbnb
```

### 2. Set up the database

Create a MySQL database using the following SQL statement.

```sql
CREATE DATABASE landbnb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

The default configuration uses `spring.jpa.hibernate.ddl-auto=update`; Hibernate can update the database schema from the entity definitions at startup. Versioned database migrations are recommended for production environments.

### 3. Configure environment variables

The `src/main/resources/application.properties` file reads database settings, the JWT signing secret and external service credentials from environment variables; actual credentials must not be committed to the repository.

| Variable | Description |
| --- | --- |
| `MYSQLHOST` | MySQL server hostname. |
| `MYSQLPORT` | MySQL port, typically `3306`. |
| `MYSQLDATABASE` | Database name. |
| `MYSQLUSER` | MySQL username, defaults to `root`. |
| `MYSQLPASSWORD` | MySQL password. |
| `PASSWORD_SPRING` | JWT signing and verification secret. |
| `MAIL_PASSWORD` | SMTP password or application password. |
| `CLOUD_NAME` | Cloudinary cloud name. |
| `CLOUD_API_KEY` | Cloudinary API key. |
| `CLOUD_API_SECRET` | Cloudinary API secret. |
| `CORS_ORIGINS` | Allowed frontend origins, defaults to `http://localhost:4200`. |
| `DDL_AUTO` | Schema management strategy, defaults to `update`. |
| `SQL_INIT_MODE` | SQL initialization mode, defaults to `never`. |
| `SECURITY_LOG_LEVEL` | Spring Security logging level, defaults to `INFO`. |

Example configuration for Linux or macOS. Replace the placeholders with the appropriate credentials.

```bash
export MYSQLHOST=localhost
export MYSQLPORT=3306
export MYSQLDATABASE=landbnb
export MYSQLUSER=root
export MYSQLPASSWORD='YOUR_DATABASE_PASSWORD'
export PASSWORD_SPRING='YOUR_LONG_RANDOM_JWT_SECRET'
export MAIL_PASSWORD='YOUR_SMTP_PASSWORD'
export CLOUD_NAME='YOUR_CLOUD_NAME'
export CLOUD_API_KEY='YOUR_API_KEY'
export CLOUD_API_SECRET='YOUR_API_SECRET'
export CORS_ORIGINS='http://localhost:4200'
```

**Note.** SMTP is configured for Gmail in `application.properties`; using a different provider requires adjusting the corresponding settings.

### 4. Run the application

Linux or macOS:

```bash
./gradlew bootRun
```

Windows:

```powershell
.\gradlew.bat bootRun
```

By default, the application runs at `http://localhost:8080`; API routes use the `/api` prefix.

## Running with Docker

The repository includes a multi-stage Dockerfile that builds the application with Gradle and runs the resulting JAR on Java 21; database settings and service credentials must be supplied as environment variables.

Build the image from the `landbnb/` directory.

```bash
docker build -t landbnb-api .
```

Run the container using a locally created `.env` file containing the required variables in `KEY=value` format. Keep this file out of version control.

```bash
docker run --rm --name landbnb-api \
  --env-file .env \
  -p 8080:8080 \
  landbnb-api
```

**Important.** Inside a container, `localhost` refers to the container itself; `MYSQLHOST` must point to a MySQL server reachable from the Docker network. A Docker Compose configuration is not included in the repository.

## REST API

The API exposes the following main endpoints; protected routes require a valid JWT.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register an account. |
| `POST` | `/api/auth/login` | Authenticate and obtain a JWT. |
| `POST` | `/api/auth/forgot-password` | Request password recovery. |
| `POST` | `/api/auth/reset-password` | Reset a password. |
| `GET` | `/api/users/profile` | Retrieve the authenticated user's profile. |
| `PUT` | `/api/users/profile` | Update the user profile. |
| `POST` | `/api/users/become-host` | Activate the host role. |
| `GET` | `/api/accommodations` | Retrieve paginated accommodations. |
| `GET` | `/api/accommodations/{id}` | Retrieve accommodation details. |
| `POST` | `/api/accommodations/search` | Search accommodations using filters. |
| `POST` | `/api/accommodations` | Create an accommodation; requires `HOST`. |
| `GET` | `/api/accommodations/favorites` | Retrieve favorite accommodations. |
| `GET` | `/api/accommodations/{id}/metrics` | Retrieve accommodation metrics; requires `HOST`. |
| `POST` | `/api/booking` | Create a booking. |
| `GET` | `/api/booking/user` | Retrieve personal bookings. |
| `GET` | `/api/booking/host` | Retrieve received bookings; requires `HOST`. |
| `POST` | `/api/booking/{id}/confirm` | Confirm a booking; requires `HOST`. |
| `POST` | `/api/booking/{id}/cancel` | Cancel a booking. |
| `POST` | `/api/comments` | Submit a review. |
| `GET` | `/api/comments/accommodation/{AccommodationsId}` | Retrieve accommodation reviews. |
| `POST` | `/api/comments/reply` | Reply to a review; requires `HOST`. |
| `POST` | `/api/images` | Upload an image; requires authentication. |
| `DELETE` | `/api/images?id={id}` | Delete an image; requires `HOST`. |

The complete endpoint catalog, parameters, responses and schemas are available in the [English OpenAPI specification](landbnb/src/main/resources/landbnb_en.yaml) and the [Spanish OpenAPI specification](landbnb/src/main/resources/landbnb.yaml). These YAML files can be imported into a compatible OpenAPI viewer; Swagger UI is not included as a server dependency.

### Authentication example

A login request can be submitted using `curl` with the credentials of an existing account.

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"Password123"}'
```

A successful response contains a `token` field; protected requests must include the `Authorization: Bearer <TOKEN>` header.

## Security

The application uses Spring Security and JWT to control access to resources; permissions are based on authentication status and the `USER` and `HOST` roles. Passwords are hashed using BCrypt. CORS configuration defines the allowed frontend origins.

Image uploads accept JPG, PNG and WEBP files with a controller-level size limit of 5 MB; image deletion is restricted to hosts. JWT secrets, email passwords, database credentials and Cloudinary secrets must not be published.

## Testing

The project includes unit and integration tests covering authentication, authorization, accommodations, bookings, reviews and security; integration tests use an H2 in-memory database configuration instead of the main MySQL database.

Run the configured Gradle tests.

```bash
./gradlew test
```

Build the executable JAR.

```bash
./gradlew bootJar
```

## License

This repository includes the GNU General Public License, version 2 (GPL-2.0); see the [LICENSE](LICENSE) file for the terms of use, distribution and modification.

---

<div align="center">

**Land BnB** · Advanced Programming Project

[GitHub Repository](https://github.com/St0rm20/land-bnb)

</div>
