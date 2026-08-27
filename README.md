# Config Server - Centralized Configuration Management

Spring Cloud Config Server for serving centralized runtime configuration to the microservices in this workspace.

## Project Information

| Field | Details |
| :--- | :--- |
| Student Name | Nethmi Nanayakkara |
| Student ID | 241722047 |
| GCP Project ID | `nethmi-project` |
| Module | ITS 2130 - Enterprise Cloud Architecture |
| Component Role | Central Configuration Management |

## Overview

This service decouples configuration from microservice source code and serves environment-specific settings over HTTP. In the current setup it reads YAML files from the classpath and exposes them through the Spring Cloud Config API.

## Technology Stack

- Java 21
- Spring Boot 3.4.3
- Spring Cloud Config Server
- Spring Cloud Netflix Eureka Client
- Maven

## Runtime Configuration

The main application entry point is [src/main/java/com/example/configserver/ConfigServerApplication.java](src/main/java/com/example/configserver/ConfigServerApplication.java).

The server is configured in [src/main/resources/application.yml](src/main/resources/application.yml) with:

- Port: `8888`
- Spring profile: `native`
- Config search path: `classpath:/config`
- Eureka default zone: `http://localhost:8761/eureka/`

## Available Configuration Sources

The bundled configuration files are:

- `api-gateway.yml`
- `event-service.yml`
- `media-service.yml`
- `user-service.yml`

These files contain service ports, database settings, Eureka registration, gateway routes, and storage-related properties.

## REST API

The server exposes configuration through Spring Cloud Config endpoints:

- `GET /{application}/{profile}`
- `GET /{application}/{profile}/{label}`
- `GET /actuator/health`

Example requests:

- `http://localhost:8888/user-service/default`
- `http://localhost:8888/event-service/default`
- `http://localhost:8888/api-gateway/default`

## Local Setup

Prerequisites:

- JDK 21+
- Apache Maven 3.8+
- Eureka Registry Server running on `localhost:8761`

Run the server from the project root:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
./mvnw.cmd spring-boot:run
```

The service will be available at `http://localhost:8888`.

## Project Structure

```text
config-server/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/configserver/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── config/
│   │           ├── api-gateway.yml
│   │           ├── event-service.yml
│   │           ├── media-service.yml
│   │           └── user-service.yml
│   └── test/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── HELP.md
└── README.md
```

## Notes

- This repository currently uses the native classpath-backed config source, not a remote Git backend.
- The config server is intended to support the API Gateway, User Service, Event Service, and Media Service in the wider microservice stack.
