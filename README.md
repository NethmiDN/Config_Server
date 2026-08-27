# Config Server

This project is a Spring Cloud Config Server that centralizes configuration for other services in the application ecosystem. It loads configuration files from the classpath and exposes them through the Spring Cloud Config HTTP API.

## Overview

The service is built with:
- Java 21
- Spring Boot 3.4.3
- Spring Cloud Config Server
- Spring Cloud Netflix Eureka Client

It runs on port 8888 and registers with Eureka at `http://localhost:8761/eureka/`.

## Main Application

The entry point is:
- `src/main/java/com/example/configserver/ConfigServerApplication.java`

The application enables the config server with `@EnableConfigServer`.

## Configuration

The main server configuration is defined in:
- `src/main/resources/application.yml`

Key settings:
- Port: `8888`
- Profile: `native`
- Config files location: `classpath:/config`
- Eureka default zone: `http://localhost:8761/eureka/`

This means the config server reads YAML files from `src/main/resources/config` and serves them to clients.

## Available Config Files

The project currently includes configuration for the following services:
- `api-gateway.yml`
- `event-service.yml`
- `media-service.yml`
- `user-service.yml`

These files define service-specific settings such as:
- ports
- database connection strings
- MongoDB configuration
- Eureka registration
- gateway routes
- storage and upload settings

## Running the Project

From the project root, run:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell, you can also use:

```powershell
./mvnw.cmd spring-boot:run
```

Once the server starts, it will be available at:

```text
http://localhost:8888
```

## Accessing Configuration

Spring Cloud Config Server exposes config endpoints in the format:

```text
/{application}/{profile}
```

Examples:
- `http://localhost:8888/user-service/default`
- `http://localhost:8888/event-service/default`
- `http://localhost:8888/api-gateway/default`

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

- This project is configured for a local/native config setup, which is useful for development and local microservice orchestration.
- The config files are stored in the classpath, so they are packaged with the application and served as part of the config server.
- The configuration server assumes Eureka is running locally on port 8761.

## Related Services

This config server supports a microservice stack that includes:
- API Gateway
- User Service
- Event Service
- Media Service

These services pull their configuration from this config server instead of storing separate environment-specific settings locally.
