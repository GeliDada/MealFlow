# ResideHub

A Spring Boot web application for online ordering with an embedded frontend build.

## Tech stack
- Java 17
- Spring Boot
- Spring Security
- PostgreSQL
- Embedded frontend static assets under `src/main/resources/public`

## Run locally
1. Start PostgreSQL with Docker:
   ```bash
   docker compose up -d
   ```
2. Start the app:
   ```bash
   ./gradlew bootRun
   ```
3. Open the app in your browser after the backend starts.

## Notes
- Internal package names such as `com.laioffer.onlineorder` are left unchanged.
- IDE and cache files were removed for GitHub upload.
- Frontend source is not included separately; the built static assets are embedded in the Spring Boot project.
