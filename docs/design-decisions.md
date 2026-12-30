# Design decisions

## Layered, DDD-inspired monolith

The backend follows a strict layer order — entity → repository → service → DTO mapper → REST controller — as confirmed by the package layout under `src/main/java/io/github/jhipster/sample/` (`domain/`, `repository/`, `service/`, `service/mapper/`, `web/rest/`) and reiterated in `COEXISTENCE_RULES.md` and `ARCHITECTURE.md`. Trade-off: strong consistency and low onboarding friction for a JHipster-generated project, at the cost of boilerplate (manual mappers, DTOs per entity) for simple CRUD.

## Stateless JWT authentication

Sessions are stateless (`SessionCreationPolicy.STATELESS` in `SecurityConfiguration.java`); JWTs are signed/verified with a symmetric key loaded from `jhipster.security.authentication.jwt.base64-secret` (`SecurityJwtConfiguration.java`), using Spring Security's OAuth2 Resource Server support. Trade-off: horizontal scalability without sticky sessions or shared session storage, at the cost of no server-side token revocation before expiry. `TECH_DEBT.md` (TD-06) flags that the related `reset_key` column (`User.java`, `varchar(20)`) is relatively short for a reset token, recommending verification of rate limiting and a longer, `SecureRandom`-backed token.

## Second-level cache with a single, uniform TTL

`CacheConfiguration.java` configures one EHCache TTL/size pair (`jhipster.cache.ehcache.*` properties) applied uniformly to all cached entities (`User`, `Authority`, `BankAccount`, `Label`, `Operation`, and their collection associations). Trade-off: simple to operate, but — per `TECH_DEBT.md` (TD-09) — it cannot give high-traffic entities a longer TTL or isolate low-value entries from eviction pressure.

## Relaxed TypeScript/ESLint strictness

`tsconfig.json` sets `noImplicitAny: false` and targets `es2024`; `eslint.config.ts` disables `exhaustive-deps`, `rules-of-hooks`, `set-state-in-effect` and `noArrayIndexKey`. This was a pragmatic choice to reduce friction on a sample/generated codebase, but `TECH_DEBT.md` (TD-01, TD-02, TD-03, TD-05, TD-07) treats each relaxed rule as technical debt: reduced type safety, risk of masked hook-dependency bugs, risk of list-rendering bugs from array-index keys, and an ES2024 target that may be ahead of what some transpilation/browser targets require.

## No `.env*` ignore patterns

`.gitignore` (read in full) has no `.env`, `.env.local` or similar patterns. `TECH_DEBT.md` (TD-04) treats this as a risk of accidentally committing local secrets, recommending explicit `.env*` patterns.

## No dedicated CI workflow files

No GitHub Actions/GitLab CI/Jenkins configuration was found in the top-level directory listing of `/repo`. `LEGACY_CONTEXT.md` reports the same observation ("No continuous integration workflow files detected"). The project instead relies on `npm run ci:*` scripts (`package.json`) intended to be wired into a CI system of the team's choosing, plus Checkstyle, Spotless, Modernizer, JaCoCo and SonarQube (`pom.xml`).

## Co-located frontend tests, centralized backend tests

Frontend `.spec.ts`/`.spec.tsx` files sit next to the component or reducer they test (e.g. `src/main/webapp/app/entities/bank-account/bank-account-reducer.spec.ts`), while backend tests live under `src/test/java`. `TECH_DEBT.md` (TD-08) flags the resulting asymmetry as a navigation cost for large codebases, while noting no code change is required if the pattern is documented.

## Logging: DEBUG by default in dev, no JSON format

`application-dev.yml` sets `ROOT`/`tech.jhipster`/`io.github.jhipster.sample` logging to `DEBUG`, and both `application-dev.yml` and `application-prod.yml` set `jhipster.logging.use-json-format: false`. `TECH_DEBT.md` (TD-10) notes this will complicate log aggregation if the application is run in a distributed/multi-instance setup, and recommends enabling JSON logging in production.
