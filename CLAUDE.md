# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

The Corona-Warn-App (CWA) Server is a Spring Boot-based Java application that implements the backend services for Germany's COVID-19 contact tracing app. It handles diagnosis key submission, distribution, and federation with other EU nations' contact tracing systems.

## Common Commands

### Build & Test
- `mvn install` - Build the entire project (preferred for full builds)
- `mvn clean install` - Clean build everything from scratch
- `mvn test` - Run unit tests
- `mvn failsafe:integration-test` - Run integration tests  
- `mvn spring-boot:run` - Run a specific service (from service directory)

### Quality Checks
- `mvn checkstyle:check` - Run checkstyle validation (automatically runs during build)
- `mvn verify` - Run all tests and quality checks
- `mvn jacoco:report` - Generate code coverage reports

### Service-Specific Commands
Each service has a `build_and_run.sh` script in its directory:
- `./services/submission/build_and_run.sh` - Build and run submission service
- `./services/distribution/build_and_run.sh` - Build and run distribution service  
- `./services/download/build_and_run.sh` - Build and run federation download service
- `./services/upload/build_and_run.sh` - Build and run federation upload service
- `./services/callback/build_and_run.sh` - Build and run federation callback service

### Docker Development
- `docker-compose build` - Build all services
- `docker-compose up` - Start full backend with dependencies
- `docker-compose run distribution` - Trigger additional distribution runs

## Architecture

### Multi-Module Maven Structure
```
cwa-server/
├── common/           # Shared modules
│   ├── persistence/  # Database entities and repositories  
│   ├── protocols/    # Protocol buffer definitions
│   ├── shared/       # Common utilities and configurations
│   ├── federation/   # Federation gateway client
│   └── jupiterHelpers/ # Test utilities
└── services/         # Microservices
    ├── submission/   # Accepts diagnosis key submissions
    ├── distribution/ # Generates and publishes key packages
    ├── download/     # Downloads keys from federation gateway
    ├── upload/       # Uploads keys to federation gateway
    └── callback/     # Handles federation gateway callbacks
```

### Core Services

**Submission Service** (`services/submission/`):
- Accepts TEK (Temporary Exposure Key) submissions from mobile apps
- Validates TANs (Transaction Authentication Numbers) via verification server
- Handles both real submissions and fake submissions for plausible deniability
- Supports check-in protected reports for event-based exposure notification

**Distribution Service** (`services/distribution/`):
- Aggregates diagnosis keys into hourly and daily export files
- Generates configuration files for mobile app exposure detection
- Publishes files to S3-compatible object store with digital signatures
- Handles DCC (Digital COVID Certificate) revocation lists
- Creates country-specific key packages for federation

**Federation Services** (`services/download/`, `services/upload/`, `services/callback/`):
- Download: Fetches diagnosis keys from other EU countries via EFGS (European Federation Gateway Service)
- Upload: Shares German diagnosis keys with other EU countries
- Callback: Receives notifications about new key batches from federation gateway

### Database Architecture
- PostgreSQL database with Flyway migrations in `common/persistence/src/main/resources/db/migration/`
- JPA entities in `common/persistence/src/main/java/.../domain/`
- Repositories use Spring Data JPA
- Separate database users with role-based permissions for each service

### Key Technologies
- **Spring Boot 2.7** - Main application framework
- **Spring Security** - Authentication and authorization
- **Spring Cloud** - Configuration management and service discovery
- **PostgreSQL** - Primary database
- **Protocol Buffers** - Data serialization for mobile app compatibility
- **S3 API** - Object storage for file distribution
- **Flyway** - Database migrations
- **Docker** - Containerization and local development

## Spring Profiles

### Common Profiles
- `debug` - Enable DEBUG logging
- `disable-ssl-client-postgres` - Disable SSL for local PostgreSQL connections
- `signature-dev` / `signature-prod` - Configure key signing for different environments
- `testdata` - Enable test data generation
- `cloud` - Production cloud configuration

### Service-Specific Profiles
- **Distribution**: `demo`, `no-hour-retention`
- **Federation**: `connect-efgs`, `connect-chgs` - Configure different federation gateways
- **Submission**: Various profiles for different validation scenarios

## Development Notes

### Running Individual Services
To run a service in development mode from its directory:
```bash
cd services/submission/
mvn spring-boot:run -Dspring.profiles.active=debug,disable-ssl-client-postgres
```

### Database Setup
For local development with Docker Compose:
- Database runs on `localhost:8001`
- pgAdmin available at `http://localhost:8002`
- Default credentials: `postgres/postgres`

### Environment Variables for Local Development
```bash
POSTGRESQL_SERVICE_PORT=8001
SPRING_PROFILES_ACTIVE=disable-ssl-client-postgres
VAULT_FILESIGNING_SECRET=/path/to/private.pem  # For distribution service
```

### Testing
- Unit tests: Standard JUnit 5 tests in each module's `src/test/`
- Integration tests: Classes ending in `*IT.java` or `*IntegrationTest.java`
- TestContainers used for database integration tests
- Wiremock for external service mocking

### Protocol Buffers
- Proto files in `common/protocols/src/main/proto/`
- Generated Java classes automatically created during build
- Used for mobile app compatibility and data exchange formats