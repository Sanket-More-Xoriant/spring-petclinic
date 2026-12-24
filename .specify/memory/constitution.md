**Generated-at**: 2026-12-24T07:37:11Z
**Baseline-commit**: unknown
# Spring PetClinic Constitution

## Core Principles

### I. Modular Monolith Architecture
The application MUST remain a modular monolith with server-side rendering via Thymeleaf. Controllers MUST return model attributes consumed directly by Thymeleaf templates; the application MUST NOT be refactored into a pure REST API without explicit ratification of this constitution. Package boundaries (`owner`, `vet`, `system`, `model`) MUST be respected — cross-package dependencies MUST flow only through well-defined interfaces or shared model base classes (`BaseEntity`, `NamedEntity`, `Person`). No new architectural layer (e.g., a dedicated service facade) MUST be introduced without a documented rationale and constitution amendment.

### II. Business-Rule Integrity (NON-NEGOTIABLE)
All domain business rules derived from the SME baseline MUST be enforced at all times:

- A Pet MUST always belong to exactly one Owner.
- A Visit MUST always be associated with exactly one Pet.
- A Pet MUST have a valid PetType at registration.
- An Owner MUST have a valid telephone number and address before registration is complete.
- Veterinarian specialty assignments are optional (zero or many per vet).
- Visit records MUST NOT be deleted once created; visit history MUST only be appended to.

Validation MUST be implemented via Jakarta Bean Validation annotations embedded directly in domain classes. Separate standalone validator classes MUST NOT replace this mechanism. The `PetValidator` Spring `Validator` implementation for Pet-specific rules MUST be retained alongside Bean Validation annotations.

### III. Sensitive Data Handling
Owner records — specifically the `name`, `address`, and `telephone number` fields — are designated sensitive zones. Any code, log statement, test fixture, or diagnostic output that reads, displays, or transmits Owner PII MUST handle those fields with care: they MUST NOT be written to application logs at INFO level or below, MUST NOT appear in unmasked form in error responses rendered to the browser, and MUST NOT be included in any externally exposed metrics or tracing spans. All changes touching Owner PII fields MUST receive explicit reviewer sign-off before merge.

### IV. Profile-Aware Persistence
The application MUST support three database profiles: H2 (default, in-memory), MySQL, and PostgreSQL. Database schema MUST be managed via Spring Data JPA/Hibernate DDL or versioned migration scripts appropriate to the active profile. The H2 in-memory profile MUST be treated as a development/test convenience only; it MUST NOT be used as evidence of production data volume or persistence behavior. Integration tests targeting MySQL MUST use `MySqlIntegrationTests` with Testcontainers; integration tests targeting PostgreSQL MUST use `PostgresIntegrationTests` with Testcontainers. Profile-specific behavior MUST be documented in configuration comments.

### V. Service-Layer Caching Contract
A caching layer MUST be applied at the repository/service layer for veterinarian lookups via `@Cacheable` on `VetRepository`. Cache configuration MUST be managed exclusively in `CacheConfiguration`. Any new cacheable operation MUST be declared in `CacheConfiguration` and MUST have a corresponding cache-eviction or cache-invalidation strategy documented. Controllers MUST NOT bypass the caching layer by calling repositories directly for vet data.

### VI. Scope Enforcement
The following capabilities are explicitly out of scope and MUST NOT be implemented in this repository:

- Billing or invoicing
- Payment processing
- Inventory or pharmacy management
- Insurance claims processing
- Multi-clinic or multi-location management

Any pull request introducing functionality in these areas MUST be rejected without further review.

### VII. Observability and Health
The application MUST expose health checks and metrics via Spring Boot Actuator and Micrometer. Actuator endpoints MUST remain enabled for operational monitoring. Any new significant operation (e.g., a new repository query or cache interaction) MUST be compatible with the existing Micrometer instrumentation. Structured diagnostic information MUST be available via Actuator without exposing Owner PII.

### VIII. Internationalisation Consistency
All user-facing strings rendered in Thymeleaf templates MUST be externalised into i18n message property files. Hard-coded display strings in HTML MUST NOT be introduced. The `I18nPropertiesSyncTest` MUST pass on every build, ensuring no untranslated keys exist across supported locales. Any new UI text MUST be added to all supported locale property files simultaneously.

---

## Domain Model

### Entities

| Entity | Aliases | Description |
|---|---|---|
| Owner | The pet's registered guardian; customer of the clinic | Holds name, address, and telephone number (sensitive fields). |
| Pet | — | Registered animal belonging to exactly one Owner; has a PetType. |
| Visit | A recorded veterinary appointment/encounter for a pet | Immutable once created; associated with exactly one Pet. |
| Veterinarian | Vet | Clinic staff member; may have zero or many Specialties. |
| PetType | Species/category classification of a pet (e.g., dog, cat, bird, hamster) | Reference data; required at Pet registration. |
| Specialty | A veterinarian's area of medical expertise (e.g., radiology, surgery, dentistry) | Optional; assigned to Veterinarians. |

### Relationships

- Owner **OWNS** Pet (one Owner to many Pets; a Pet MUST belong to exactly one Owner)
- Pet **HAS** Visit (one Pet to many Visits; a Visit MUST be associated with exactly one Pet)
- Visit **ASSIGNED\_TO** Veterinarian (optional assignment)
- Pet **HAS** PetType (mandatory; exactly one PetType per Pet)
- Veterinarian **HAS** Specialty (zero or many Specialties per Veterinarian)

### Processes

- **Owner Registration**: Capture and persist Owner with mandatory telephone number and address.
- **Pet Registration**: Associate a new Pet with an existing Owner; PetType MUST be selected from the reference list.
- **Veterinarian Directory Management**: Add, update, and list Veterinarians and their optional Specialties.
- **Visit Scheduling**: Create a new Visit record for a Pet; existing Visit records MUST NOT be deleted.
- **Visit History Tracking**: Display the chronological list of Visits for a given Pet.

### Vocabulary

- **Vet**: Abbreviation for Veterinarian; used interchangeably in code and UI.
- **Clinic**: The single veterinary practice location modelled by this application. Multi-location support is out of scope.

---

## Technology Stack and Dependency Constraints

- **Language / Runtime**: Java with Spring Boot; `@SpringBootApplication` entry point in `PetClinicApplication`.
- **Web Layer**: Spring MVC with Thymeleaf server-side rendering. REST endpoints are secondary (vet list JSON endpoint exists); the primary contract is HTML rendered from controller model attributes.
- **Persistence**: Spring Data JPA repository interfaces MUST be used; explicit repository implementation classes MUST NOT be written unless Spring Data cannot satisfy the requirement. Supported databases: H2 (default), MySQL, PostgreSQL (profile-activated).
- **Validation**: Jakarta Bean Validation annotations on domain classes MUST be the primary validation mechanism. `PetValidator` (Spring `Validator`) MUST be retained for Pet-specific cross-field rules.
- **Caching**: JCache (JSR-107) managed via `CacheConfiguration`; `@EnableCaching` MUST remain active.
- **Observability**: Spring Boot Actuator + Micrometer MUST remain on the classpath and enabled.
- **Build**: Maven (`pom.xml`) and Gradle (`build.gradle`) wrappers are both bundled. The CI pipeline MUST succeed on both build tools before a change is considered passing.
- **Containerisation**: `Dockerfile` and Docker Compose MUST remain functional for containerised runs. Kubernetes manifests in `k8s/` MUST be kept consistent with application configuration changes.
- **CI/CD**: GitHub Actions (`.github/` workflows) MUST be the authoritative automated build and test pipeline. All pipeline checks MUST pass before merge.
- **Native Image**: `PetClinicRuntimeHints` MUST be maintained to support GraalVM native image compilation; any new reflection-dependent class MUST register its hints there.

---

## Development Workflow and Quality Gates

### Testing Requirements

- Unit tests MUST exist for all controller classes using `@WebMvcTest` with MockMvc (e.g., `OwnerControllerTests`, `PetControllerTests`, `VisitControllerTests`, `VetControllerTests`).
- Domain validation MUST be covered by `ValidatorTests` and `PetValidatorTests`.
- Service-layer integration tests MUST be covered by `ClinicServiceTests` using the default H2 profile.
- Database-specific integration tests MUST use Testcontainers: `MySqlIntegrationTests` for MySQL, `PostgresIntegrationTests` for PostgreSQL.
- Concurrency correctness MUST be verified by `PetClinicConcurrencyTests` before any change to shared mutable state.
- The `I18nPropertiesSyncTest` MUST pass; no new hard-coded UI strings are permitted.
- All tests MUST pass on the CI pipeline before a pull request is eligible for merge.

### Code Review Requirements

- Every pull request MUST have at least one reviewer approval before merge.
- Reviewers MUST explicitly verify compliance with all Core Principles in this constitution.
- Any change touching Owner PII fields (`name`, `address`, `telephone`) MUST receive explicit sign-off confirming sensitive data handling rules are satisfied.
- Changes to `CacheConfiguration`, `VetRepository` caching annotations, or database schema MUST be reviewed by a maintainer familiar with the persistence and caching layers.

### Branching and CI

- The GitHub Actions CI pipeline MUST run the full test suite (unit, integration, i18n sync) on every pull request targeting the main branch.
- Merges to the main branch MUST only occur after all CI checks pass.
- Docker image builds MUST be validated as part of the CI pipeline.

### Deprecation and Data Quality

- The default H2 in-memory profile resets all data on restart and MUST NOT be used to draw conclusions about production data volume or persistence behaviour. This limitation MUST be documented in any runbook or onboarding guide.

---

## Governance

This constitution is the authoritative specification for the Spring PetClinic repository. It supersedes any conflicting informal conventions, README guidance, or ad-hoc decisions.

**Compliance**: All pull requests and code reviews MUST verify compliance with this constitution. Non-compliant changes MUST be rejected or remediated before merge. Complexity beyond what the Concept File scope requires MUST be explicitly justified in the pull request description.

**Amendments**: Any amendment to this constitution MUST include: (1) a written description of the change and its rationale, (2) identification of any Core Principle, Domain Model entry, or Governance rule being modified, (3) a migration plan if existing code must be updated to comply, and (4) approval from at least two maintainers. Amendments MUST be recorded with an updated version number and amendment date in the footer.

**Out-of-Scope Enforcement**: The out-of-scope clause in Principle VI is non-negotiable. Requests to implement billing, payment, inventory, insurance, or multi-location features MUST be redirected to a separate repository or rejected.

**Ratification**: This document is an unratified draft. It MUST be reviewed and ratified by the project maintainers before it is treated as non-negotiable. Until ratification, it serves as the working baseline for development decisions.

**Runtime Guidance**: For runtime development guidance, refer to the project's `CONTRIBUTING.md` (when present) and the GitHub Actions workflow definitions in `.github/`.

---

**Version**: 1.0.0 | **Status**: Unratified draft | **Generated**: 2026-12-24 | **Last Amended**: 2026-12-24

**Status**: Needs ratification in the baseline pull request review.
