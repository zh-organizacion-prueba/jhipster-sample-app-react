# Dependencies

Versions below are stated only where read directly in `pom.xml` or `package.json`. Where a dependency's version is resolved by a BOM/parent (Spring Boot starter parent, `spring-cloud-dependencies`) and not pinned in `pom.xml` itself, it is marked "gestionada por el BOM, sin verificar".

## Backend (`pom.xml`)

| Dependency | Version | Source |
|---|---|---|
| Spring Boot (parent) | 4.1.1 | `pom.xml` (`<parent>`) |
| Java | 21 | `pom.xml` (`java.version` property, enforced range `[21,22),[25,26)`) |
| spring-cloud-dependencies (BOM) | 2025.1.3 | `pom.xml` |
| tech.jhipster:jhipster-framework | 9.4.0 | `pom.xml` (`jhipster-framework.version`) |
| org.mapstruct:mapstruct / mapstruct-processor | 1.6.3 | `pom.xml` (`mapstruct.version`) |
| org.springdoc:springdoc-openapi-starter-webmvc-api | 3.1.1 | `pom.xml` (`springdoc-openapi-starter-webmvc-api.version`) |
| com.tngtech.archunit:archunit-junit5-* | 1.5.0 | `pom.xml` (`archunit-junit5.version`) |
| io.gatling:gatling-charts-highcharts | 3.15.1 | `pom.xml` (`gatling.version`) |
| org.springframework.boot:spring-boot-starter-data-jpa, -security, -oauth2-resource-server, -cache, -actuator, -validation, -web, -tomcat, -aspectj, -liquibase, -mail, -thymeleaf, -h2console, -test, -security-test, -jackson, -jackson-test, -webmvc-test, spring-boot-test, spring-boot-devtools, spring-boot-docker-compose | gestionada por el BOM, sin verificar | `pom.xml` (no explicit `<version>`; managed by `spring-boot-starter-parent`) |
| org.hibernate.orm:hibernate-core, hibernate-jcache, hibernate-processor; org.hibernate.validator:hibernate-validator | gestionada por el BOM, sin verificar | `pom.xml` |
| org.liquibase:liquibase-core | gestionada por el BOM, sin verificar (version via `${liquibase.version}` property, not defined in the read portion of `pom.xml`) | `pom.xml` |
| com.zaxxer:HikariCP | gestionada por el BOM, sin verificar | `pom.xml` |
| org.ehcache:ehcache | gestionada por el BOM, sin verificar | `pom.xml` |
| org.testcontainers:testcontainers, testcontainers-jdbc, testcontainers-junit-jupiter, testcontainers-mysql | gestionada por el BOM, sin verificar | `pom.xml` |
| com.mysql:mysql-connector-j | gestionada por el BOM, sin verificar | `pom.xml` (`prod` profile) |
| org.apache.commons:commons-lang3 | gestionada por el BOM, sin verificar | `pom.xml` |
| io.micrometer:micrometer-registry-prometheus | gestionada por el BOM, sin verificar | `pom.xml` |

Build plugins with pinned versions (`pom.xml`, `pluginManagement`): `maven-checkstyle-plugin` 3.6.0 (using `checkstyle` 14.1.0), `spotless-maven-plugin` 3.10.2, `jib-maven-plugin` 3.5.2, `gatling-maven-plugin` 4.21.12, `jacoco-maven-plugin` 0.8.15, `sonar-maven-plugin` 5.8.0.7211, `frontend-maven-plugin` 2.0.2, `modernizer-maven-plugin` 3.5.0, `checksum-maven-plugin` 1.11, `properties-maven-plugin` 1.3.1.

## Frontend (`package.json`)

| Dependency | Version | Source |
|---|---|---|
| react, react-dom | 19.3.0 | `package.json` |
| react-router | 8.3.1 | `package.json` |
| @reduxjs/toolkit | 2.12.0 | `package.json` |
| react-redux | 9.3.0 | `package.json` |
| redux | 5.0.1 | `package.json` |
| axios | 1.20.0 | `package.json` |
| bootstrap | 5.3.8 | `package.json` |
| react-bootstrap | 2.10.10 | `package.json` |
| dayjs | 1.11.23 | `package.json` |
| react-hook-form | 7.88.0 | `package.json` |
| react-jhipster | 1.1.0 | `package.json` |
| react-toastify | 11.1.0 | `package.json` |
| @fortawesome/fontawesome-svg-core, free-solid-svg-icons | 7.3.1 | `package.json` |
| @fortawesome/react-fontawesome | 3.5.0 | `package.json` |
| typescript | 6.0.3 | `package.json` (devDependencies) |
| vite | 8.3.0 | `package.json` (devDependencies) |
| vitest | 5.0.0 | `package.json` (devDependencies) |
| @vitest/coverage-v8 | 5.0.0 | `package.json` (devDependencies) |
| cypress | 16.0.0 | `package.json` (devDependencies) |
| cypress-audit | 1.1.0 | `package.json` (devDependencies) |
| eslint | 10.10.0 | `package.json` (devDependencies) |
| typescript-eslint | 8.70.0 | `package.json` (devDependencies) |
| @eslint-react/eslint-plugin | 5.19.1 | `package.json` (devDependencies) |
| prettier | 3.9.6 | `package.json` (devDependencies) |
| sass | 1.77.6 | `package.json` (devDependencies) |
| husky | 9.1.7 | `package.json` (devDependencies) |
| lint-staged | 17.5.1 | `package.json` (devDependencies) |
| generator-jhipster | 9.4.0 | `package.json` (devDependencies) |
| lighthouse | 13.4.1 | `package.json` (devDependencies) |
| @testing-library/react | 16.3.3 | `package.json` (devDependencies) |
| happy-dom | 20.14.5 | `package.json` (devDependencies) |
| swagger-ui-dist | 5.32.15 | `package.json` (devDependencies) |

Node/npm toolchain: Node `>=24.21.0` (`package.json` → `engines`); `pom.xml` additionally pins `node.version` `v24.21.0` and `npm.version` `12.0.2` for the Maven frontend plugin.

## External services

- MySQL 8.0+ (production datastore) — connection URL read from `spring.datasource.url` in `src/main/resources/config/application-prod.yml`.
- H2 (in-memory, development datastore) — `spring.datasource.url` in `src/main/resources/config/application-dev.yml`.
- SMTP mail server — `spring.mail.host` / `spring.mail.port` in `application-dev.yml` and `application-prod.yml`.
- Optional: Logstash (log forwarding), Prometheus (metrics scrape target), SonarQube (code quality, via `docker compose -f src/main/docker/sonar.yml`), JHipster Control Center (`docker compose -f src/main/docker/jhipster-control-center.yml`) — all read from `src/main/docker/*.yml` and `README.md`.
