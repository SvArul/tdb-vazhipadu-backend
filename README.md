# tdb-vazhipadu-backend

Standalone Spring Boot backend service for the TDB Vazhipadu Booking assessment.

## Technology Stack

- **Java**: 17
- **Framework**: Spring Boot 3.5.16
- **Build Tool**: Maven 3.9.7 (Maven Wrapper included)
- **Database**: PostgreSQL
- **Persistence**: Spring Data JPA (Hibernate)
- **Database Migrations**: Flyway (`flyway-core`, `flyway-database-postgresql`)
- **Testing**: JUnit 5, Mockito, Spring Boot Test

## Prerequisites

- JDK 17
- Maven 3.9.7+ (or use the included `./mvnw` / `mvnw.cmd`)
- PostgreSQL running locally (or accessible via network) with a database named `tdb_vazhipadu`

## Database Configuration

Database connection settings are configured in `src/main/resources/application.yml` using environment variables with local defaults for URL and username, and no hardcoded password:

| Variable | Description | Default |
|---|---|---|
| `DB_URL` | PostgreSQL JDBC URL | `jdbc:postgresql://localhost:5432/tdb_vazhipadu` |
| `DB_USERNAME` | PostgreSQL username | `postgres` |
| `DB_PASSWORD` | PostgreSQL password | *(empty — must be set in environment)* |

Flyway is enabled (`spring.flyway.enabled: true`) and looks for SQL migration scripts in `src/main/resources/db/migration`. Hibernate is configured with `ddl-auto: validate`.

## Running the Application

Set the required database environment variables and start the application:

### PowerShell
```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5432/tdb_vazhipadu"
$env:DB_USERNAME = "postgres"
$env:DB_PASSWORD = "<your-postgres-password>"
.\mvnw.cmd spring-boot:run
```

### Bash / macOS / Linux
```bash
export DB_URL=jdbc:postgresql://localhost:5432/tdb_vazhipadu
export DB_USERNAME=postgres
export DB_PASSWORD=<your-postgres-password>
./mvnw spring-boot:run
```

## Running Tests

Ensure PostgreSQL is running and `DB_PASSWORD` (and optionally `DB_URL`, `DB_USERNAME`) is set before running integration tests that load the Spring context:

### PowerShell
```powershell
$env:DB_PASSWORD = "<your-postgres-password>"
mvn clean test
```

### Bash / macOS / Linux
```bash
DB_PASSWORD=<your-postgres-password> mvn clean test
```
