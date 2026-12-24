**Generated-at**: 2026-12-24T07:52:09Z
**Baseline-commit**: unknown
# Feature Specification: Visits for Spring PetClinic

**Feature Branch**: `003-visits-spring-petclinic`

**Status**: Draft

**Input**: User description: "Visits for spring-petclinic"

---

## Business Rules

### BR-VISITS-001 — Description must not be blank

Rule:
A Visit's `description` field is annotated `@NotBlank`. Any form submission with a blank description is rejected by Jakarta Bean Validation before the record is persisted.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on the `description` field

Status: Verified
---

### BR-VISITS-002 — New visit defaults to tomorrow's date

Rule:
When a new Visit object is constructed, its `date` field is initialised to `LocalDate.now().plusDays(1)`. A visit cannot default to today or any past date.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `LocalDate.now().plusDays(1)`

Status: Verified
---

### BR-VISITS-003 — Submitted date must be strictly in the future

Rule:
`VisitController.processNewVisitForm` rejects any submitted date that is today or in the past. The rejection uses error code `typeMismatch.visitDate`.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: error code `typeMismatch.visitDate` applied when submitted date is not strictly after today

Status: Verified
---

### BR-VISITS-004 — Minimum selectable date exposed to the view is tomorrow

Rule:
`VisitController` exposes a `@ModelAttribute("minVisitDate")` set to `LocalDate.now().plusDays(1)`. The UI uses this value to prevent the user from selecting today or a past date in the date picker.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `@ModelAttribute("minVisitDate")` returning `LocalDate.now().plusDays(1)`

Status: Verified
---

### BR-VISITS-005 — Visit must be linked to a valid Owner and Pet

Rule:
`VisitController.loadPetWithVisit` calls `owners.findById(ownerId)` and `owner.getPet(petId)`. If either lookup returns no result, an `IllegalArgumentException` is thrown and the visit cannot be created.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `owners.findById(ownerId)` / `owner.getPet(petId)` with `IllegalArgumentException` on failure

Status: Verified
---

### BR-VISITS-006 — Client-side ID manipulation is blocked

Rule:
The `id` field and any nested `*.id` field are disallowed from web data binding in `VisitController`, preventing a form submission from overwriting Visit or Pet identifiers.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `id` and `*.id` disallowed from web data binding

Status: Verified
---

### BR-VISITS-007 — Visit history is append-only; deletion is not permitted

Rule:
The domain model and constitution both state that visit records must not be deleted once created. `Pet.visits` is a `@OneToMany(cascade = ALL, fetch = EAGER)` collection; no delete operation is exposed through the controller or repository layer.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java` — `@OneToMany(cascade = ALL, fetch = EAGER)` on `visits`
- Project Constitution, Principle II: "Visit records MUST NOT be deleted once created; visit history MUST be append-only."

Status: Verified
---

### BR-VISITS-008 — Visit history is ordered by date ascending

Rule:
The `Pet.visits` collection carries `@OrderBy("date ASC")`, so all visit history retrieval returns records in chronological order.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java`
- Quoted evidence: `@OrderBy("date ASC")` on the `visits` collection

Status: Verified
---

## User Scenarios & Testing

### User Story 1 — Schedule a New Visit for a Pet (Priority: P1)

A clinic receptionist or owner navigates to a specific pet's detail page and submits a new visit record by providing a future date and a description of the reason for the visit. The system validates the input and appends the visit to the pet's history.

**Why this priority**: Creating a visit is the core write operation of this feature. Without it, no visit history exists and no other story has data to work with.

**Independent Test**: Can be fully tested by navigating to `/owners/{ownerId}/pets/{petId}/visits/new`, submitting a valid future date and non-blank description, and confirming the visit appears in the pet's visit list on the owner detail page.

**Acceptance Scenarios**:

1. **Given** a valid Owner and Pet exist, **When** the receptionist submits the new-visit form with a date of tomorrow and a non-blank description, **Then** the visit is persisted and the pet's visit history shows the new entry ordered by date ascending.
2. **Given** the new-visit form is displayed, **When** the receptionist submits with a blank description, **Then** the form is re-displayed with a validation error and no visit is persisted.
3. **Given** the new-visit form is displayed, **When** the receptionist submits with today's date or a past date, **Then** the form is re-displayed with a date validation error and no visit is persisted.
4. **Given** the new-visit form is displayed, **When** the page loads, **Then** the date field is pre-populated with tomorrow's date and the date picker does not allow selection of today or any earlier date.

---

### User Story 2 — View Visit History for a Pet (Priority: P2)

A clinic receptionist or owner views the chronological list of all past and upcoming visits recorded for a specific pet, as part of the owner's detail page.

**Why this priority**: Viewing visit history is the primary read path. It delivers immediate value once at least one visit exists and is required for clinical continuity.

**Independent Test**: Can be fully tested by loading the owner detail page for an owner whose pet has existing visit records and confirming all visits appear in ascending date order.

**Acceptance Scenarios**:

1. **Given** a Pet has multiple visit records, **When** the owner detail page is loaded, **Then** all visits for that pet are displayed in ascending date order.
2. **Given** a Pet has no visit records, **When** the owner detail page is loaded, **Then** the visit history section for that pet is empty (no error is shown).
3. **Given** visit records exist, **When** the owner detail page is loaded, **Then** each visit entry shows at minimum the visit date and description.

---

### User Story 3 — Prevent Invalid Visit Creation via Direct URL Manipulation (Priority: P3)

The system rejects attempts to create a visit for a non-existent Owner or Pet, even if a user constructs a URL with arbitrary IDs.

**Why this priority**: This is a data-integrity guard rather than a primary user journey. It is independently testable and protects the append-only visit history from orphaned records.

**Independent Test**: Can be fully tested by issuing a POST to `/owners/99999/pets/99999/visits/new` with otherwise valid form data and confirming the system returns an error rather than persisting a visit.

**Acceptance Scenarios**:

1. **Given** an Owner ID that does not exist in the system, **When** a visit creation request is submitted for that Owner, **Then** the system raises an error and no visit record is created.
2. **Given** a valid Owner but a Pet ID that does not belong to that Owner, **When** a visit creation request is submitted, **Then** the system raises an error and no visit record is created.

---

### Edge Cases

- What happens when the visit form is submitted with a date exactly equal to today? → The form is rejected with error code `typeMismatch.visitDate`; the date must be strictly after today (BR-VISITS-003).
- What happens when the `id` field is injected into the form POST body? → The web data binding layer silently discards `id` and `*.id` fields, preventing identifier manipulation (BR-VISITS-006).
- What happens when a pet has a large number of visit records? → All visits are loaded eagerly (`FetchType.EAGER`) and displayed in ascending date order; no pagination is defined in the current codebase.
- What happens when a visit record is submitted and then the user attempts to delete it? → No delete endpoint exists; visit history is append-only and deletion is not permitted (BR-VISITS-007).
- What happens when two concurrent requests attempt to add a visit to the same pet simultaneously? → Both are processed independently through the Owner aggregate save path; the constitution requires concurrency correctness to be verified by `PetClinicConcurrencyTests` when concurrent write paths are modified.

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST persist new visit records associated with a specific Pet, storing at minimum a future visit date (formatted `yyyy-MM-dd`) and a non-blank description.
- **FR-002**: System MUST reject visit creation when the submitted date is today or in the past, re-displaying the form with a validation error.
- **FR-003**: System MUST reject visit creation when the submitted description is blank, re-displaying the form with a validation error.
- **FR-004**: System MUST pre-populate the visit date field with tomorrow's date when the new-visit form is first rendered.
- **FR-005**: System MUST expose the minimum selectable visit date (tomorrow) to the view layer so the date picker cannot offer today or past dates.
- **FR-006**: System MUST reject visit creation if the referenced Owner or Pet cannot be found by their respective IDs.
- **FR-007**: System MUST disallow client-supplied `id` or nested `*.id` values during visit form submission.
- **FR-008**: System MUST retrieve and display the complete visit history for a given Pet, ordered by visit date ascending.
- **FR-009**: System MUST NOT expose any endpoint or operation that deletes an existing visit record; visit history is append-only.
- **FR-010**: System MUST persist visits through the Owner aggregate: a new visit is attached to the Pet via `pet.addVisit(visit)` and the Owner is saved via `owners.save(owner)`.

### Key Entities

- **Visit**: A recorded veterinary appointment for a Pet. Key attributes: `id` (system-assigned, not client-settable), `date` (future date, `yyyy-MM-dd`), `description` (non-blank free text). Belongs to exactly one Pet.
- **Pet**: The animal receiving the visit. Holds the append-only ordered collection of Visit records. Belongs to exactly one Owner.
- **Owner**: The registered guardian of the Pet. Acts as the aggregate root through which visits are persisted.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: A receptionist can navigate to the new-visit form, enter a valid date and description, and see the visit appear in the pet's history — all within a single browser session without errors.
- **SC-002**: Every visit submitted with a blank description or a non-future date is rejected before persistence, and the form is re-displayed with a specific, actionable error message.
- **SC-003**: All visits for a pet are displayed in ascending date order on the owner detail page, with no visits missing from the history.
- **SC-004**: No visit record created through the system can be deleted through any exposed interface; the visit count for a pet is monotonically non-decreasing after creation.
- **SC-005**: Attempts to create visits for non-existent Owners or Pets result in an error response; zero orphaned visit records are created.

---

## Assumptions

- The visit creation form is accessed via the owner detail page; there is no standalone visit management screen separate from the Owner/Pet context.
- Pagination of visit history is out of scope; all visits for a pet are loaded and displayed in a single view, consistent with the current `FetchType.EAGER` collection strategy.
- No veterinarian assignment is captured at visit creation time in the current codebase; the `Visit` entity stores only date and description.
- The date picker behaviour (minimum selectable date) is enforced by the server-supplied `minVisitDate` model attribute consumed by the Thymeleaf template; client-side enforcement is a UI convenience only and server-side validation remains authoritative.
- Visit records are owned by the Pet aggregate and persisted via `CascadeType.ALL`; no separate visit repository save call is required.
- The feature operates within the single-clinic, modular-monolith architecture defined by the project constitution; multi-clinic or multi-location visit routing is explicitly out of scope.
- Owner PII (name, address, telephone) displayed on the owner detail page alongside visit history is subject to the sensitive data handling constraints in the project constitution (Principle V).