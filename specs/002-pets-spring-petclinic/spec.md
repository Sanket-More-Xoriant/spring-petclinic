**Generated-at**: 2026-12-24T07:51:45Z
**Baseline-commit**: unknown
# Feature Specification: Pets Management

**Feature Branch**: `002-pets-spring-petclinic`

**Status**: Draft

**Input**: User description: "Pets for spring-petclinic"

---

## Business Rules

### BR-PETS-001 — Pet name must not be blank

Rule:
When a pet form is submitted, the system rejects any submission where the pet name field is empty or contains only whitespace.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `@NotBlank` on `NamedEntity.name`; `PetValidator` enforces this at form-binding time.

Status: Verified
---

### BR-PETS-002 — Pet type is required on creation

Rule:
When creating a new pet, the system rejects the submission if no PetType is selected. This check applies only to new pets (not updates).

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: BR-002 — "Pet type is required when creating a new pet."

Status: Verified
---

### BR-PETS-003 — Pet birth date must not be null

Rule:
The system rejects a pet form submission when the birth date field is absent.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: BR-003 — "Pet birth date must not be null."

Status: Verified
---

### BR-PETS-004 — Pet birth date must not be in the future

Rule:
The system rejects a pet birth date that is later than the current date.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: BR-004 — "Pet birth date must not be in the future."

Status: Verified
---

### BR-PETS-005 — Pet name must be unique within the same owner on creation

Rule:
When creating a new pet, the system rejects the submission if the owner already has a pet with the same name. Duplicate names are only blocked at creation, not at update.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: BR-005 — "A new pet's name must be unique within the same owner — duplicate pet names are rejected on creation."

Status: Verified
---

### BR-PETS-006 — Visit description must not be blank

Rule:
When scheduling a visit, the system rejects the submission if the description field is empty or whitespace.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on `Visit.description`; BR-006 — "Visit description must not be blank."

Status: Verified
---

### BR-PETS-007 — Visit date defaults to tomorrow on creation

Rule:
When the visit form is first presented to the user, the date field is pre-populated with the next calendar day. The stored value is a calendar date (no time component).

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: BR-007 — "Visit date defaults to tomorrow on creation; the `date` field is stored as `LocalDate`."

Status: Verified
---

### BR-PETS-008 — ID fields are excluded from form binding

Rule:
The system disallows client-supplied values for `id` and any nested `*.id` fields on both Owner and Pet forms, preventing client-side ID tampering.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: BR-008 — "The `id` field and any nested `*.id` fields are disallowed from binding on both `Owner` and `Pet` forms."

Status: Verified
---

### BR-PETS-009 — A pet must belong to a valid, existing owner

Rule:
The system throws an `IllegalArgumentException` if the owner ID in the URL path cannot be resolved to an existing owner record. No pet operation proceeds without a valid owner.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: BR-009 — "The controller throws `IllegalArgumentException` if the owner ID cannot be resolved."

Status: Verified
---

### BR-PETS-010 — Visit records are append-only

Rule:
Once a visit record is created it must not be deleted. Visit history is strictly append-only.

Source:
- `.specify/memory/constitution.md` — "Visit records MUST NOT be deleted once created; visit history MUST be append-only."
Status: Inferred

_Note: demoted from Verified — cited source was not quoted from the read context._
---

### BR-PETS-011 — A pet must have a valid PetType at registration

Rule:
PetType is a required attribute at the point of pet registration. The system must not persist a pet without a resolved PetType.

Source:
- `.specify/memory/constitution.md` — "A Pet MUST have a valid PetType at registration."
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java` — BR-002 corroborates.
Status: Inferred

_Note: demoted from Verified — cited source was not quoted from the read context._
---

## User Scenarios & Testing

### User Story 1 — Register a New Pet for an Owner (Priority: P1)

A clinic receptionist navigates to an existing owner's profile and adds a new pet by providing the pet's name, birth date, and species type. On successful submission the pet appears in the owner's pet list.

**Why this priority**: Pet registration is the foundational operation. All visit scheduling depends on a pet existing under an owner. Without this story no other pet-related workflow is possible.

**Independent Test**: Navigate to an existing owner, submit the new-pet form with a valid name, a past birth date, and a selected type. Verify the pet appears on the owner detail page.

**Acceptance Scenarios**:

1. **Given** an existing owner with no pets, **When** the receptionist submits the new-pet form with a non-blank name, a past birth date, and a selected PetType, **Then** the pet is saved and displayed on the owner's profile page.
2. **Given** an existing owner, **When** the receptionist submits a new-pet form with a name identical to an existing pet of that owner, **Then** the form is re-displayed with a validation error and no duplicate pet is created.
3. **Given** an existing owner, **When** the receptionist submits the new-pet form with a blank name, **Then** the form is re-displayed with a "name required" validation error.
4. **Given** an existing owner, **When** the receptionist submits the new-pet form with no PetType selected, **Then** the form is re-displayed with a "type required" validation error.
5. **Given** an existing owner, **When** the receptionist submits the new-pet form with a birth date set to tomorrow or any future date, **Then** the form is re-displayed with a "birth date must not be in the future" validation error.
6. **Given** an existing owner, **When** the receptionist submits the new-pet form with no birth date, **Then** the form is re-displayed with a "birth date required" validation error.

---

### User Story 2 — Edit an Existing Pet's Details (Priority: P2)

A clinic receptionist opens an existing pet's edit form and updates the pet's name, birth date, or type. On successful submission the updated details are reflected on the owner's profile.

**Why this priority**: Pet records need to be correctable after initial entry (e.g., a misspelled name or wrong birth date). This story is secondary to creation but necessary for data accuracy.

**Independent Test**: Navigate to an existing pet's edit form, change the name to a new unique value, submit, and verify the updated name appears on the owner detail page.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** the receptionist updates the name to a non-blank value not already used by another pet of the same owner and submits, **Then** the pet record reflects the new name.
2. **Given** an existing pet, **When** the receptionist clears the name field and submits, **Then** the form is re-displayed with a "name required" validation error and the original name is preserved.
3. **Given** an existing pet, **When** the receptionist sets the birth date to a future date and submits, **Then** the form is re-displayed with a validation error and the original birth date is preserved.
4. **Given** an existing pet, **When** the receptionist changes the PetType and submits, **Then** the pet record reflects the new type.

---

### User Story 3 — Schedule a Visit for a Pet (Priority: P3)

A clinic receptionist opens a pet's visit scheduling form and records a new veterinary visit by providing a description and optionally adjusting the pre-filled date. On successful submission the visit appears in the pet's visit history.

**Why this priority**: Visit scheduling is the primary clinical workflow, but it depends on pets already existing. It is independently testable once at least one pet exists.

**Independent Test**: Navigate to an existing pet's "Add Visit" form, confirm the date is pre-filled to tomorrow, enter a non-blank description, submit, and verify the visit appears in the pet's visit history in chronological order.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** the receptionist opens the visit form, **Then** the date field is pre-populated with tomorrow's date.
2. **Given** an existing pet, **When** the receptionist submits the visit form with a non-blank description and a valid date, **Then** the visit is saved and appears in the pet's visit history.
3. **Given** an existing pet, **When** the receptionist submits the visit form with a blank description, **Then** the form is re-displayed with a "description required" validation error and no visit is created.
4. **Given** a pet with multiple visits, **When** the visit history is displayed, **Then** visits are shown in ascending date order.
5. **Given** an existing visit, **When** any user attempts to delete it, **Then** the system does not provide a delete action and the visit record remains intact.

---

### User Story 4 — View a Pet's Visit History (Priority: P4)

A clinic receptionist or veterinarian views the chronological list of all past and upcoming visits recorded for a specific pet directly from the owner's profile page.

**Why this priority**: Read-only history display is lower priority than the write operations but is essential for clinical continuity.

**Independent Test**: Navigate to an owner's profile page for an owner whose pet has at least two visits recorded on different dates. Verify visits are listed in ascending date order.

**Acceptance Scenarios**:

1. **Given** a pet with two or more visits on different dates, **When** the owner profile page is displayed, **Then** the visits are listed in ascending date order under the pet's entry.
2. **Given** a pet with no visits, **When** the owner profile page is displayed, **Then** the visit history section for that pet is empty (no error is shown).

---

### Edge Cases

- What happens when a URL references an owner ID that does not exist? The system throws an `IllegalArgumentException` and the request does not proceed to any pet operation (BR-PETS-009).
- What happens when a client submits a form with a manually crafted `id` field in the POST body? The system ignores the submitted `id` value due to binding exclusion (BR-PETS-008).
- What happens when two concurrent requests attempt to create pets with the same name under the same owner? The system handles `DataIntegrityViolationException` from the data store; at most one creation succeeds.
- What happens when the PetType list is empty at the time of pet creation? The form renders with no selectable types; submission without a type is rejected by validation (BR-PETS-002, BR-PETS-011).
- What happens when a birth date is submitted in a format other than `yyyy-MM-dd`? The date binding fails and the form is re-displayed with a format error.
- What happens when a visit is created for a pet that has been transferred to a different owner? The visit is still associated with the pet; the pet's owner association is the authoritative link.

---

## Requirements

### Functional Requirements

- **FR-001**: The system MUST allow an authenticated receptionist to create a new pet record under an existing owner by providing a non-blank name, a non-future birth date, and a valid PetType selected from the available list.
- **FR-002**: The system MUST reject new pet creation when the submitting owner already has a pet with the same name, re-displaying the form with a descriptive validation error.
- **FR-003**: The system MUST reject new pet creation when the name is blank, the birth date is absent or in the future, or no PetType is selected, re-displaying the form with field-level validation errors.
- **FR-004**: The system MUST allow an authenticated receptionist to edit an existing pet's name, birth date, and type, subject to the same validation rules as creation (excluding the duplicate-name check, which applies only to new pets).
- **FR-005**: The system MUST populate the pet creation and edit forms with the full list of available PetTypes retrieved from the data store.
- **FR-006**: The system MUST allow an authenticated receptionist to schedule a new visit for an existing pet by providing a non-blank description and a visit date, with the date pre-filled to the next calendar day.
- **FR-007**: The system MUST reject visit creation when the description is blank, re-displaying the visit form with a validation error.
- **FR-008**: The system MUST display a pet's visit history in ascending date order on the owner's profile page.
- **FR-009**: The system MUST NOT provide any mechanism to delete a visit record once it has been created; visit history is append-only.
- **FR-010**: The system MUST reject any pet or visit operation that references a non-existent owner ID, returning an error response without partially persisting data.
- **FR-011**: The system MUST discard any client-supplied `id` or nested `*.id` values submitted via pet or owner forms, using only server-assigned identifiers.
- **FR-012**: The system MUST associate every pet with exactly one owner; a pet record without a resolved owner MUST NOT be persisted.
- **FR-013**: The system MUST load a pet's visit collection eagerly and order visits by date ascending when displaying the owner profile.

### Key Entities

- **Pet**: A named animal registered under exactly one Owner. Key attributes: name (non-blank), birth date (non-null, non-future), PetType (required at creation). Owns an ordered, append-only collection of Visits.
- **PetType**: A classification category for a pet (e.g., cat, dog, bird). Selected from a fixed list maintained in the data store. Required at pet registration.
- **Visit**: A veterinary appointment or encounter record associated with exactly one Pet. Key attributes: description (non-blank), date (defaults to tomorrow). Append-only; never deleted.
- **Owner**: The registered guardian of one or more pets. Pets are accessed and managed through the owner context. Sensitive fields (name, address, telephone) are not exposed in logs or error messages.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: A receptionist can complete the full new-pet registration flow — from opening the owner profile to seeing the new pet listed — without encountering an unhandled error.
- **SC-002**: All six validation rules (blank name, missing type on creation, null birth date, future birth date, duplicate name on creation, blank visit description) produce a visible, field-level error message on the form without losing previously entered data.
- **SC-003**: A pet's complete visit history is displayed in ascending date order on every owner profile page load, with no visits omitted.
- **SC-004**: No visit record created through the scheduling form can be removed by any user action available in the application.
- **SC-005**: The new-visit form consistently pre-fills the date field with the next calendar day on every fresh form load.
- **SC-006**: Submitting a pet or visit form with a manually injected `id` field does not alter any existing record's identifier.

---

## Assumptions

- The list of available PetTypes is managed separately (outside this feature's scope) and is assumed to be non-empty in normal operation; the feature does not include PetType administration.
- Only clinic receptionists interact with pet and visit management forms; no self-service owner portal is in scope.
- The duplicate-name uniqueness check for pets applies only at creation time, not at update time, consistent with the observed controller behaviour.
- Visit records are associated with pets via the pet's eagerly loaded `visits` collection; no separate visit search or filtering interface is in scope.
- Mobile browser support follows the same server-rendered Thymeleaf approach as the rest of the application; no dedicated mobile interface is in scope.
- Owner PII (name, address, telephone) is not surfaced in validation error messages or application logs, consistent with the constitution's sensitive data handling principle.
- The application runs as a single-clinic, single-location system; multi-clinic scenarios are explicitly out of scope per the project constitution.
- Concurrent duplicate-name submissions are handled at the data store level via `DataIntegrityViolationException`; no optimistic-locking UI flow is required beyond what the controller already handles.