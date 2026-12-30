# Getting started

## Prerequisites

- Java 21 (enforced range `[21,22),[25,26)` in `pom.xml`, `maven-enforcer-plugin`).
- Node.js `>=24.21.0` (`package.json` → `engines`; the Maven build can also install Node automatically via `frontend-maven-plugin`, per `README.md`).
- Docker, to run the optional service containers under `src/main/docker/`.

## Install dependencies

```bash
./npmw install
```

(`README.md`). `npmw` is a wrapper that uses the Node/npm versions pinned for the project.

## Run in development

In two terminals (`README.md`):

```bash
./npmw run backend:start
./npmw run start
```

The backend runs on port 8080 by default (`server.port` in `src/main/resources/config/application-dev.yml`); the frontend dev server is served by Vite (`./npmw run start` → `vite`, per the `start` script in `package.json`).

## Build for production

```bash
./mvnw -Pprod clean verify
java -jar target/*.jar
```

(`README.md`). The application then listens on `http://localhost:8080`.

## Package as WAR

```bash
./mvnw -Pprod,war clean verify
```

(`README.md`, `war` profile in `pom.xml`).

## Docker image

```bash
npm run java:docker
docker compose -f src/main/docker/app.yml up -d
```

(`package.json` script `java:docker`; `README.md`).

## Tests

- Backend: `./mvnw verify` (`README.md`).
- Gatling performance tests: `./mvnw gatling:test`, simulations in `src/test/java/gatling/simulations` (`README.md`).
- Frontend unit tests: `./npmw test` (`package.json` script `test` → `vitest run --coverage`).
- E2E (Cypress): start the backend with `./npmw run app:start`, then `./npmw run e2e` in a second terminal (`README.md`).

## Optional local services

```bash
docker compose -f src/main/docker/services.yml up -d
docker compose -f src/main/docker/mysql.yml up --wait
docker compose -f src/main/docker/sonar.yml up -d
docker compose -f src/main/docker/jhipster-control-center.yml up
```

(`README.md`, file names under `src/main/docker/`).

## Environment variables and configuration properties (names only — see rule on not copying values)

| Name | Read by |
|---|---|
| `NODE_ENV` | `vite.config.ts` |
| `APP_VERSION` | `vite.config.ts`; also set by the Maven `frontend-maven-plugin` executions in `pom.xml` (`prod` and `webapp` profiles) |
| `CYPRESS_E2E_USERNAME` | documented in `README.md` for Cypress runs |
| `CYPRESS_E2E_PASSWORD` | documented in `README.md` for Cypress runs |
| `spring.profiles.active` | Spring Boot profile activation; set via `@spring.profiles.active@` placeholder in `src/main/resources/config/application.yml`, filtered by Maven from the active profile in `pom.xml` |
| `jhipster.security.authentication.jwt.base64-secret` | `src/main/java/io/github/jhipster/sample/config/SecurityJwtConfiguration.java` |
| `application.liquibase.async-start` | `src/main/java/io/github/jhipster/sample/config/ApplicationProperties.java` |
| `spring.datasource.url` | `src/main/resources/config/application-dev.yml`, `application-prod.yml` |
| `jhipster.cache.ehcache.time-to-live-seconds`, `jhipster.cache.ehcache.max-entries` | `src/main/resources/config/application-dev.yml`, `application-prod.yml`, consumed by `CacheConfiguration.java` |
| `jhipster.mail.base-url`, `spring.mail.host`, `spring.mail.port` | `application-dev.yml`, `application-prod.yml` |
| `jhipster.logging.use-json-format`, `jhipster.logging.logstash.*` | `application-dev.yml`, `application-prod.yml` |

`JAVA_OPTS` is listed in `LEGACY_CONTEXT.md` (the assessment) as an environment variable read for JVM options; this stage did not independently locate the file that reads it in `/repo`, so it is carried here as reported by the assessment only.
