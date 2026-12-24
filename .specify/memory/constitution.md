**Generated-at**: 2026-12-24T08:55:08Z
**Baseline-commit**: unknown
# Spring PetClinic Constitution

## Core Principles

### I. Modular Monolith Architecture
The application MUST remain a modular monolith with server-side rendering via Thymeleaf. Controllers MUST return model attributes consumed directly by Thymeleaf templates; the application MUST NOT be refactored into a pure REST API without explicit ratification of this constitution. Package boundaries (`owner`, `vet`, `system`, `model`) MUST be respected — cross-package dependencies MUST flow only through well-defined interfaces or shared model base classes (`BaseEntity`, `NamedEntity`, `Person`). No new architectural layer (e.g., a dedicated service facade) MUST be introduced without a documented rationale and constitution amendment.

### II. Business-Rule Integrity (NON-NEGOTIABLE)
All domain operations MUST enforce the following rules verbatim as defined by the SME baseline:

- A Pet MUST always belong to exactly one Owner.
- A Visit MUST always be associated with exactly one Pet.
- A Pet MUST have a valid PetType at registration.
- An Owner MUST have a valid telephone number and address before registration is complete.
- Veterinarian specialty assignments are optional (zero or many per vet).
- Visit records MUST NOT be deleted once created; visit history MUST only be appended to.

Validation MUST be enforced via Jakarta Bean Validation annotations embedded directly in domain classes. `PetValidator` MUST remain the authoritative validator for Pet creation and update flows. No controller or service MUST bypass these constraints.

### III. Sensitive Data Handling
Owner records — specifically the `name`, `address`, and `telephone number` fields — are designated sensitive zones. Any code path that reads, displays, logs, or transmits Owner PII MUST treat these fields with care: they MUST NOT be written to application logs at DEBUG level or above, MUST NOT be exposed in error responses or stack traces rendered to the browser, and MUST NOT be included in any externally accessible endpoint response beyond what is required for clinic operations. Changes to Owner entity field visibility or serialization MUST be reviewed explicitly against this rule.

### IV. Profile-Aware Persistence
The application MUST support three database profiles: H2 (default, in-memory), MySQL, and PostgreSQL. Schema management MUST be handled via Spring Data JPA/Hibernate DDL or versioned scripts appropriate to the active profile. The H2 in-memory profile MUST be treated as a development/test convenience only — it resets all data on restart and MUST NOT be used as a reference for production data volume or persistence behavior. Integration tests targeting MySQL MUST use `MySqlIntegrationTests` with Testcontainers; integration tests targeting PostgreSQL MUST use `PostgresIntegrationTests` with Testcontainers.

### V. Service-Layer Caching Contract
Veterinarian lookups MUST be served through the caching layer configured in `CacheConfiguration`. The `@Cacheable` annotation on `VetRepository` MUST NOT be removed without a documented performance impact assessment. Any new read-heavy, low-mutation lookup (e.g., PetType lists) introduced at the repository layer MUST be evaluated for caching eligibility before merging. Cache invalidation behavior MUST be explicitly tested when vet data is mutated.

### VI. Internationalisation (i18n) Completeness
All user-facing strings rendered in Thymeleaf templates MUST be externalised into message property files. Hard-coded display strings in HTML MUST NOT be introduced. Every new message key added to the base message bundle MUST be translated in all supported language bundles before the change is merged. The `I18nPropertiesSyncTest` MUST pass on every build; failures MUST block merge.

### VII. Scope Boundary Enforcement
The following capabilities are explicitly out of scope and MUST NOT be implemented in this repository:

- Billing or invoicing
- Payment processing
- Inventory or pharmacy management
- Insurance claims processing
- Multi-clinic or multi-location management

Any pull request introducing functionality in these areas MUST be rejected without exception until this constitution is amended to include them in scope.

---

## Domain Model

### Entities

| Entity | Aliases / Notes |
|---|---|
| **Owner** | The pet's registered guardian; customer of the clinic. Sensitive fields: name, address, telephone number. |
| **Pet** | A pet registered under exactly one Owner. Must have a valid PetType at registration. |
| **Visit** | A recorded veterinary appointment/encounter for a pet. Immutable once created; append-only. |
| **Veterinarian** | A vet employed at the clinic. May have zero or many Specialties. |
| **PetType** | Species/category classification of a pet (e.g., dog, cat, bird, hamster). |
| **Specialty** | A veterinarian's area of medical expertise (e.g., radiology, surgery, dentistry). |

### Relationships

- Owner **OWNS** Pet (one-to-many; a Pet MUST belong to exactly one Owner)
- Pet **HAS** Visit (one-to-many; a Visit MUST be associated with exactly one Pet)
- Visit **ASSIGNED\_TO** Veterinarian (many-to-one)
- Pet **HAS** PetType (many-to-one; required at registration)
- Veterinarian **HAS** Specialty (many-to-many; zero or many per vet)

### Processes

1. **Owner Registration** — Captures owner name, address, and telephone number. Registration MUST NOT complete without a valid telephone number and address.
2. **Pet Registration** — Associates a new Pet with an existing Owner. A valid PetType MUST be selected.
3. **Veterinarian Directory Management** — Maintains the list of vets and their optional specialties.
4. **Visit Scheduling** — Creates a new Visit record for a Pet. Visit records MUST NOT be deleted.
5. **Visit History Tracking** — Displays the append-only history of visits for a given Pet.

### Vocabulary

| Term | Definition |
|---|---|
| **Vet** | Abbreviation for Veterinarian. |
| **Clinic** | The single veterinary practice location modelled by this application. |

---

## Technology Stack & Constraints

- **Language / Runtime**: Java (Jakarta EE annotations); Spring Boot application entry point is `PetClinicApplication`.
- **Web Layer**: Spring MVC with Thymeleaf server-side rendering. `WebConfiguration` MUST remain the single point of i18n/locale configuration.
- **Persistence**: Spring Data JPA repository interfaces MUST be used; explicit repository implementation classes MUST NOT be introduced unless Spring Data cannot satisfy the query requirement.
- **Validation**: Jakarta Bean Validation annotations on domain classes are authoritative. `PetValidator` (Spring `Validator`) MUST be used for Pet-specific cross-field validation that Bean Validation cannot express.
- **Caching**: JCache (JSR-107) managed via `CacheConfiguration` and `@EnableCaching`. MUST NOT be replaced with an alternative caching provider without a constitution amendment.
- **Observability**: Spring Boot Actuator and Micrometer MUST remain on the classpath. Health and metrics endpoints MUST not be disabled in any deployment profile.
- **Build**: Both Maven (`pom.xml`) and Gradle (`build.gradle`) build descriptors are present. The Maven wrapper (`mvnw`) and Gradle wrapper (`gradlew`) MUST be kept in sync. CI MUST use the wrapper scripts, not a globally installed build tool.
- **Containerisation**: A `Dockerfile` and Docker Compose configuration MUST be maintained for containerised runs. Kubernetes manifests under `k8s/` MUST be kept consistent with the Dockerfile.
- **Native Image**: `PetClinicRuntimeHints` MUST be updated whenever new reflection or resource access is introduced that is required for GraalVM native image compilation.

---

## Development Workflow & Quality Gates

### Branching and Pull Requests
All changes MUST be delivered via pull requests targeting the main branch. Direct commits to the main branch MUST NOT be permitted. Every pull request MUST reference the business rule or architectural principle it affects.

### Test Requirements
- Unit tests MUST cover all controller request mappings using `@WebMvcTest` with MockMvc.
- Domain validation rules MUST be covered by `ValidatorTests` or equivalent unit tests.
- Service-layer and repository integration MUST be covered by `ClinicServiceTests` using the H2 profile.
- MySQL-specific behaviour MUST be covered by `MySqlIntegrationTests`; PostgreSQL-specific behaviour MUST be covered by `PostgresIntegrationTests`. Both MUST use Testcontainers and MUST be executed in CI.
- Concurrency safety MUST be validated by `PetClinicConcurrencyTests` on every build.
- `I18nPropertiesSyncTest` MUST pass; any untranslated key or hard-coded HTML string MUST block merge.
- Test coverage MUST not regress; a pull request that removes tests without replacing them MUST be rejected.

### CI/CD (GitHub Actions)
The GitHub Actions pipeline defined under `.github/` MUST execute on every pull request and MUST include: compilation, unit tests, H2 integration tests, MySQL Testcontainers tests, PostgreSQL Testcontainers tests, and i18n sync validation. A failing pipeline MUST block merge.

### Code Review
Every pull request MUST receive at least one approving review from a maintainer before merge. The reviewer MUST explicitly verify compliance with the business rules in Principle II and the sensitive data rules in Principle III.

### Dependency Management
New runtime dependencies MUST be justified against the existing stack. Dependencies that duplicate functionality already provided by Spring Boot's managed BOM MUST NOT be introduced. Any dependency that processes or stores Owner PII MUST be reviewed against Principle III before introduction.

---

## Governance

This constitution supersedes all informal conventions, README guidance, and prior verbal agreements for the **Sanket-More-Xoriant/spring-petclinic** repository.

**Amendment process**: Any amendment MUST be proposed as a pull request modifying this document. The proposal MUST include: (a) the principle or section being changed, (b) the rationale, (c) a migration plan for any existing code that would be non-compliant under the amendment, and (d) approval from at least one maintainer. Amendments MUST increment the version number following MAJOR.MINOR.PATCH semantics.

**Compliance**: All pull request reviewers MUST verify that the change complies with the Core Principles, Domain Model constraints, and Quality Gates defined herein. Non-compliant changes MUST be rejected or deferred until a ratified amendment permits them.

**Out-of-scope enforcement**: Any contribution that implements billing, payment processing, inventory/pharmacy management, insurance claims, or multi-clinic/multi-location management MUST be rejected per Principle VII without requiring further justification.

**Ratification**: This document is an unratified draft. It MUST be reviewed and ratified by the project maintainers before it is treated as non-negotiable. Until ratified, it serves as the authoritative working baseline but may be overridden by explicit maintainer decision recorded in the pull request.

**Concept File authority**: The Concept File (SME baseline, workspace proj-5377d7) is the authoritative source for domain rules, entity definitions, and scope boundaries. In any conflict between source code conventions and the Concept File, the Concept File MUST prevail until a ratified amendment resolves the discrepancy.

---

**Version**: 1.0.0 | **Status**: Unratified draft | **Generated**: 2026-12-24 | **Last Amended**: 2026-12-24

**Status**: Needs ratification in the baseline pull request review.
