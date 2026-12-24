**Generated-at**: 2026-12-24T08:57:26Z
**Baseline-commit**: unknown
# Feature Specification: Visits for Spring PetClinic

**Feature Branch**: `003-visits-spring-petclinic`

**Status**: Draft

**Input**: User description: "Visits for spring-petclinic"

---

## Business Rules

### BR-VISITS-001 — Visit description must not be blank

**Rule**: A Visit record is rejected at validation time if its `description` field is blank or absent.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` annotation on the `description` field

**Status**: Verified
---

### BR-VISITS-002 — New visit defaults to tomorrow's date

**Rule**: When a new Visit is constructed, its `date` field is initialised to `LocalDate.now().plusDays(1)`. A visit cannot default to today or any past date.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `LocalDate.now().plusDays(1)` as the default value for `date`

**Status**: Verified
---

### BR-VISITS-003 — Submitted visit date must be strictly in the future

**Rule**: When the visit creation form is submitted, the controller rejects any date that is today or in the past, returning error code `typeMismatch.visitDate`.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `typeMismatch.visitDate` error code emitted when submitted date is not strictly after today

**Status**: Verified
---

### BR-VISITS-004 — Minimum selectable date exposed to the view is tomorrow

**Rule**: The controller exposes `LocalDate.now().plusDays(1)` as `minVisitDate` via `@ModelAttribute("minVisitDate")`, preventing the UI from offering today or any past date as a selectable option.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `@ModelAttribute("minVisitDate")` method returning `LocalDate.now().plusDays(1)`

**Status**: Verified
---

### BR-VISITS-005 — Visit must be linked to a valid Owner and Pet

**Rule**: Before a visit can be created, the controller resolves both the Owner (by `ownerId`) and the Pet (by `petId`) from the repository. If either cannot be found, an `IllegalArgumentException` is thrown and the visit is not persisted.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `owners.findById(ownerId)` / `owner.getPet(petId)` with `IllegalArgumentException` on failure

**Status**: Verified
---

### BR-VISITS-006 — Client-side manipulation of identifiers is blocked

**Rule**: The `id` field and any nested `*.id` field are disallowed from web data binding, preventing a form submission from overwriting Visit or Pet identifiers.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `id` and `*.id` listed in the `@InitBinder` disallowed fields

**Status**: Verified
---

### BR-VISITS-007 — Visit records are append-only; deletion is not permitted

**Rule**: The system provides no mechanism to delete a visit once it has been persisted. Visit history is strictly append-only.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java` — `Pet.visits` collection with `CascadeType.ALL` / `FetchType.EAGER`; no delete path exists in `VisitController`
- Quoted evidence: `CascadeType.ALL` on `@OneToMany` with no corresponding delete controller method

**Status**: Verified
---

### BR-VISITS-008 — Visit history is ordered ascending by date

**Rule**: The `visits` collection on `Pet` is ordered ascending by date, so the visit history is always presented in chronological order.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java`
- Quoted evidence: `@OneToMany` with `@JoinColumn(name = "pet_id")`, ordered `ASC` by date

**Status**: Verified
---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Schedule a New Visit for a Pet (Priority: P1)

A clinic receptionist or owner navigates to a specific pet's detail page and submits a new visit record by providing a future date and a description of the reason for the visit. The system validates the input and appends the visit to the pet's history.

**Why this priority**: Creating a visit is the core capability of this feature. Without it, no visit history can exist and no other story has data to work with.

**Independent Test**: Can be fully tested by navigating to `/owners/{ownerId}/pets/{petId}/visits/new`, submitting a valid form with a future date and non-blank description, and confirming the visit appears in the pet's visit list on the owner detail page.

**Acceptance Scenarios**:

1. **Given** a valid Owner and a valid Pet belonging to that Owner exist, **When** a receptionist submits the new-visit form with a date of tomorrow and a non-blank description, **Then** the visit is persisted and the user is redirected to the owner's detail page where the new visit appears in the pet's visit history.

2. **Given** a valid Owner and Pet exist, **When** the receptionist submits the form with a blank description, **Then** the form is re-displayed with a validation error indicating the description is required and no visit is persisted.

3. **Given** a valid Owner and Pet exist, **When** the receptionist submits the form with today's date or a past date, **Then** the form is re-displayed with a date validation error and no visit is persisted.

4. **Given** a valid Owner and Pet exist, **When** the new-visit form is first loaded, **Then** the date field is pre-populated with tomorrow's date and the minimum selectable date is tomorrow.

---

### User Story 2 — View Visit History for a Pet (Priority: P2)

A clinic receptionist or owner views the complete, chronologically ordered history of all visits recorded for a specific pet on the owner detail page.

**Why this priority**: Viewing visit history is the primary read path. It is the mechanism by which clinic staff confirm past encounters and plan future care. It depends on at least one visit existing (Story 1) but is independently testable once seed data is present.

**Independent Test**: Can be fully tested by loading the owner detail page for an owner whose pet has one or more persisted visits and confirming all visits are listed in ascending date order.

**Acceptance Scenarios**:

1. **Given** a Pet has two or more visits recorded on different dates, **When** the owner detail page is loaded, **Then** all visits for that pet are displayed in ascending date order (earliest first).

2. **Given** a Pet has no visits recorded, **When** the owner detail page is loaded, **Then** the visit history section for that pet is empty (no visits shown, no error).

3. **Given** an Owner has multiple pets each with visits, **When** the owner detail page is loaded, **Then** each pet's visit history is displayed separately and contains only that pet's visits.

---

### User Story 3 — Prevent Invalid Visit Submissions (Priority: P3)

The system enforces all validation rules at the point of form submission, ensuring that only well-formed, future-dated visits with non-blank descriptions are accepted, and that identifiers cannot be tampered with via the form.

**Why this priority**: Validation correctness is a quality gate rather than a new user-visible capability. The primary flows (Stories 1 and 2) already cover the happy path; this story captures the full boundary and error-handling surface.

**Independent Test**: Can be fully tested by submitting the new-visit form with each invalid input combination in isolation and asserting the correct error response in each case.

**Acceptance Scenarios**:

1. **Given** the new-visit form is submitted with an `id` field injected into the POST body, **Then** the injected `id` value is ignored and the system assigns its own identifier.

2. **Given** an `ownerId` or `petId` in the URL does not correspond to an existing record, **When** the new-visit form is submitted, **Then** the system raises an error and does not persist a visit.

3. **Given** the new-visit form is submitted with a date exactly equal to today, **Then** the form is re-displayed with a date validation error and no visit is persisted.

---

### Edge Cases

- What happens when the `ownerId` in the URL is valid but the `petId` does not belong to that owner? The controller calls `owner.getPet(petId)`, which returns `null`; an `IllegalArgumentException` is thrown.
- What happens when two visits are submitted for the same pet on the same future date? Both are accepted; the uniqueness constraint is on the combination of `pet_id` and the auto-generated `id`, not on date alone.
- What happens when the system clock advances past midnight between the time the form is loaded (date pre-populated as tomorrow) and the time it is submitted (that date is now today)? The submission is rejected with a date validation error because the submitted date is no longer strictly in the future.
- What happens when a pet has a very large number of visits? The `visits` collection is fetched `EAGER`; loading the owner detail page fetches all visits for all pets of that owner in a single load cycle.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST persist a new visit record associated with a specific pet, storing at minimum a future date and a non-blank description; the visit MUST be linked to a valid, existing Pet belonging to a valid, existing Owner.
- **FR-002**: System MUST reject a visit submission if the description is blank, re-displaying the form with a validation error.
- **FR-003**: System MUST reject a visit submission if the submitted date is today or in the past, re-displaying the form with a date validation error.
- **FR-004**: System MUST pre-populate the visit date field with tomorrow's date when the new-visit form is first rendered, and MUST communicate to the view that the minimum selectable date is tomorrow.
- **FR-005**: System MUST display the complete visit history for a given pet on the owner detail page, ordered chronologically ascending by visit date.
- **FR-006**: System MUST NOT provide any mechanism to delete or modify a visit record once it has been persisted; visit history is append-only.
- **FR-007**: System MUST discard any `id` or nested `*.id` value submitted via the visit creation form, preventing client-side identifier manipulation.
- **FR-008**: System MUST raise an error and abort visit creation if the Owner identified by `ownerId` or the Pet identified by `petId` cannot be resolved from persistent storage.
- **FR-009**: System MUST validate visit input using Jakarta Bean Validation annotations declared on the `Visit` domain class before attempting to persist the record.
- **FR-010**: System MUST save the visit by attaching it to the owning Pet and persisting the Owner aggregate, consistent with the `CascadeType.ALL` relationship from Pet to Visit.

### Key Entities

- **Visit**: A recorded veterinary appointment for a pet. Attributes: auto-generated identifier (inherited from `BaseEntity`), date (future-only, formatted `yyyy-MM-dd`), description (non-blank). Immutable once created.
- **Pet**: The animal receiving the visit. Owns the `visits` collection (`CascadeType.ALL`, `FetchType.EAGER`, ordered ascending by date). A Pet must belong to exactly one Owner.
- **Owner**: The registered guardian of the pet. The Owner aggregate is the persistence root through which visits are saved (`owners.save(owner)`).

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A receptionist can complete the new-visit form and have the visit appear in the pet's history in a single form submission, with no additional steps required.
- **SC-002**: Every invalid visit submission (blank description, past or same-day date) results in the form being re-displayed with a specific, human-readable error message identifying the offending field; no partial or silent failures occur.
- **SC-003**: The visit history for any pet is always displayed in ascending date order; no manual sorting or reloading is required to see the correct order.
- **SC-004**: One hundred percent of visit creation attempts that pass validation result in a persisted record; zero visits are silently dropped on valid submission.
- **SC-005**: No visit record created through the standard UI flow can be deleted or modified after creation; the append-only invariant holds across all supported database profiles (H2, MySQL, PostgreSQL).
- **SC-006**: The new-visit form never presents today's date or a past date as a selectable or default option; the earliest selectable date is always the next calendar day relative to the current server date.

---

## Assumptions

- The visit creation entry point is always reached via a URL that carries both `ownerId` and `petId` as path variables; there is no standalone visit creation flow independent of an owner and pet context.
- Visit records are not assigned to a specific veterinarian at creation time through this flow; the domain model relationship between Visit and Veterinarian noted in the constitution is not surfaced in the current controller or form.
- The owner detail page is the canonical location for displaying a pet's visit history; there is no dedicated visit history page separate from the owner view.
- All date handling uses the server's system clock; no timezone conversion or client-side clock is involved.
- The `FetchType.EAGER` loading of the visits collection is an accepted characteristic of the current implementation; performance optimisation of this fetch strategy is out of scope for this specification.
- Billing, invoicing, and payment processing associated with visits are explicitly out of scope per the project constitution (Principle VII).
- Multi-clinic or multi-location visit routing is out of scope per the project constitution (Principle VII).