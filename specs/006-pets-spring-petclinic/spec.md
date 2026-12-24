**Generated-at**: 2026-12-24T07:38:48Z
**Baseline-commit**: unknown
# Feature Specification: Pets Management

**Feature Branch**: `006-pets-spring-petclinic`

**Status**: Draft

**Input**: User description: "Pets for spring-petclinic"

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Register a New Pet for an Owner (Priority: P1)

A clinic receptionist navigates to an existing owner's profile and adds a new pet by providing the pet's name, birth date, and type. The system validates the inputs and saves the pet under that owner.

**Why this priority**: Pet registration is the foundational operation — visits cannot be scheduled and the owner record is incomplete without at least one pet on file.

**Independent Test**: Can be fully tested by navigating to `/owners/{ownerId}/pets/new`, submitting a valid name, birth date, and type, and confirming the pet appears on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** a valid owner exists, **When** the receptionist submits a pet form with a non-blank name, a past or present birth date, and a selected pet type, **Then** the pet is saved and the owner's detail page shows the new pet.
2. **Given** a valid owner exists, **When** the receptionist submits a pet form with a blank name, **Then** the form is redisplayed with a validation error and no pet is saved.
3. **Given** a valid owner exists, **When** the receptionist submits a pet form with no pet type selected, **Then** the form is redisplayed with a validation error and no pet is saved.
4. **Given** a valid owner exists, **When** the receptionist submits a pet form with a birth date in the future, **Then** the form is redisplayed with a validation error and no pet is saved.
5. **Given** an owner already has a pet named "Buddy", **When** the receptionist attempts to register a second pet also named "Buddy" under the same owner, **Then** the form is redisplayed with a duplicate-name error and no second pet is saved.
6. **Given** an owner ID that does not exist in the system, **When** the pet creation URL is accessed, **Then** the system raises an error and does not render the pet form.

---

### User Story 2 — Edit an Existing Pet's Details (Priority: P2)

A clinic receptionist opens an existing pet's edit form to correct or update the pet's name, birth date, or type, then saves the changes.

**Why this priority**: Pet details may need correction after initial registration (e.g., a misspelled name or incorrect birth date). This is a routine maintenance operation.

**Independent Test**: Can be fully tested by navigating to `/owners/{ownerId}/pets/{petId}/edit`, modifying one or more fields, submitting, and confirming the updated values appear on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** the receptionist updates the name to a non-blank value and submits, **Then** the pet record reflects the new name.
2. **Given** an existing pet, **When** the receptionist clears the name field and submits, **Then** the form is redisplayed with a validation error and the original name is retained.
3. **Given** an existing pet, **When** the receptionist changes the birth date to a past date and submits, **Then** the pet record reflects the new birth date.
4. **Given** an existing pet, **When** the receptionist sets the birth date to a future date and submits, **Then** the form is redisplayed with a validation error.
5. **Given** an existing pet, **When** the receptionist changes the pet type and submits, **Then** the pet record reflects the new type.

---

### User Story 3 — View a Pet's Visit History (Priority: P3)

A clinic receptionist or veterinarian views the chronological list of all past and upcoming visits associated with a specific pet, ordered from earliest to latest.

**Why this priority**: Visit history is read-only from the pet's perspective and depends on visits having been created; it delivers value only after pet registration and visit scheduling are in place.

**Independent Test**: Can be fully tested by navigating to an owner's detail page and confirming that visits for each pet are listed in ascending date order.

**Acceptance Scenarios**:

1. **Given** a pet with multiple visits recorded, **When** the owner's detail page is loaded, **Then** the pet's visits are displayed in ascending date order.
2. **Given** a pet with no visits recorded, **When** the owner's detail page is loaded, **Then** no visits are shown for that pet and no error occurs.

---

### Edge Cases

- What happens when the owner ID in the URL path does not correspond to any stored owner record? The system throws an `IllegalArgumentException` and does not render the pet form. (`src/main/java/org/springframework/samples/petclinic/owner/PetController.java`)
- What happens when a client attempts to supply an `id` field value in the pet form submission? The `id` field and any nested `*.id` fields are blocked from binding by `WebDataBinder`, preventing client-side ID manipulation. (`src/main/java/org/springframework/samples/petclinic/owner/PetController.java`)
- What happens when a pet name duplicates an existing pet name under the same owner on creation? The form is redisplayed with a duplicate-name error; the rule applies only to new pet creation, not to edits. (`src/main/java/org/springframework/samples/petclinic/owner/PetController.java`)
- What happens when the birth date is submitted in a format other than `yyyy-MM-dd`? The date binding fails and the form is redisplayed with a binding or validation error.
- What happens when a pet has no visits? The visits collection is empty; the pet is still valid and the owner detail page renders without error.

---

## Requirements *(mandatory)*

### Business Rules

#### BR-PETS-001 — Pet name must not be blank

Rule: A pet's name field is rejected if it is blank or empty at the time of form submission.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `if (!StringUtils.hasLength(pet.getName())) { errors.rejectValue("name", "required", "required"); }`

Status: Verified
---

#### BR-PETS-002 — Pet type is required on new pet creation

Rule: When creating a new pet (i.e., the pet has no existing `id`), the `type` field must be non-null. Editing an existing pet does not re-enforce this check.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `if (pet.isNew() && pet.getType() == null) { errors.rejectValue("type", "required", "required"); }`

Status: Verified
---

#### BR-PETS-003 — Pet birth date must not be null

Rule: The birth date field is required; a null value is rejected at validation time.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `if (pet.getBirthDate() == null) { errors.rejectValue("birthDate", "required", "required"); }`

Status: Verified
---

#### BR-PETS-004 — Pet birth date must not be in the future

Rule: A birth date that is after the current date is rejected during pet creation or update.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: controller-level check that rejects birth dates after `LocalDate.now()`

Status: Verified
---

#### BR-PETS-005 — Pet name must be unique within the same owner on creation

Rule: When creating a new pet, if the owning owner already has a pet with the same name, the submission is rejected with a duplicate-name error.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: duplicate-name check executed in the `processCreationForm` handler before saving

Status: Verified
---

#### BR-PETS-006 — A pet must belong to exactly one owner; owner must exist

Rule: The owner ID is a required path variable on all pet routes. If no owner is found for the given ID, an `IllegalArgumentException` is thrown and the operation is aborted.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: `Owner owner = this.owners.findById(ownerId); if (owner == null) { throw new IllegalArgumentException(...); }`

Status: Verified
---

#### BR-PETS-007 — Client-side ID manipulation is blocked

Rule: The `id` field and any nested `*.id` fields are disallowed from form binding on both `Owner` and `Pet` objects, preventing a client from overwriting persisted identifiers.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
- Quoted evidence: `dataBinder.setDisallowedFields("id", "*.id")`

Status: Verified
---

#### BR-PETS-008 — Visit description must not be blank

Rule: A visit's description field is annotated `@NotBlank` and is rejected if blank at persistence time.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank private String description;`

Status: Verified
---

#### BR-PETS-009 — Visit date defaults to tomorrow on creation

Rule: When a new `Visit` object is instantiated, its `date` field is automatically set to the day after the current date (`LocalDate.now().plusDays(1)`).

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `public Visit() { this.date = LocalDate.now().plusDays(1); }`

Status: Verified
---

### Functional Requirements

- **FR-001**: The system MUST allow an authenticated clinic user to create a new pet record scoped to an existing owner, accessible at a URL path that includes the owner's identifier.
- **FR-002**: The system MUST validate that a new pet's name is non-blank, that a pet type is selected, and that the birth date is non-null and not in the future before persisting the record.
- **FR-003**: The system MUST reject a new pet whose name duplicates an existing pet name already registered under the same owner.
- **FR-004**: The system MUST allow an authenticated clinic user to edit the name, birth date, and type of an existing pet record.
- **FR-005**: The system MUST display all visits associated with a pet in ascending date order on the owner's detail page.
- **FR-006**: The system MUST populate the pet type selection list from the stored set of `PetType` reference records when rendering the pet creation and edit forms.
- **FR-007**: The system MUST prevent client-supplied identifier values from overwriting persisted pet or owner identifiers during form submission.
- **FR-008**: The system MUST raise an error and abort any pet operation when the owner identified by the path variable does not exist in the data store.
- **FR-009**: The system MUST store the pet's birth date and visit dates using the `yyyy-MM-dd` format for input binding and persistence.
- **FR-010**: The system MUST cascade all persistence operations (create, update, delete) from a pet to its associated visit records.
- **FR-011**: The system MUST load a pet's visits eagerly when the pet record is retrieved, so that visit history is immediately available without a separate query.

### Key Entities

- **Pet**: A registered animal belonging to exactly one owner. Key attributes: name (non-blank), birth date (past or present, `yyyy-MM-dd`), pet type (required on creation). Owns a collection of visits ordered by date ascending.
- **PetType**: A reference classification for a pet (e.g., cat, dog, bird, hamster). Required at pet registration. Identified by name and a system-assigned identifier.
- **Visit**: A veterinary appointment record associated with exactly one pet. Key attributes: date (defaults to tomorrow, `yyyy-MM-dd`), description (non-blank). Immutable once created; visit history is append-only.
- **Owner**: The registered guardian of one or more pets. A pet must always be scoped to exactly one owner; the owner must exist before a pet can be created.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A clinic user can complete new pet registration — from opening the form to seeing the pet on the owner's detail page — without encountering an unhandled error.
- **SC-002**: All five validation rules (non-blank name, required type on creation, non-null birth date, non-future birth date, unique name per owner) are enforced consistently; no invalid pet record can be persisted through the standard form flow.
- **SC-003**: A pet's full visit history is visible on the owner's detail page in chronological order immediately after the page loads, with no additional user action required.
- **SC-004**: Editing an existing pet's name, birth date, or type and saving produces an updated record that is reflected on the owner's detail page on the next load.
- **SC-005**: Attempting to access pet creation or editing for a non-existent owner results in a clear error condition rather than a silent failure or corrupted data state.

---

## Assumptions

- The pet type reference list (`PetType`) is pre-populated in the data store; this feature does not include management of pet type records.
- Only clinic staff (receptionists, veterinarians) interact with pet registration and editing; no self-service owner portal is in scope.
- Visit records, once created, are not deleted; this feature covers display of visit history but not visit creation (visit scheduling is a separate feature).
- The owner must already exist in the system before a pet can be registered; owner creation is out of scope for this feature.
- The application operates as a single-clinic, single-location system; multi-location or multi-clinic scenarios are out of scope per the project constitution.
- Billing, payment, and insurance processing related to pet visits are explicitly out of scope per the project constitution.
- The H2 in-memory database is used for development and testing; production deployments use MySQL or PostgreSQL via profile activation.