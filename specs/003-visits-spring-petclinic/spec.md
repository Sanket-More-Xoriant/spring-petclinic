**Generated-at**: 2026-12-24T07:30:55Z
**Baseline-commit**: unknown
# Feature Specification: Visits for Spring PetClinic

**Feature Branch**: `003-visits-spring-petclinic`

**Status**: Draft

**Input**: User description: "Visits for spring-petclinic"

---

## Business Rules

### BR-VISITS-001 — Description must not be blank

**Rule**: A Visit's `description` field is annotated `@NotBlank`. Any attempt to submit a visit form with a blank description is rejected by Jakarta Bean Validation before the record is persisted.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on the `description` field

**Status**: Verified
---

### BR-VISITS-002 — New visit defaults to tomorrow's date

**Rule**: When a new `Visit` object is constructed, its `date` field is initialised to `LocalDate.now().plusDays(1)`. The default is never today and never a past date.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `LocalDate.now().plusDays(1)` as the field initialiser for `date`

**Status**: Verified
---

### BR-VISITS-003 — Submitted visit date must be strictly in the future

**Rule**: `VisitController.processNewVisitForm` rejects any submitted date that is today or in the past. The rejection uses error code `typeMismatch.visitDate`.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: date validation guard producing error code `typeMismatch.visitDate`

**Status**: Verified
---

### BR-VISITS-004 — Minimum selectable date exposed to the view is tomorrow

**Rule**: The controller adds a `minVisitDate` model attribute set to `LocalDate.now().plusDays(1)`, which the Thymeleaf template uses to constrain the date picker to future dates only.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `minVisitDate` model attribute set to `LocalDate.now().plusDays(1)`

**Status**: Verified
---

### BR-VISITS-005 — Visit must belong to a pet that exists under the specified owner

**Rule**: Before creating a visit, `VisitController` calls `owner.getPet(petId)`. If the pet is not found under that owner, an `IllegalArgumentException` is thrown and the visit is not created.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `owner.getPet(petId)` call inside `loadPetWithVisit`; `IllegalArgumentException` thrown on null result

**Status**: Verified
---

### BR-VISITS-006 — Visit must belong to an owner that exists

**Rule**: Before creating a visit, `VisitController` calls `owners.findById(ownerId)`. If no owner is found, an `IllegalArgumentException` is thrown and the visit is not created.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `owners.findById(ownerId)` call; `IllegalArgumentException` thrown on null result

**Status**: Verified
---

### BR-VISITS-007 — Client cannot supply or override visit or entity identifiers via the web form

**Rule**: The `id` field and any nested `*.id` fields are disallowed from web data binding in `VisitController`, preventing a client from injecting or overwriting identifiers for `Visit` or related entities.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `id` and `*.id` listed in the `@InitBinder` disallowed fields

**Status**: Verified
---

### BR-VISITS-008 — Visit records are append-only; deletion is not permitted

**Rule**: The domain model and controller expose no delete operation for visits. `Pet.visits` is a `@OneToMany(cascade = CascadeType.ALL)` collection that is only ever appended to via `Pet.addVisit(Visit)` and `Owner.addVisit(Integer petId, Visit visit)`.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java` — `Pet.visits` field and `addVisit` method
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java` — `Owner.addVisit` delegation

**Status**: Verified
---

### BR-VISITS-009 — Visit history is ordered ascending by date

**Rule**: The `Pet.visits` collection carries `@OrderBy("date ASC")`, so visit history is always returned in chronological order regardless of insertion order.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java`
- Quoted evidence: `@OrderBy("date ASC")` on the `visits` field

**Status**: Verified
---

### BR-VISITS-010 — Visit date is bound using the pattern `yyyy-MM-dd`

**Rule**: `Visit.date` is annotated `@DateTimeFormat(pattern = "yyyy-MM-dd")`. Form submissions using any other date format will fail MVC binding.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@DateTimeFormat(pattern = "yyyy-MM-dd")` on the `date` field

**Status**: Verified
---

## User Scenarios & Testing

### User Story 1 — Schedule a New Visit for a Pet (Priority: P1)

A clinic receptionist or owner navigates to a pet's detail page and books a future veterinary visit by supplying a date (tomorrow or later) and a description of the reason for the visit. On successful submission the visit appears in the pet's visit history.

**Why this priority**: This is the sole write path for the Visits feature. Without it no visit data can enter the system.

**Independent Test**: Navigate to the new-visit form for a known owner and pet, submit a valid future date and a non-blank description, then verify the visit appears in the pet's visit history list.

**Acceptance Scenarios**:

1. **Given** a valid owner and a pet registered under that owner, **When** the receptionist submits the new-visit form with a date of tomorrow and a non-blank description, **Then** the visit is saved and the pet's visit history shows the new entry ordered by date ascending.
2. **Given** the new-visit form is displayed, **When** the receptionist submits a date that is today or in the past, **Then** the form is rejected with a validation error and no visit is persisted.
3. **Given** the new-visit form is displayed, **When** the receptionist submits with a blank description, **Then** the form is rejected with a validation error and no visit is persisted.
4. **Given** the new-visit form is displayed, **When** the receptionist submits a date in a format other than `yyyy-MM-dd`, **Then** the form is rejected with a binding error and no visit is persisted.

---

### User Story 2 — View Visit History for a Pet (Priority: P2)

A clinic receptionist or owner views the complete, chronologically ordered history of all visits recorded for a specific pet.

**Why this priority**: Reading visit history is the primary consumer of persisted visit data and is required for clinical continuity. It depends on at least one visit existing (P1) but is independently testable with pre-seeded data.

**Independent Test**: With a pet that has pre-seeded visit records, navigate to the pet's detail page and verify all visits are displayed in ascending date order.

**Acceptance Scenarios**:

1. **Given** a pet with multiple visit records on different dates, **When** the pet's detail page is loaded, **Then** all visits are displayed ordered from earliest to latest date.
2. **Given** a pet with no visit records, **When** the pet's detail page is loaded, **Then** the visit history section is empty and no error is shown.

---

### User Story 3 — Prevent Visit Creation for Non-Existent Owner or Pet (Priority: P3)

The system rejects any attempt to create a visit when the owner ID or pet ID in the URL does not correspond to a real, related record, protecting data integrity.

**Why this priority**: This is a guard-rail behaviour rather than a primary user journey. It is independently testable by crafting requests with invalid IDs.

**Independent Test**: Submit a new-visit request with an owner ID that does not exist in the system and verify the system raises an error without persisting any visit.

**Acceptance Scenarios**:

1. **Given** an owner ID that does not exist, **When** a new-visit request is submitted for that owner, **Then** the system raises an `IllegalArgumentException` and no visit is created.
2. **Given** a valid owner but a pet ID that does not belong to that owner, **When** a new-visit request is submitted, **Then** the system raises an `IllegalArgumentException` and no visit is created.

---

### Edge Cases

- What happens when the submitted date is exactly today? → The form is rejected with error code `typeMismatch.visitDate` (BR-VISITS-003).
- What happens when the description contains only whitespace? → `@NotBlank` rejects it as blank (BR-VISITS-001).
- What happens when the date field is submitted in a format other than `yyyy-MM-dd`? → Spring MVC binding fails and the form is returned with a binding error (BR-VISITS-010).
- What happens when a client submits an `id` field in the form body? → The `@InitBinder` disallowed-fields rule silently drops it, preventing identifier injection (BR-VISITS-007).
- What happens when a pet has visits on the same date? → Both records are persisted; ordering by `date ASC` places them adjacently but their relative order within the same date is not specified by the current code.
- What happens when a previously created visit needs to be corrected or removed? → No edit or delete path exists; visit records are immutable once saved (BR-VISITS-008).

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST persist a new visit record associated with a specific pet, storing at minimum a future date (strictly after today) and a non-blank description.
- **FR-002**: System MUST reject a new-visit submission when the description is blank, returning the form with a validation error.
- **FR-003**: System MUST reject a new-visit submission when the submitted date is today or in the past, returning the form with a validation error using code `typeMismatch.visitDate`.
- **FR-004**: System MUST initialise the new-visit form with a default date of tomorrow and MUST expose a minimum selectable date of tomorrow to the view layer.
- **FR-005**: System MUST retrieve and display the complete visit history for a given pet, ordered by visit date ascending.
- **FR-006**: System MUST scope visit creation to a URL that identifies both the owning owner and the owning pet, and MUST reject the request if either the owner or the pet-under-owner cannot be found.
- **FR-007**: System MUST NOT permit deletion or modification of any visit record once it has been persisted.
- **FR-008**: System MUST disallow client-supplied identifier fields (`id`, `*.id`) from web data binding on the visit form.
- **FR-009**: System MUST accept visit dates only in the format `yyyy-MM-dd` and MUST reject submissions in any other format.

### Key Entities

- **Visit**: A single veterinary appointment record for a pet. Attributes: unique identifier (system-assigned), date (future-only, `yyyy-MM-dd`), description (non-blank). Belongs to exactly one Pet; immutable once created.
- **Pet**: The animal receiving the visit. Holds the ordered, append-only collection of all its Visit records. Belongs to exactly one Owner.
- **Owner**: The registered guardian of the Pet. Required to exist before a Visit can be created for any of their pets.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: A receptionist can complete the new-visit booking flow — from opening the form to receiving confirmation — without encountering an unhandled error.
- **SC-002**: All visits for a pet are displayed in chronological (date ascending) order on every retrieval, with no manual sorting required by the user.
- **SC-003**: Every invalid submission (blank description, past or today's date, wrong date format, unknown owner or pet) is caught before any data is written, and the user receives a specific, actionable error message.
- **SC-004**: No visit record created through the standard booking flow can be deleted or modified through any exposed interface.
- **SC-005**: The new-visit form always opens pre-populated with tomorrow's date, so a receptionist booking for the next available day requires zero date-field edits in the common case.

---

## Assumptions

- The application operates as a single-clinic, server-side-rendered modular monolith; no REST API or mobile client consumes visit data directly.
- Authentication and authorisation (restricting which staff members may book visits) are out of scope for this feature; access control is not enforced at the visit layer in the current codebase.
- Visit assignment to a specific veterinarian is not part of the current visit creation flow; the domain model does not enforce a mandatory vet assignment on a Visit.
- The H2 in-memory database is used for development and CI; MySQL and PostgreSQL profiles are used for integration testing via Testcontainers.
- All user-facing validation messages are externalised to `messages_*.properties` files and must be present in every supported language bundle before any UI change is merged.
- Performance targets (concurrent users, response times) are not specified by the existing codebase and are therefore not stated as success criteria here.
- Billing, invoicing, and insurance processing related to visits are explicitly out of scope per the project constitution.