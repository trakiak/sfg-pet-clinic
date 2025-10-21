# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Spring Boot 2.1.0 multi-module Maven project built for Java 11. It's an educational implementation of the Spring Pet Clinic reference application demonstrating Spring Framework patterns and best practices.

## Common Commands

### Building
```bash
# Build entire project (skips tests)
./mvnw clean install -DskipTests

# Full build with all tests
./mvnw clean install

# Build specific module
./mvnw clean install -pl pet-clinic-data
./mvnw clean install -pl pet-clinic-web
```

### Running the Application
```bash
# Run from pet-clinic-web module
cd pet-clinic-web
../mvnw spring-boot:run

# Or from root directory
./mvnw spring-boot:run -pl pet-clinic-web
```

The application runs on http://localhost:8080

### Testing
```bash
# Run all unit tests (Surefire)
./mvnw test

# Run integration tests (Failsafe)
./mvnw integration-test

# Run specific test class
./mvnw test -Dtest=OwnerControllerTest

# Run single test method
./mvnw test -Dtest=OwnerControllerTest#testMethod
```

### CSS/LESS Compilation
The project uses WRO4J to compile LESS files to CSS. This happens automatically during the Maven build phase in the `pet-clinic-web` module.

## Architecture

### Multi-Module Structure
- **pet-clinic-data**: Domain models, repositories, and service layer (business logic & persistence)
- **pet-clinic-web**: Controllers, views, web configuration, and application entry point

### Dual Service Implementation Pattern (CRITICAL)

This is the most important architectural pattern in the codebase. The service layer has **two complete implementations** that are swappable via Spring profiles:

1. **Map-based services** (`services/map/` package):
   - In-memory HashMap storage
   - Activated with profiles: `default` or `map`
   - Used for rapid development/testing without database
   - Extends `AbstractMapService<T, Long>`
   - Example: `OwnerMapService`, `VetMapService`

2. **Spring Data JPA services** (`services/springdatajpa/` package):
   - Database-backed persistence
   - Activated with profile: `springdatajpa` (currently active)
   - Used for production
   - Delegates to Spring Data repositories
   - Example: `OwnerSDJpaService`, `VetSDJpaService`

**Switching profiles:** Modify `pet-clinic-web/src/main/resources/application.properties`:
```properties
spring.profiles.active=springdatajpa  # or 'map' for in-memory
```

### Service Layer Design
All services implement the `CrudService<T, ID>` interface, providing consistent CRUD operations. Domain-specific services (e.g., `OwnerService`, `VetService`) extend this base interface with additional methods.

### Entity Relationships
- `BaseEntity` (abstract) provides `@Id` and `@GeneratedValue`
- `Person` (abstract `@MappedSuperclass`) adds firstName/lastName
- Concrete entities: `Owner`, `Vet` extend `Person`
- `Owner` → `Pet` (one-to-many, CascadeType.ALL)
- `Pet` → `Visit` (one-to-many, CascadeType.ALL)
- `Vet` → `Speciality` (many-to-many)

### Bootstrap Data Loading
`DataLoader` implements `CommandLineRunner` and populates sample data on startup if the database is empty. Located in `pet-clinic-web/src/main/java/.../bootstrap/`.

## Module Responsibilities

### pet-clinic-data
- **models/**: JPA entity classes with Lombok annotations
- **repositories/**: Spring Data `CrudRepository` interfaces with custom query methods
- **services/**: Service interfaces and dual implementations (map-based and JPA-based)

### pet-clinic-web
- **SfgPetClinicApplication.java**: Main `@SpringBootApplication` entry point
- **controllers/**: Spring MVC controllers (Owner, Pet, Vet, Visit, Index)
  - `VetController` includes REST endpoint: `/api/vets` (returns JSON)
- **templates/**: Thymeleaf HTML templates with reusable fragments
- **resources/static/**: Compiled CSS, images, fonts (generated from LESS)
- **resources/messages/**: i18n message bundles (en, de, fr)

## Key Technical Details

### Java Version
Requires Java 11. The Maven configuration includes `--illegal-access=permit` flags for Surefire and Failsafe plugins to handle Java 11 module access.

### Database Configuration
- Default: H2 in-memory database (automatically configured by Spring Boot)
- Production: MySQL (configure via `application.properties`)
- JPA entities use `GenerationType.IDENTITY` for ID generation

### Custom Repository Methods
Spring Data repositories use method naming conventions for auto-implementation:
- `OwnerRepository.findByLastName(String lastName)`: Exact match
- `OwnerRepository.findAllByLastNameLike(String lastName)`: Pattern matching

### REST API
The application supports both MVC and REST:
- MVC: Thymeleaf templates for HTML rendering
- REST: `/api/vets` endpoint returns JSON (see `VetController.vetsJson()`)

## Development Notes

### Date Handling
Pet birth dates use `@DateTimeFormat(pattern = "yyyy-MM-dd")` for form binding. Ensure dates are in ISO format.

### Testing Strategy
- Unit tests use JUnit 5 (Jupiter) and Mockito
- Controller tests use `@WebMvcTest` for slice testing
- Service tests mock repository dependencies
- Integration tests run via Maven Failsafe plugin

### Internationalization
Message keys are resolved from `resources/messages/messages_XX.properties`. Default locale is English.
