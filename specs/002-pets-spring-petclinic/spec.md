**Generated-at**: 2026-12-24T07:30:25Z
**Baseline-commit**: unknown
# Feature Specification: Pets Management

**Feature Branch**: `002-pets-spring-petclinic`

**Status**: Draft

**Input**: User description: "Pets for spring-petclinic"

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Register a New Pet for an Owner (Priority: P1)

A clinic staff member navigates to an owner's profile and adds a new pet by providing the pet's name, birth date, and type (e.g., dog, cat). The system validates the inputs and saves the pet under that owner.

**Why this priority**: Pet registration is the foundational act that makes all downstream workflows (visit scheduling, visit history) possible. Without a registered pet, no other pet-related feature can function.

**Independent Test**: Can be fully tested by navigating to an owner's detail page, submitting the "Add Pet" form with valid data, and confirming the pet appears in the owner's pet list.

**Acceptance Scenarios**:

1. **Given** a valid owner exists, **When** staff submits a new pet form with a non-blank name, a valid past birth date, and a selected pet type, **Then** the pet is saved and appears in the owner's pet list.
2. **Given** a valid owner exists, **When** staff submits a new pet form with a blank name, **Then** the form is re-displayed with a validation error and the pet is not saved.
3. **Given** a valid owner exists, **When** staff submits a new pet form without selecting a pet type, **Then** the form is re-displayed with a validation error and the pet is not saved.
4. **Given** a valid owner exists, **When** staff submits a new pet form with a birth date set to a future date, **Then** the form is re-displayed with a validation error and the pet is not saved.
5. **Given** a valid owner exists who already has a pet named "Buddy", **When** staff submits a new pet form with the name "Buddy", **Then** the form is re-displayed with a duplicate-name validation error and the pet is not saved.
6. **Given** an owner ID that does not exist in the system, **When** the add-pet page is requested for that owner ID, **Then** the system raises an error (IllegalArgumentException) and does not render the form.

---

### User Story 2 — Edit an Existing Pet's Details (Priority: P2)

A clinic staff member navigates to an owner's profile, selects an existing pet, and updates the pet's name, birth date, or type. The system validates the changes and persists them.

**Why this priority**: Pet details may need correction after initial registration (e.g., birth date entered incorrectly). Editing is essential for data accuracy but is secondary to initial registration.

**Independent Test**: Can be fully tested by loading the edit form for an existing pet, changing one or more fields, submitting, and confirming the updated values appear on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** staff updates the pet's name to a non-blank value and submits, **Then** the updated name is persisted and displayed.
2. **Given** an existing pet, **When** staff clears the pet's name and submits, **Then** the form is re-displayed with a validation error and the original name is retained.
3. **Given** an existing pet, **When** staff changes the birth date to a valid past date and submits, **Then** the updated birth date is persisted.
4. **Given** an existing pet, **When** staff changes the birth date to a future date and submits, **Then** the form is re-displayed with a validation error.
5. **Given** an existing pet, **When** staff changes the pet type and submits, **Then** the updated type is persisted.

---

### User Story 3 — Schedule a Visit for a Pet (Priority: P3)

A clinic staff member navigates to a pet's record and adds a new visit by providing a description. The visit date defaults to tomorrow. The system saves the visit and appends it to the pet's visit history.

**Why this priority**: Visit scheduling is the primary clinical workflow built on top of pet registration. It is lower priority than registration itself but is the main operational use of the pet record.

**Independent Test**: Can be fully tested by navigating to the "Add Visit" page for an existing pet, submitting a non-blank description, and confirming the new visit appears in the pet's visit history ordered by date ascending.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** staff submits a new visit with a non-blank description, **Then** the visit is saved with a date defaulting to tomorrow and appears in the pet's visit history.
2. **Given** an existing pet, **When** staff submits a new visit with a blank description, **Then** the form is re-displayed with a validation error and the visit is not saved.
3. **Given** an existing pet with multiple visits, **When** the pet's visit history is displayed, **Then** visits are ordered by date ascending.
4. **Given** an existing visit record, **When** any action attempts to delete that visit, **Then** the system does not permit deletion and the visit record remains intact.

---

### User Story 4 — View a Pet's Visit History (Priority: P4)

A clinic staff member views an owner's profile and sees each pet's accumulated visit history, ordered chronologically, to understand the pet's care timeline.

**Why this priority**: Read-only visibility into visit history supports clinical decision-making but does not block any write workflow.

**Independent Test**: Can be fully tested by navigating to an owner's detail page and confirming that each pet's visits are listed in ascending date order with their descriptions.

**Acceptance Scenarios**:

1. **Given** a pet with recorded visits, **When** the owner's detail page is loaded, **Then** all visits for that pet are displayed in ascending date order.
2. **Given** a pet with no recorded visits, **When** the owner's detail page is loaded, **Then** the pet is displayed with an empty visit history (no error).

---

### Edge Cases

- What happens when a pet form is submitted with an owner ID that does not exist? The system throws an `IllegalArgumentException` and does not render the form.
- What happens when a client attempts to supply an `id` field value in the pet or owner form submission? The `id` field is disallowed from binding; the submitted value is ignored and cannot be used to manipulate existing records.
- What happens when a pet's name duplicates an existing pet name for the same owner on creation? The form is re-displayed with a duplicate-name error; the pet is not saved. (Note: duplicate-name enforcement applies only on creation, not on edit, per the observed controller logic.)
- What happens when the pet type list is empty (no types configured in the data store)? The add/edit pet form renders with an empty type selector; submission without a type selection triggers the required-type validation error.
- What happens when a visit is created for a pet whose owner cannot be resolved? The controller requires a valid owner path variable; an unresolvable owner raises an `IllegalArgumentException` before the visit form is reached.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow clinic staff to register a new pet under an existing owner by providing a non-blank name, a valid past birth date, and a selected pet type.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — `processCreationForm`; `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`

- **FR-002**: System MUST reject pet creation when the pet name is blank.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java` — `validate` — BR-001

- **FR-003**: System MUST reject pet creation when no pet type is selected.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java` — `validate` — BR-002

- **FR-004**: System MUST reject pet creation or update when the birth date is null.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java` — `validate` — BR-003

- **FR-005**: System MUST reject pet creation or update when the birth date is in the future.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — BR-004

- **FR-006**: System MUST reject creation of a new pet whose name duplicates an existing pet name belonging to the same owner.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — BR-005

- **FR-007**: System MUST associate every pet with exactly one owner; the owner is identified by a required path variable, and an unresolvable owner ID MUST cause the request to fail with an error.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — BR-006

- **FR-008**: System MUST prevent client-side manipulation of `id` fields on pet and owner form submissions by disallowing `id` and nested `*.id` fields from data binding.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — `@InitBinder` — BR-007

- **FR-009**: System MUST allow clinic staff to update an existing pet's name, birth date, and type, subject to the same validation rules as creation (except the duplicate-name check does not apply on edit).
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — `processUpdateForm`

- **FR-010**: System MUST allow clinic staff to schedule a new visit for a pet by providing a non-blank description; the visit date MUST default to the day after the current date.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/Visit.java` — default constructor; `src/main/java/org/springframework/samples/petclinic/owner/Visit.java` — `@NotBlank description` — BR-008, BR-009

- **FR-011**: System MUST reject visit creation when the visit description is blank.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/Visit.java` — `@NotBlank` on `description` — BR-008

- **FR-012**: System MUST persist visit records as append-only; once created, a visit record MUST NOT be deleted.
  - Source: Spring PetClinic Constitution — Principle II — "Visit records MUST NOT be deleted once created; visit history MUST only be appended to."

- **FR-013**: System MUST display a pet's visits ordered by date ascending when rendering the owner's detail view.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/Pet.java` — `@OrderBy("date ASC")` on `visits`

- **FR-014**: System MUST eagerly load all visits associated with a pet when the pet is retrieved.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/Pet.java` — `@OneToMany(cascade=ALL, fetch=EAGER)`

- **FR-015**: System MUST populate the pet type selector from the `PetTypeRepository` when rendering the add or edit pet form.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/PetController.java` — `@ModelAttribute("types")`

- **FR-016**: System MUST accept and store pet birth dates and visit dates in `yyyy-MM-dd` format.
  - Source: `src/main/java/org/springframework/samples/petclinic/owner/Pet.java` — `@DateTimeFormat(pattern="yyyy-MM-dd")`; `src/main/java/org/springframework/samples/petclinic/owner/Visit.java` — `@DateTimeFormat(pattern="yyyy-MM-dd")`

### Key Entities

- **Pet**: A named animal registered under exactly one owner. Key attributes: name (non-blank), birth date (past or present, `yyyy-MM-dd`), pet type (mandatory reference to PetType). Owns a collection of visits (cascade all, eager fetch, ordered by date ascending).
- **PetType**: A classification category for a pet (e.g., dog, cat, bird, hamster). Identified by name. Referenced by Pet as a mandatory many-to-one association.
- **Visit**: A recorded veterinary appointment for a pet. Key attributes: description (non-blank), date (defaults to tomorrow, `yyyy-MM-dd`). Append-only; deletion is not permitted. Owned by Pet via a one-to-many association.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Clinic staff can complete new pet registration (name, birth date, type) and see the pet appear on the owner's profile without navigating away more than once.
- **SC-002**: All validation errors (blank name, missing type, null or future birth date, duplicate name on creation) are surfaced to the user on the same form page without data loss, so staff can correct and resubmit without re-entering unaffected fields.
- **SC-003**: A new visit is recorded and visible in the pet's visit history immediately after submission, with no additional steps required.
- **SC-004**: Visit history for any pet is always displayed in chronological (date ascending) order, regardless of the order in which visits were entered.
- **SC-005**: No visit record created through the normal workflow can be removed; the count of visits for a pet is monotonically non-decreasing over time.
- **SC-006**: Client-supplied identifier values in form submissions have no effect on which records are read or written; the system resolves all record identities from server-side path variables only.

---

## Assumptions

- The pet type catalogue (PetType records) is pre-populated in the data store; this feature does not include management of pet types.
- Duplicate-name enforcement applies only at the point of creation, not on subsequent edits, consistent with the observed controller logic.
- Visit date can be manually overridden by staff on the add-visit form (the default is tomorrow, but the field is editable); this is consistent with the date field being a stored, formatted `LocalDate` rather than a system-generated timestamp.
- The owner must already exist before a pet can be registered; owner creation is handled by a separate feature and is a prerequisite.
- All interactions are performed by authenticated clinic staff; end-owner (pet owner) self-service access is out of scope for this feature.
- Mobile-specific layout optimisation is out of scope; the feature is delivered via the existing Thymeleaf server-side rendered interface.
- Billing, invoicing, and payment processing associated with visits are explicitly out of scope per the project constitution (Principle VI).