**Generated-at**: 2026-12-24T07:49:48Z
**Baseline-commit**: unknown
# Spring PetClinic Constitution

## Core Principles

### I. Modular Monolith Architecture
The application MUST remain a modular monolith with server-side rendering via Thymeleaf. Controllers MUST return model attributes consumed directly by Thymeleaf templates; the application MUST NOT be refactored into a pure REST API without explicit ratification of this constitution. Package boundaries (`owner`, `vet`, `system`, `model`) MUST be respected: cross-package dependencies MUST flow only through well-defined domain interfaces, never by reaching directly into another package's internal classes. The caching layer applied at the service layer for veterinarian lookups MUST remain at the service/repository boundary and MUST NOT be moved into controllers or views.

### II. Business-Rule Integrity (NON-NEGOTIABLE)
All domain operations MUST enforce the following rules verbatim as defined by the SME baseline:

- A Pet MUST always belong to exactly one Owner.
- A Visit MUST always be associated with exactly one Pet.
- A Pet MUST have a valid PetType at registration.
- An Owner MUST have a valid telephone number and address before registration is complete.
- Veterinarian specialty assignments are optional (zero or many per vet).
- Visit records MUST NOT be deleted once created; visit history MUST be append-only.

Any code path that would allow violation of these rules (e.g., orphaned pets, visits without pets, owners without telephone or address, deletion of visit records) MUST be rejected at review and MUST be covered by a failing test before the violation is introduced.

### III. Validation at the Domain Layer
Validation MUST be enforced via Jakarta Bean Validation annotations embedded directly in domain classes (`Owner`, `Pet`, `Visit`, `Vet`, `PetType`, `Specialty`). Separate standalone validator classes MUST NOT be introduced as a replacement for annotation-based validation on domain entities. The `PetValidator` Spring `Validator` implementation is the sole permitted exception for multi-field or cross-field pet validation logic that cannot be expressed with Bean Validation annotations alone. All validation constraints MUST be tested by unit tests in the `model` and `owner` test packages.

### IV. Profile-Based Database Strategy
The application MUST support three database profiles: H2 (default, in-memory, for development and CI), MySQL, and PostgreSQL. Database schema MUST be managed via Spring Data JPA/Hibernate DDL or versioned scripts appropriate to the active profile. The H2 in-memory profile MUST NOT be used as evidence of production data volume or persistence behavior; integration tests targeting MySQL and PostgreSQL MUST use Testcontainers (`MySqlIntegrationTests`, `PostgresIntegrationTests`) and MUST be executed in CI. No profile-specific code MUST be introduced into domain classes; profile differences MUST be confined to configuration and schema scripts.

### V. Sensitive Data Handling
Owner records — specifically the `name`, `address`, and `telephone number` fields — are designated sensitive zones. Any feature, log statement, error message, or diagnostic endpoint that exposes Owner PII MUST be reviewed for necessity and minimized. These fields MUST NOT appear in application logs, Actuator endpoints, or error pages. Access to Owner records MUST be scoped to the minimum required by the use case being implemented.

### VI. Observability and Health
The application MUST expose health checks and metrics via Spring Boot Actuator and Micrometer. Actuator endpoints MUST remain enabled for operational monitoring. Any new service-layer operation of significance (e.g., cache misses on vet lookups, visit creation failures) MUST be instrumentable via Micrometer without requiring architectural changes. Structured logging MUST be used for all error and warning conditions.

### VII. Explicit Scope Boundary
The following capabilities are explicitly out of scope and MUST NOT be implemented in this repository:

- Billing or invoicing
- Payment processing
- Inventory or pharmacy management
- Insurance claims processing
- Multi-clinic or multi-location management

Any pull request introducing functionality in these areas MUST be rejected regardless of implementation quality.

---

## Domain Model

### Entities

| Entity | Aliases / Notes |
|---|---|
| **Owner** | The pet's registered guardian; customer of the clinic. Sensitive fields: name, address, telephone number. |
| **Pet** | A pet registered under exactly one Owner. Must have a valid PetType at registration. |
| **Visit** | A recorded veterinary appointment or encounter for a Pet. Append-only; MUST NOT be deleted. |
| **Veterinarian** | A vet employed at the clinic. May have zero or many Specialties. |
| **PetType** | Species or category classification of a pet (e.g., dog, cat, bird, hamster). Required at Pet registration. |
| **Specialty** | A veterinarian's area of medical expertise (e.g., radiology, surgery, dentistry). Optional per vet. |

### Relationships

- Owner OWNS Pet (one-to-many; a Pet MUST belong to exactly one Owner)
- Pet HAS Visit (one-to-many; a Visit MUST be associated with exactly one Pet)
- Visit ASSIGNED_TO Veterinarian (many-to-one)
- Pet HAS PetType (many-to-one; required)
- Veterinarian HAS Specialty (many-to-many; zero or many per vet)

### Processes

- **Owner Registration**: Capture and persist Owner with mandatory telephone number and address.
- **Pet Registration**: Associate a new Pet with an existing Owner; PetType MUST be selected from the valid list.
- **Veterinarian Directory Management**: Add, update, and list Veterinarians and their optional Specialties.
- **Visit Scheduling**: Create a new Visit record for a Pet; records are append-only.
- **Visit History Tracking**: Retrieve and display the chronological visit history for a Pet.

### Vocabulary

| Term | Definition |
|---|---|
| Vet | Abbreviation for Veterinarian |
| Clinic | The single veterinary practice location modeled by this application |

---

## Technology Stack and Dependency Constraints

The following dependencies are approved and MUST be used for their designated purposes:

- **Spring Boot** (including Spring MVC, Spring Data JPA, Spring Boot Actuator): Core application framework.
- **Thymeleaf**: Server-side view rendering. MUST NOT be replaced with a JavaScript SPA framework without constitution amendment.
- **Jakarta Bean Validation**: Domain-level constraint enforcement.
- **H2 / MySQL / PostgreSQL**: Profile-based persistent storage. Selection MUST be controlled via Spring profiles only.
- **Micrometer**: Metrics instrumentation.
- **GitHub Actions CI**: Automated build and test pipeline. All pushes and pull requests MUST pass CI before merge.
- **Maven Wrapper / Gradle Wrapper**: Build tooling. MUST be used as bundled; external Maven/Gradle installations MUST NOT be required.
- **Docker Compose**: Containerized local runs with MySQL or PostgreSQL. MUST remain functional for developer onboarding.
- **Testcontainers**: Used in `MySqlIntegrationTests` and `PostgresIntegrationTests`. MUST be maintained for database-specific integration coverage.
- **Spring Data JPA**: Repository interfaces MUST use auto-generated implementations. Explicit repository implementation classes MUST NOT be introduced unless auto-generation is provably insufficient.

New runtime dependencies MUST be justified against an existing approved dependency before introduction. Dependency additions MUST be reviewed and approved via pull request.

---

## Development Workflow and Quality Gates

### Testing Requirements

- Unit tests MUST exist for all domain validation logic, controller request/response flows (using `MockMvc`), formatter logic (`PetTypeFormatter`), and validator logic (`PetValidator`).
- Integration tests MUST cover the full application context (`PetClinicIntegrationTests`), MySQL profile (`MySqlIntegrationTests`), and PostgreSQL profile (`PostgresIntegrationTests`).
- Concurrency correctness MUST be verified by `PetClinicConcurrencyTests` when concurrent write paths are modified.
- The i18n synchronization test (`I18nPropertiesSyncTest`) MUST pass; all user-facing strings in HTML templates MUST be externalized to message properties files and translated in every supported language.
- Tests MUST be written before or alongside implementation code; no feature MUST be merged without corresponding test coverage.

### Code Review Requirements

- Every pull request MUST be reviewed by at least one other contributor before merge.
- Reviewers MUST verify compliance with all Core Principles in this constitution, particularly business-rule integrity (Principle II) and sensitive data handling (Principle V).
- Pull requests that introduce out-of-scope functionality (Principle VII) MUST be rejected.
- Pull requests that remove or weaken domain validation MUST be rejected.

### CI/CD Pipeline

- GitHub Actions CI MUST run on every push and pull request.
- The CI pipeline MUST execute: compilation, unit tests, integration tests (H2 profile minimum), and the i18n sync test.
- MySQL and PostgreSQL Testcontainer integration tests MUST be executed in CI; failures MUST block merge.
- The Dockerfile and Docker Compose configuration MUST remain buildable and MUST be validated in CI when modified.

### Kubernetes and Container Artifacts

- Kubernetes manifests in `k8s/` MUST be kept consistent with the application's Actuator health endpoint paths and exposed ports.
- Container image builds MUST use the repository `Dockerfile` as the single source of truth.

---

## Governance

This constitution is the authoritative specification for the Spring PetClinic repository. All pull requests and code reviews MUST verify compliance with the principles and constraints stated herein.

**Amendment Process**: Amendments MUST be proposed as pull requests modifying this constitution document. Each amendment MUST include: (a) a description of the change and its rationale, (b) identification of any principles being superseded or relaxed, (c) a migration plan for existing code affected by the change, and (d) approval from at least two contributors with commit rights to the repository. Amendments MUST increment the version number following MAJOR.MINOR.PATCH semantics.

**Human Ratification Requirement**: This constitution is an unratified draft. It MUST NOT be treated as non-negotiable until formally ratified by the project maintainers. Until ratification, principles serve as strong guidance and MUST be followed unless a maintainer explicitly documents an exception.

**Conflict Resolution**: In any conflict between this constitution and other project documentation, this constitution MUST take precedence after ratification. Prior to ratification, conflicts MUST be escalated to maintainers for resolution.

**Complexity Justification**: Any deviation from the modular monolith architecture, the approved technology stack, or the domain model relationships MUST be justified in writing within the pull request description and MUST reference the specific principle being amended.

**Version**: 1.0.0 | **Status**: Unratified draft | **Generated**: 2026-12-24 | **Last Amended**: 2026-12-24

**Status**: Needs ratification in the baseline pull request review.
