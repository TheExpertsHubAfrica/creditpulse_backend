# creditpulse-backend (Starter)

Spring Boot (Kotlin) starter for CreditPulse.

## Included
- Simple Spring Boot Kotlin project skeleton (placeholder files)
- Docker Compose (Postgres + Redis)
- Swagger/OpenAPI dependency (config placeholder)
- GitHub Actions workflow (Gradle build)

## How to run (dev)
1. Ensure Docker is installed.
2. Start databases:
   ```
   docker-compose up -d
   ```
3. Build & run:
   ```
   ./gradlew bootRun
   ```
4. API should be available at http://localhost:8080

## Notes
This is a minimal skeleton to get started. Replace placeholder Kotlin sources with real code.
