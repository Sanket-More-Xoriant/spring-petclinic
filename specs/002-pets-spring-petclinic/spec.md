**Generated-at**: 2026-12-24T08:57:02Z
**Baseline-commit**: unknown
# Feature Specification: Pets Management

**Feature Branch**: `002-pets-spring-petclinic`

**Status**: Draft

**Input**: User description: "Pets for spring-petclinic"

---

## Business Rules

### BR-PETS-001 — Pet name must not be blank

Rule:
When creating or updating a pet, the system rejects any submission where the pet name field is empty or contains only whitespace.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `@NotBlank` on `NamedEntity.name`; `PetValidator` enforces this at form-binding time.

Status: Verified
---

### BR-PETS-002 — Pet type is required on creation

Rule:
When registering a new pet, the system rejects the submission if no PetType has been selected. This check applies only to new pets (no existing ID), not to updates.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `PetValidator` checks `pet.getType() == null` and adds a field error on `"type"` for new pets.

Status: Verified
---

### BR-PETS-003 — Pet birth date must not be null

Rule:
The pet registration form requires a birth date value; a null birth date causes a validation error.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `PetValidator` checks `pet.getBirthDate() == null` and adds a field error on `"birthDate"`.

Status: Verified
---

### BR-PETS-004 — Pet birth date must not be in the future

Rule:
The system rejects a pet birth date that is later than the current date.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: Controller checks `pet.getBirthDate().isAfter(LocalDate.now())` and adds a field error on `"birthDate"`.

Status: Verified
---

### BR-PETS-005 — Pet name must be unique within the same owner on creation

Rule:
When adding a new pet to an owner, the system rejects the submission if the owner already has a pet with the same name. This uniqueness check applies only to new pets.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: Controller checks for a duplicate name within the owner's existing pet collection before saving a new pet.

Status: Verified
---

### BR-PETS-006 — Visit description must not be blank

Rule:
When scheduling a visit for a pet, the description field is mandatory and must not be blank.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on `Visit.description`.

Status: Verified
---

### BR-PETS-007 — Visit date defaults to tomorrow on creation

Rule:
When the visit creation form is first displayed, the visit date is pre-populated with the day after the current date. The date is stored as a `LocalDate`.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: Default constructor sets `this.date = LocalDate.now().plusDays(1)`.

Status: Verified
---

### BR-PETS-008 — ID fields are disallowed from form binding

Rule:
The `id` field and any nested `*.id` fields are excluded from data binding on both Owner and Pet forms, preventing a client from supplying or overwriting database identifiers via form submission.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: `@InitBinder` disallows `"id"` and `"*.id"` fields on the `WebDataBinder`.

Status: Verified
---

### BR-PETS-009 — Owner must exist before a pet can be retrieved or created

Rule:
Any attempt to access a pet under an owner that does not exist causes the system to throw an `IllegalArgumentException`. The owner is resolved by the `ownerId` path variable.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: Controller calls `ownerRepository.findById(ownerId).orElseThrow(IllegalArgumentException::new)`.

Status: Verified
---

### BR-PETS-010 — A pet is added to an owner's collection only if it is new

Rule:
The owner's `addPet` method silently skips adding a pet that already carries a database ID, ensuring that existing pets are not duplicated in the owner's collection during an update flow.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `Owner.addPet(Pet pet)` checks `pet.isNew()` before adding to the internal pets collection.

Status: Verified
---

## User Scenarios & Testing

### User Story 1 — Register a New Pet for an Owner (Priority: P1)

A clinic receptionist opens an existing owner's profile and adds a new pet by providing the pet's name, birth date, and species type. On successful submission the pet appears in the owner's pet list.

**Why this priority**: This is the foundational write operation for the Pets feature. Without it no pet record exists and no visit can be scheduled.

**Independent Test**: Navigate to an existing owner's detail page, click "Add New Pet", fill in name, birth date, and type, submit — the owner's page reloads showing the new pet in the list.

**Acceptance Scenarios**:

1. **Given** an existing owner with no pets, **When** the receptionist submits a valid name, a past birth date, and a selected type, **Then** the pet is saved and displayed under the owner's profile.
2. **Given** an existing owner who already has a pet named "Buddy", **When** the receptionist attempts to add a second pet also named "Buddy", **Then** the form is redisplayed with an error stating the name is already in use for this owner.
3. **Given** the new-pet form is open, **When** the receptionist submits with the name field blank, **Then** the form is redisplayed with a validation error on the name field.
4. **Given** the new-pet form is open, **When** the receptionist submits without selecting a type, **Then** the form is redisplayed with a validation error on the type field.
5. **Given** the new-pet form is open, **When** the receptionist submits with a birth date set to tomorrow's date, **Then** the form is redisplayed with a validation error stating the birth date cannot be in the future.
6. **Given** the new-pet form is open, **When** the receptionist submits without entering a birth date, **Then** the form is redisplayed with a validation error on the birth date field.

---

### User Story 2 — Edit an Existing Pet's Details (Priority: P2)

A clinic receptionist opens an existing pet's edit form to correct the pet's name, birth date, or type, then saves the changes.

**Why this priority**: Corrections to pet records are a routine clinic operation. The edit flow reuses the same validation rules as creation (except the duplicate-name and type-required checks do not apply to existing pets in the same way).

**Independent Test**: Navigate to an existing pet's edit page, change the pet's name to a new unique value, submit — the owner's detail page reloads showing the updated name.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** the receptionist changes the name to a non-blank value and submits, **Then** the updated name is persisted and shown on the owner's profile.
2. **Given** the pet edit form is open, **When** the receptionist clears the name field and submits, **Then** the form is redisplayed with a validation error on the name field.
3. **Given** the pet edit form is open, **When** the receptionist sets the birth date to a future date and submits, **Then** the form is redisplayed with a validation error on the birth date field.

---

### User Story 3 — Schedule a Visit for a Pet (Priority: P2)

A clinic receptionist opens a pet's visit-scheduling form, optionally adjusts the pre-filled date (defaulted to tomorrow), enters a description of the reason for the visit, and saves the record.

**Why this priority**: Visit scheduling is the primary transactional outcome of the Pets feature; it records clinical activity against a pet.

**Independent Test**: Navigate to a pet's "Add Visit" page, confirm the date field is pre-filled with tomorrow's date, enter a description, submit — the visit appears in the pet's visit history.

**Acceptance Scenarios**:

1. **Given** a pet's visit form is opened, **When** the form first loads, **Then** the date field is pre-populated with the day after today's date.
2. **Given** a pet's visit form with a valid date pre-filled, **When** the receptionist enters a non-blank description and submits, **Then** the visit is saved and appears in the pet's visit history ordered by date ascending.
3. **Given** a pet's visit form, **When** the receptionist clears the description field and submits, **Then** the form is redisplayed with a validation error on the description field.
4. **Given** a pet with existing visits, **When** a new visit is added, **Then** the new visit appears in the history alongside prior visits; no existing visit record is removed.

---

### User Story 4 — View a Pet's Visit History (Priority: P3)

A clinic receptionist or vet views the chronological list of all past and upcoming visits recorded for a specific pet.

**Why this priority**: Read-only history display is lower risk than write operations but is required for clinical continuity.

**Independent Test**: Navigate to an owner's detail page — the pet's visit history is visible inline, ordered by visit date ascending.

**Acceptance Scenarios**:

1. **Given** a pet with multiple visits recorded on different dates, **When** the owner's detail page is loaded, **Then** the visits are displayed in ascending date order.
2. **Given** a pet with no visits, **When** the owner's detail page is loaded, **Then** the visit history section is empty (no error is shown).

---

### Edge Cases

- What happens when an `ownerId` path variable references an owner that does not exist? The system throws `IllegalArgumentException` (BR-PETS-009); the error propagates to the standard Spring MVC error page.
- What happens when a client attempts to submit an `id` field value in the pet form? The `@InitBinder` disallows binding of `id` and `*.id`, so the submitted value is silently ignored (BR-PETS-008).
- What happens when a pet's name duplicates an existing pet name for the same owner on creation? The form is redisplayed with a field error; the pet is not persisted (BR-PETS-005).
- What happens when a visit is saved — can it later be deleted? Visit records are append-only; the system provides no delete operation for visits (Constitution Principle II).
- What happens when the available PetType list is empty? The type drop-down renders with no options; submission without a type selection triggers the type-required validation error (BR-PETS-002).
- What happens when two concurrent requests attempt to add a pet with the same name to the same owner? A `DataIntegrityViolationException` may be raised at the persistence layer; `PetController` imports this exception class for handling.

---

## Requirements

### Functional Requirements

- **FR-001**: The system MUST allow a receptionist to add a new pet to an existing owner by providing a name, birth date, and pet type.
- **FR-002**: The system MUST reject a new pet submission when the name is blank (BR-PETS-001).
- **FR-003**: The system MUST reject a new pet submission when no pet type is selected (BR-PETS-002).
- **FR-004**: The system MUST reject a new pet submission when the birth date is absent (BR-PETS-003).
- **FR-005**: The system MUST reject a new pet submission when the birth date is in the future (BR-PETS-004).
- **FR-006**: The system MUST reject a new pet submission when the owner already has a pet with the same name (BR-PETS-005).
- **FR-007**: The system MUST allow a receptionist to edit the name, birth date, and type of an existing pet.
- **FR-008**: The system MUST apply the name-blank and future-birth-date validation rules on pet update as well as on creation.
- **FR-009**: The system MUST allow a receptionist to schedule a new visit for a pet by providing a date and a non-blank description.
- **FR-010**: The system MUST pre-populate the visit date field with the day after the current date when the visit creation form is first displayed (BR-PETS-007).
- **FR-011**: The system MUST reject a visit submission when the description is blank (BR-PETS-006).
- **FR-012**: The system MUST display a pet's visits in ascending date order on the owner's detail page.
- **FR-013**: The system MUST NOT provide a mechanism to delete a visit once it has been created; visit history is append-only (Constitution Principle II).
- **FR-014**: The system MUST prevent form submissions from supplying or overwriting database identifiers for pets or owners (BR-PETS-008).
- **FR-015**: The system MUST return an error when a pet operation is attempted for an owner ID that does not exist in the data store (BR-PETS-009).
- **FR-016**: The system MUST populate the pet type selection list from the persisted set of PetType records at the time the form is rendered.
- **FR-017**: All user-facing labels and validation messages in pet and visit forms MUST be externalised into message property files and translated in all supported language bundles (Constitution Principle VI).

### Key Entities

- **Pet**: A named animal registered under exactly one Owner. Carries a birth date, a classification (PetType), and an ordered collection of Visits. Name must be non-blank; birth date must be present and not in the future; type must be selected at creation.
- **PetType**: A read-only classification record (e.g., dog, cat, bird, hamster) used to categorise a Pet. Selected from a pre-existing list; not created or edited through the pet form.
- **Visit**: A veterinary appointment record attached to exactly one Pet. Carries a date (defaults to tomorrow) and a non-blank description. Immutable once created; the collection is ordered by date ascending.
- **Owner**: The registered guardian of one or more Pets. Pets are always accessed in the context of their owning Owner; the Owner must exist before any pet operation can proceed.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: A receptionist can complete the full new-pet registration flow — from opening the owner's profile to seeing the pet listed — without encountering an unhandled error.
- **SC-002**: All six validation rules (blank name, missing type on creation, null birth date, future birth date, duplicate name within owner, blank visit description) produce a visible, user-readable error message on the relevant form field without losing previously entered data.
- **SC-003**: A visit record submitted with a valid date and description appears in the pet's visit history on the owner's detail page, ordered correctly among any pre-existing visits, on the same page load that follows submission.
- **SC-004**: The visit date field is pre-filled with tomorrow's date on every fresh opening of the visit creation form, requiring no manual date entry for the common case of scheduling the next available appointment.
- **SC-005**: No visit record created through the system can be removed via any user-accessible action; the visit count for a pet is monotonically non-decreasing across all user sessions.
- **SC-006**: All pet and visit form labels and validation messages render correctly in every supported language bundle; no hard-coded English strings appear in the rendered HTML.

---

## Assumptions

- The list of available PetType values (dog, cat, bird, hamster, etc.) is pre-seeded in the data store and is not managed through the pet registration form.
- Only clinic receptionists interact with pet and visit forms; no self-service owner portal exists in this scope.
- The application runs as a single-clinic, single-location deployment; multi-clinic scenarios are out of scope (Constitution Principle VII).
- The H2 in-memory profile is used for development and automated testing only; production deployments use MySQL or PostgreSQL.
- Mobile-specific layout optimisation for pet and visit forms is not in scope for this baseline; the existing Thymeleaf/Bootstrap responsive layout is assumed sufficient.
- Billing, invoicing, and insurance claim generation triggered by visit creation are explicitly out of scope (Constitution Principle VII).
- Owner PII (name, address, telephone) displayed on the owner detail page alongside pet records is governed by the sensitive-data rules in Constitution Principle III; no additional masking is introduced by this feature.
- Concurrent duplicate-name submissions are handled at the persistence layer via `DataIntegrityViolationException`; no optimistic-locking strategy beyond what Spring Data JPA provides by default is assumed.