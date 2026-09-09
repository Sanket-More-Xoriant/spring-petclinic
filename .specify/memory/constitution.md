# Spring Petclinic Constitution

## Core Principles

### I. Layered Architecture Adherence
Every component MUST reside within its designated architectural layer (Controller, Repository, Domain/Model, Configuration, Test). No cross-layer dependencies are permitted except for those explicitly defined by the framework (e.g., Controller depending on Service, Service depending on Repository).

### II. Spring Boot Convention Over Configuration
Leverage Spring Boot's auto-configuration capabilities wherever possible. Custom configurations (e.g., `CacheConfiguration.java`, `WebConfiguration.java`) MUST be minimal and clearly justified, adhering to Spring's idiomatic patterns.

### III. Comprehensive Test Coverage (NON-NEGOTIABLE)
All new features and bug fixes MUST be accompanied by unit and/or integration tests. Existing tests MUST be maintained and updated. Integration tests (e.g., `MySqlIntegrationTests.java`, `PostgresIntegrationTests.java`) MUST verify inter-layer communication and external service interactions.

### IV. JPA Repository Pattern Enforcement
All data access MUST be performed through Spring Data JPA repositories. Custom repository implementations are discouraged unless absolutely necessary and must be clearly documented.

### V. Domain Model Integrity
Domain entities (e.g., `Owner.java`, `Pet.java`, `Vet.java`) MUST be POJOs with appropriate JPA annotations and validation constraints. They SHOULD NOT contain business logic that belongs in the service layer.

## Development Workflow

The development workflow for the Spring Petclinic project will follow these guidelines:

1.  **Feature Branching**: All new development MUST occur on feature branches, branched from the main development branch.
2.  **Code Reviews**: All pull requests MUST undergo at least one thorough code review by a team member familiar with the project. Reviews MUST verify adherence to this constitution.
3.  **Testing**: All code MUST pass all automated tests (unit, integration, and static analysis) before being merged.
4.  **Documentation**: All significant code changes MUST be accompanied by updated documentation, including Javadoc and any relevant README updates.
5.  **Deployment**: Deployment to production environments will be managed through automated CI/CD pipelines, triggered by merges to the main release branch.

## Governance

This constitution supersedes all other development practices for the Spring Petclinic repository. Amendments to this constitution require a formal proposal, review by at least two senior architects, and a documented migration plan for any affected code or processes. Compliance with this constitution is mandatory for all contributions.

**Version**: 1.0.0 | **Ratified**: 2026-09-09 | **Last Amended**: 2026-09-09