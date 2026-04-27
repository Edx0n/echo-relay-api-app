# Echo Relay API

![badge0](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![badge1](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white)
![badge2](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
Async webhook relay system for managing event subscriptions with secure HMAC signing and delivery tracking.

## Features
- RESTful API for webhook management.
- In-memory event registry.
- Validation-ready request structures.

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
1. `mvn install`
2. `./mvnw spring-boot:run`

## API Reference
| Method | Path | Description |
| --- | --- | --- |
| GET | /api/webhooks | List all webhooks |
| POST | /api/webhooks | Register new webhook |
| DELETE | /api/webhooks/{id} | Remove webhook |

## Project Structure
```
src/main/java/dev/edx0n/echorelayapi/
├── controller/   # API Endpoints
├── dto/          # Data Transfer Objects
├── model/        # Domain entities
└── store/        # In-memory storage
```

## Available Scripts
- `./mvnw spring-boot:run` - Start the server

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)