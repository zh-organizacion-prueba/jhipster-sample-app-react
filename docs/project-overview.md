# Project overview

**jhipster-sample-application-react** is a JHipster-generated, full-stack sample application for managing personal bank accounts: users own bank accounts, bank accounts contain operations (transactions), and operations can be tagged with labels. It was generated with JHipster 9.4.0 (`README.md`, `.yo-rc.json` present at the repo root) and combines:

- A Spring Boot 4.1.1 backend (Java 21) exposing a JWT-secured REST API (`pom.xml`).
- A React 19 + Redux Toolkit frontend built with Vite (`package.json`).
- MySQL in production and H2 in development, with Liquibase-managed schema migrations (`src/main/resources/config/liquibase/`).

## Main parts and how they relate

- **Domain**: `User`/`Authority` (identity and roles), `BankAccount` (owned by a `User`), `Operation` (belongs to a `BankAccount`), `Label` (many-to-many with `Operation`) — see `docs/modules.md` for the full data model.
- **API**: a REST surface under `/api/**` for authentication, account self-service, and CRUD on bank accounts, operations and labels, plus admin-only user management under `/api/admin/**` and Spring Boot Actuator endpoints under `/management/**` — see `docs/modules.md`.
- **Frontend**: a single-page React application that consumes the API through Axios-backed Redux thunks, with feature folders for entities (`entities/bank-account`, `entities/operation`, `entities/label`) and account/administration modules (`modules/account`, `modules/administration`).
- **Build/CI tooling**: Maven drives both the backend build and, through `frontend-maven-plugin`, the frontend build for production packaging; code-quality gates include Checkstyle, Spotless, Modernizer, JaCoCo and SonarQube (`pom.xml`); no CI workflow files were found in the repository (see `docs/design-decisions.md`).

As recorded in `COEXISTENCE_RULES.md` (the assessment), this is treated as a project that should keep following JHipster-generated conventions: new entity CRUD features should mirror the existing `BankAccount` pattern end to end (entity → repository → service → mapper → controller on the backend; Redux-driven list/detail/create/delete views on the frontend), and schema changes should be additive Liquibase changesets rather than edits to existing ones.

## Related repositories

None were provided in the inputs of this stage: the task input for this run did not include a `relatedRepositories` field, so no related repository can be named here.
