# Architecture

## System overview

A full-stack monolithic application (JHipster-generated) that manages bank accounts, operations and labels for authenticated users. The backend is a Spring Boot application exposing a REST API; the frontend is a React single-page application. The system is stateless (JWT-based authentication) and is built and packaged as a single JAR (or WAR), confirmed by `pom.xml` (packaging `jar`, `war` profile) and `src/main/java/io/github/jhipster/sample/JhipsterSampleApplicationReactApp.java`.

This reflects what `ARCHITECTURE.md` (assessment) describes and what the `pom.xml`/`package.json` build files confirm.

## Layers

```
React Frontend (Vite, Redux Toolkit, TSX)        src/main/webapp/app/
        | HTTP / JSON (REST API)
Spring Security (JWT Bearer)                     src/main/java/.../config/SecurityConfiguration.java
        |
REST Controllers (presentation)                  src/main/java/.../web/rest/
        |
Services + DTO Mappers (application)              src/main/java/.../service/, .../service/mapper/
        |
Repositories (Spring Data JPA, infrastructure)    src/main/java/.../repository/
        |
JPA Entities (domain)                             src/main/java/.../domain/
        |
Hibernate ORM / Liquibase migrations              src/main/resources/config/liquibase/
        |
MySQL (prod) / H2 (dev)
```

- **Presentation layer** — `src/main/java/io/github/jhipster/sample/web/rest/*.java`. Controllers such as `BankAccountResource`, `OperationResource`, `LabelResource`, `UserResource`, `AccountResource`, `AuthenticateController`, `AuthorityResource`, `PublicUserResource`.
- **Application layer** — `src/main/java/io/github/jhipster/sample/service/*.java` and `.../service/mapper/*.java` (MapStruct mappers: `BankAccountMapper`, `OperationMapper`, `LabelMapper`, `UserMapper`).
- **Infrastructure layer** — `src/main/java/io/github/jhipster/sample/repository/*.java` (Spring Data JPA repositories) and `src/main/resources/config/liquibase/` (schema migrations).
- **Domain layer** — `src/main/java/io/github/jhipster/sample/domain/*.java` (`BankAccount`, `Operation`, `Label`, `User`, `Authority`).

## Request flow (read), as described by the assessment and consistent with the controllers read in `/repo`

1. The React component dispatches a Redux action (e.g. `getEntities`).
2. The Redux async thunk issues an Axios GET request to the corresponding `/api/...` endpoint.
3. Spring Security validates the JWT bearer token (`SecurityConfiguration.java`, `SecurityJwtConfiguration.java`).
4. The matching REST controller method in `web/rest/` receives the request.
5. The repository queries the database through Hibernate.
6. Entities are converted to DTOs by the corresponding MapStruct mapper.
7. The JSON response is returned; the Redux thunk dispatches the fulfilled action and the reducer updates the store; the component re-renders.

## Request flow (write)

Analogous, but the controller receives a DTO in the request body, the mapper converts it to an entity, and `Repository.save()` persists it (see `BankAccountResource.java`, `OperationResource.java`, `LabelResource.java` for the create/update/patch/delete endpoints).

## Error handling

Error handling in the backend goes through Spring's exception-translation mechanism; `src/main/java/io/github/jhipster/sample/web/rest` contains the controllers but the exception-translation class itself was not opened in full in this stage, so its exact behavior is only stated here as described in `ARCHITECTURE.md` (RFC7807 Problem Details via `@ControllerAdvice`), not independently re-verified line by line.

## Security

- JWT bearer authentication, stateless session (`SessionCreationPolicy.STATELESS`), configured in `src/main/java/io/github/jhipster/sample/config/SecurityConfiguration.java`.
- Public endpoints: `/api/authenticate` (POST/GET), `/api/register`, `/api/activate`, `/api/account/reset-password/init`, `/api/account/reset-password/finish`, static assets, `/swagger-ui/**`, `/management/health`, `/management/health/**`, `/management/info`, `/management/prometheus`, and (dev profile only) `/h2-console/**` — all read from `SecurityConfiguration.java`.
- `/api/admin/**` requires the `ADMIN` authority; any other `/api/**` path requires authentication; `/v3/api-docs/**` and other `/management/**` paths require `ADMIN` — read from the same file.
- JWT signing/verification uses a secret key read from the `jhipster.security.authentication.jwt.base64-secret` property, in `src/main/java/io/github/jhipster/sample/config/SecurityJwtConfiguration.java`. The value itself is not reproduced here (see rule on environment variables in `docs/getting-started.md`).
- Password hashing uses `BCryptPasswordEncoder`, configured in `SecurityConfiguration.java`.

## Caching

Second-level Hibernate cache via EHCache, configured in `src/main/java/io/github/jhipster/sample/config/CacheConfiguration.java`. TTL and max-entries are read from the `jhipster.cache.ehcache.time-to-live-seconds` / `jhipster.cache.ehcache.max-entries` properties, set in `src/main/resources/config/application-dev.yml` (3600 seconds, 100 entries) and `application-prod.yml` (3600 seconds, 1000 entries). Caches are created per-entity for `User`, `Authority`, `BankAccount`, `Label`, `Operation` and their collection associations (see `CacheConfiguration.java`). `TECH_DEBT.md` (TD-09) notes this TTL is uniform across entities with no differentiated strategy.

## Deployment model

- Single JAR: `./mvnw clean package -Pprod` then `java -jar target/*.jar`, as described in `README.md` and in the `prod` profile of `pom.xml`.
- Docker image build via the `jib-maven-plugin` (`pom.xml`), base image `eclipse-temurin:25-jre-noble`.
- Stateless design: no sticky sessions required (JWT, `SessionCreationPolicy.STATELESS`).
