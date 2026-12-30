# Modules

## Backend modules (Java)

| Module (package) | Purpose |
|---|---|
| `config/` | Spring configuration: security, JWT, database, cache, logging, async, web, static resources |
| `domain/` | JPA entities: `User`, `Authority`, `BankAccount`, `Operation`, `Label`, `AbstractAuditingEntity` |
| `repository/` | Spring Data JPA repositories for the entities above |
| `service/` + `service/mapper/` | Application services and MapStruct entity↔DTO mappers |
| `web/rest/` | REST controllers |
| `security/` | JWT/security utilities (`SecurityUtils`, `DomainUserDetailsService`, `AuthoritiesConstants`) |
| `management/` | `SecurityMetersService` (JWT-related Micrometer counters) |
| `aop/logging/` | `LoggingAspect`, an AOP aspect that logs method entry/exit |

## Frontend modules (React/TypeScript, under `src/main/webapp/app/`)

| Module | Purpose |
|---|---|
| `entities/bank-account/` | List, detail, create/update, delete views and Redux reducer for BankAccount |
| `entities/operation/` | List, detail, create/update, delete views and Redux reducer for Operation |
| `entities/label/` | List, detail, create/update, delete views and Redux reducer for Label |
| `modules/account/` | Register, activate, settings, password change/reset |
| `modules/administration/` | Health, metrics, logs, configuration, user management |
| `modules/login/`, `modules/home/` | Login modal/page, logout, home page |
| `shared/auth/` | `private-route.tsx` — route guard |
| `shared/reducers/` | `authentication.ts`, `application-profile.ts`, `locale.ts`, shared reducer utilities |
| `config/` | Redux store (`store.ts`), Axios interceptor, middlewares (loading bar, logger, notification, error) |

## API surface

Read directly from the `@RequestMapping`/`@GetMapping`/etc. annotations in `src/main/java/io/github/jhipster/sample/web/rest/`:

| Method | Endpoint | Controller | Auth |
|---|---|---|---|
| POST | `/api/authenticate` | `AuthenticateController` | public |
| GET | `/api/authenticate` | `AuthenticateController` | public |
| POST | `/api/register` | `AccountResource` | public |
| GET | `/api/activate` | `AccountResource` | public |
| GET | `/api/account` | `AccountResource` | authenticated |
| POST | `/api/account` | `AccountResource` | authenticated |
| POST | `/api/account/change-password` | `AccountResource` | authenticated |
| POST | `/api/account/reset-password/init` | `AccountResource` | public |
| POST | `/api/account/reset-password/finish` | `AccountResource` | public |
| GET | `/api/users` | `PublicUserResource` | authenticated |
| POST | `/api/admin/users` | `UserResource` | ADMIN |
| PUT | `/api/admin/users`, `/api/admin/users/{login}` | `UserResource` | ADMIN |
| GET | `/api/admin/users` | `UserResource` | ADMIN |
| GET | `/api/admin/users/{login}` | `UserResource` | ADMIN |
| DELETE | `/api/admin/users/{login}` | `UserResource` | ADMIN |
| POST | `/api/bank-accounts` | `BankAccountResource` | authenticated |
| PUT | `/api/bank-accounts/{id}` | `BankAccountResource` | authenticated |
| PATCH | `/api/bank-accounts/{id}` | `BankAccountResource` | authenticated |
| GET | `/api/bank-accounts` | `BankAccountResource` | authenticated |
| GET | `/api/bank-accounts/{id}` | `BankAccountResource` | authenticated |
| DELETE | `/api/bank-accounts/{id}` | `BankAccountResource` | authenticated |
| POST | `/api/operations` | `OperationResource` | authenticated |
| PUT | `/api/operations/{id}` | `OperationResource` | authenticated |
| PATCH | `/api/operations/{id}` | `OperationResource` | authenticated |
| GET | `/api/operations` | `OperationResource` | authenticated |
| GET | `/api/operations/{id}` | `OperationResource` | authenticated |
| DELETE | `/api/operations/{id}` | `OperationResource` | authenticated |
| POST | `/api/labels` | `LabelResource` | authenticated |
| PUT | `/api/labels/{id}` | `LabelResource` | authenticated |
| PATCH | `/api/labels/{id}` | `LabelResource` | authenticated |
| GET | `/api/labels` | `LabelResource` | authenticated |
| GET | `/api/labels/{id}` | `LabelResource` | authenticated |
| DELETE | `/api/labels/{id}` | `LabelResource` | authenticated |
| POST | `/api/authorities` | `AuthorityResource` | (not re-verified; file found by search only, see GAPS) |
| GET | `/api/authorities`, `/api/authorities/{id}` | `AuthorityResource` | (same) |
| DELETE | `/api/authorities/{id}` | `AuthorityResource` | (same) |
| GET | `/management/health`, `/management/prometheus`, `/management/info` | Spring Boot Actuator | public |
| GET | other `/management/**` | Spring Boot Actuator | ADMIN |

Authorization per endpoint above (`public`/`authenticated`/`ADMIN`) is as declared in `SecurityConfiguration.java`.

## Data model

Entities and relationships, read from `src/main/java/io/github/jhipster/sample/domain/*.java`:

- **User** (table `jhi_user`): `id`, `login`, `password` (column `password_hash`), `firstName`, `lastName`, `email`, `activated`, `langKey`, `imageUrl`, `activationKey`, `resetKey` (`varchar(20)`), `resetDate`; many-to-many with `Authority` via join table `jhi_user_authority`.
- **BankAccount** (table `bank_account`): `id`, `name`, `balance` (`BigDecimal`, precision 21/scale 2); many-to-one `User`; one-to-many `Operation` (mapped by `bankAccount`).
- **Operation** (table `operation`): `id`, `date` (`Instant`), `description`, `amount` (`BigDecimal`, precision 21/scale 2); many-to-one `BankAccount`; many-to-many `Label` via join table `rel_operation__label`.
- **Label** (table `label`): `id`, `label` (min size 3); many-to-many with `Operation` (inverse side, `mappedBy = "labels"`).
- **Authority**: referenced by `User`, file not opened in this stage (see GAPS).
