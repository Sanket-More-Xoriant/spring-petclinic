**Generated-at**: 2026-12-24T07:51:22Z
**Baseline-commit**: unknown
# Feature Specification: Owners

**Feature Branch**: `001-owners-spring-petclinic`

**Status**: Draft

**Input**: User description: "Owners for spring-petclinic"

---

## Business Rules

### BR-OWNERS-001 — Owner address must not be blank

Rule:
The `address` field on `Owner` carries `@NotBlank`, causing Jakarta Bean Validation to reject any owner record whose address is absent or whitespace-only.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` on `address` field

Status: Verified
---

### BR-OWNERS-002 — Owner city must not be blank

Rule:
The `city` field on `Owner` carries `@NotBlank`, causing Jakarta Bean Validation to reject any owner record whose city is absent or whitespace-only.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` on `city` field

Status: Verified
---

### BR-OWNERS-003 — Owner telephone must be exactly 10 digits

Rule:
The `telephone` field on `Owner` carries both `@NotBlank` and `@Pattern(regexp="\\d{10}")`. Any telephone value that is blank or does not consist of exactly ten decimal digits is rejected by Bean Validation before persistence.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` + `@Pattern(regexp = "\\d{10}")` on `telephone` field

Status: Verified
---

### BR-OWNERS-004 — Owner last name must not be blank

Rule:
`Owner` extends `Person`, which extends `NamedEntity`. The `name` field in `NamedEntity` carries `@NotBlank`, so an owner submitted without a last name is rejected.

Source:
- `src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java`
- Quoted evidence: `@NotBlank` on `name` field in `NamedEntity`

Status: Verified
---

### BR-OWNERS-005 — Pet name must not be blank

Rule:
`PetValidator.validate()` calls `StringUtils.hasText(name)` and rejects the `name` field if the pet name is absent or whitespace-only.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: rejected via `PetValidator.validate()` using `StringUtils.hasText(name)`

Status: Verified
---

### BR-OWNERS-006 — New pet must have a type selected

Rule:
`PetValidator.validate()` checks `pet.isNew() && pet.getType() == null` and rejects the `type` field when a new pet is submitted without a type selection.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `pet.isNew() && pet.getType() == null` triggers rejection

Status: Verified
---

### BR-OWNERS-007 — Pet birth date must not be null

Rule:
`PetValidator.validate()` rejects the `birthDate` field when `pet.getBirthDate() == null`.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `pet.getBirthDate() == null` triggers rejection

Status: Verified
---

### BR-OWNERS-008 — PetValidator only applies to Pet instances

Rule:
`PetValidator.supports()` enforces `Pet.class.isAssignableFrom(clazz)`, preventing the validator from being applied to any non-Pet class.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `supports()` enforces `Pet.class.isAssignableFrom(clazz)`

Status: Verified
---

### BR-OWNERS-009 — Existing pets are not re-added to an owner

Rule:
`Owner.addPet()` checks `pet.isNew()` before appending to the pet list, so an already-persisted pet is never duplicated in the owner's collection.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `pet.isNew()` check in `addPet()`; existing pets are not re-added

Status: Verified
---

### BR-OWNERS-010 — Client-side ID tampering is blocked

Rule:
`OwnerController` calls `WebDataBinder.setDisallowedFields("id", "*.id")`, preventing any `id` or nested `*.id` value submitted in a web form from being bound to the model.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `WebDataBinder.setDisallowedFields("id", "*.id")`

Status: Verified
---

### BR-OWNERS-011 — Owner update requires matching ID

Rule:
On owner update, `OwnerController` compares the ID in the submitted form against the `ownerId` path variable; a mismatch adds a field error on `id` and rejects the update.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: a mismatch rejects the update with a field error on `id`

Status: Verified
---

### BR-OWNERS-012 — Owner lookup by ID must resolve to an existing record

Rule:
`OwnerController.findOwner()` and `showOwner()` throw `IllegalArgumentException` when the requested owner ID does not exist in the repository.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: a missing owner throws `IllegalArgumentException` (enforced in both `findOwner()` and `showOwner()`)

Status: Verified
---

### BR-OWNERS-013 — Last-name search strips whitespace; null treated as empty

Rule:
`OwnerController.processFindForm()` calls `lastName.strip()` before passing the value to the repository query. A null last name is coerced to an empty string, which causes the query to return all owners.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `lastName.strip()`; a null last name is treated as an empty string to return all owners

Status: Verified
---

### BR-OWNERS-014 — Visit description must not be blank

Rule:
The `description` field on `Visit` carries `@NotBlank`, causing Bean Validation to reject any visit submitted without a description.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on `description` field

Status: Verified
---

### BR-OWNERS-015 — New visit defaults to tomorrow's date

Rule:
`Visit` initialises its `date` field to `LocalDate.now().plusDays(1)` at construction time, so a newly created visit always defaults to the next calendar day.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `LocalDate.now().plusDays(1)` at construction time

Status: Verified
---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Register a New Owner (Priority: P1)

A clinic receptionist fills in the new-owner form with first name, last name, address, city, and a 10-digit telephone number, then submits it. The system validates all mandatory fields, persists the owner record, and redirects the receptionist to the owner's detail page.

**Why this priority**: Owner registration is the entry point for all downstream activity (pet registration, visit scheduling). Without a persisted owner, no other owner-module workflow can proceed.

**Independent Test**: Navigate to the new-owner form, submit valid data, and confirm the owner detail page is displayed with the submitted values. Delivers a fully usable owner record.

**Acceptance Scenarios**:

1. **Given** the new-owner form is open, **When** all fields (first name, last name, address, city, 10-digit telephone) are submitted with valid values, **Then** the owner is persisted and the receptionist is redirected to the owner detail page showing the submitted data.
2. **Given** the new-owner form is open, **When** the telephone field contains fewer or more than 10 digits, **Then** the form is re-displayed with a validation error on the telephone field and no record is persisted.
3. **Given** the new-owner form is open, **When** any of address, city, last name, or telephone is left blank, **Then** the form is re-displayed with a validation error on the blank field and no record is persisted.
4. **Given** the new-owner form is open, **When** the telephone field contains non-digit characters, **Then** the form is re-displayed with a validation error on the telephone field.

---

### User Story 2 — Search for Existing Owners by Last Name (Priority: P1)

A receptionist types a partial or full last name into the owner search form and submits it. The system returns a paginated list of matching owners. If exactly one match is found, the system redirects directly to that owner's detail page. If no match is found, the search form is re-displayed with a message indicating no results.

**Why this priority**: Owner search is the primary navigation path to all owner, pet, and visit records. It is used on nearly every clinic workflow.

**Independent Test**: Submit a last-name search that matches one owner, confirm redirect to detail page; submit a search matching multiple owners, confirm paginated list; submit a search with no matches, confirm empty-result message.

**Acceptance Scenarios**:

1. **Given** owners exist in the system, **When** a last name matching exactly one owner is submitted, **Then** the receptionist is redirected directly to that owner's detail page.
2. **Given** owners exist in the system, **When** a partial last name matching multiple owners is submitted, **Then** a paginated list of matching owners is displayed.
3. **Given** no owners match the submitted last name, **When** the search is submitted, **Then** the search form is re-displayed indicating no owners were found.
4. **Given** the search form is open, **When** the last-name field is left blank and the form is submitted, **Then** all owners are returned (blank is treated as a wildcard).
5. **Given** the search form is open, **When** the last-name value has leading or trailing whitespace, **Then** the whitespace is stripped before the query executes and results are equivalent to the trimmed value.

---

### User Story 3 — View Owner Detail and Pet/Visit History (Priority: P1)

A receptionist navigates to an owner's detail page by ID. The page displays the owner's personal information and a list of all their pets, each showing the pet's name, type, birth date, and full visit history.

**Why this priority**: The detail page is the hub from which pet registration and visit scheduling are initiated; it must be correct before those workflows are usable.

**Independent Test**: Load the detail page for a known owner ID and verify all owner fields and associated pets with their visits are displayed.

**Acceptance Scenarios**:

1. **Given** an owner with pets and visits exists, **When** the detail page is requested by owner ID, **Then** the owner's first name, last name, address, city, and telephone are displayed alongside each pet's name, type, birth date, and chronological visit history.
2. **Given** a non-existent owner ID is requested, **When** the detail page is loaded, **Then** an error is returned (system throws `IllegalArgumentException` for the missing record).
3. **Given** an owner has no pets, **When** the detail page is loaded, **Then** the owner's personal information is displayed with an empty pet list.

---

### User Story 4 — Update an Existing Owner (Priority: P2)

A receptionist opens the edit form for an existing owner, modifies one or more fields (address, city, telephone, first name, last name), and submits the changes. The system validates the updated values, persists the changes, and redirects to the owner detail page.

**Why this priority**: Owner contact details change over time; the update path must enforce the same validation rules as registration.

**Independent Test**: Load the edit form for an existing owner, change the telephone to a valid 10-digit value, submit, and confirm the detail page reflects the new value.

**Acceptance Scenarios**:

1. **Given** an existing owner's edit form is open, **When** valid updated values are submitted, **Then** the owner record is updated and the receptionist is redirected to the owner detail page showing the new values.
2. **Given** an existing owner's edit form is open, **When** the submitted form ID does not match the URL path owner ID, **Then** the update is rejected with a field error on `id` and no change is persisted.
3. **Given** an existing owner's edit form is open, **When** the telephone is changed to a value that is not exactly 10 digits, **Then** the form is re-displayed with a validation error and no change is persisted.
4. **Given** an existing owner's edit form is open, **When** address or city is cleared, **Then** the form is re-displayed with a validation error and no change is persisted.

---

### User Story 5 — Add a Pet to an Owner (Priority: P2)

A receptionist opens the new-pet form for an existing owner, enters the pet's name, selects a type from the available list, enters a birth date, and submits. The system validates all fields, associates the pet with the owner, and redirects to the owner detail page.

**Why this priority**: Pet registration is required before any visit can be scheduled; it depends on a valid owner already existing.

**Independent Test**: Open the new-pet form for an existing owner, submit valid pet data, and confirm the owner detail page lists the new pet.

**Acceptance Scenarios**:

1. **Given** an existing owner and at least one pet type exist, **When** a new pet is submitted with a non-blank name, a selected type, and a non-null birth date, **Then** the pet is persisted under the owner and the owner detail page is displayed with the new pet listed.
2. **Given** the new-pet form is open, **When** the pet name is blank, **Then** the form is re-displayed with a validation error on the name field.
3. **Given** the new-pet form is open, **When** no pet type is selected, **Then** the form is re-displayed with a validation error on the type field.
4. **Given** the new-pet form is open, **When** the birth date is left empty, **Then** the form is re-displayed with a validation error on the birth date field.

---

### User Story 6 — Edit an Existing Pet (Priority: P2)

A receptionist opens the edit form for an existing pet, modifies the name, type, or birth date, and submits. The system validates the changes and persists them without creating a duplicate pet entry under the owner.

**Why this priority**: Pet details (name, type, birth date) may need correction after initial registration.

**Independent Test**: Edit an existing pet's name, submit, and confirm the owner detail page shows the updated name without a duplicate pet entry.

**Acceptance Scenarios**:

1. **Given** an existing pet's edit form is open, **When** valid updated values are submitted, **Then** the pet record is updated and the owner detail page reflects the changes.
2. **Given** an existing pet's edit form is open, **When** the name is cleared, **Then** the form is re-displayed with a validation error and no change is persisted.
3. **Given** an existing pet is updated, **When** the update is persisted, **Then** the pet appears exactly once in the owner's pet list (no duplicate is created).

---

### User Story 7 — Schedule a Visit for a Pet (Priority: P2)

A receptionist opens the new-visit form for a specific pet belonging to an owner, enters a description, optionally adjusts the pre-filled date (which defaults to tomorrow), and submits. The system validates the description, persists the visit, and redirects to the owner detail page where the new visit appears in the pet's history.

**Why this priority**: Visit scheduling is the core clinical workflow; it depends on both owner and pet existing.

**Independent Test**: Open the new-visit form for an existing pet, submit a description with the default date, and confirm the visit appears in the pet's visit history on the owner detail page.

**Acceptance Scenarios**:

1. **Given** an existing owner and pet, **When** a visit is submitted with a non-blank description and a valid date, **Then** the visit is persisted and appears in the pet's visit history on the owner detail page.
2. **Given** the new-visit form is open, **When** the description is left blank, **Then** the form is re-displayed with a validation error on the description field and no visit is persisted.
3. **Given** the new-visit form is opened for a new visit, **When** the form is rendered, **Then** the date field is pre-populated with tomorrow's date.
4. **Given** a visit has been persisted, **When** any subsequent action is taken, **Then** the visit record remains in the pet's history and cannot be deleted.

---

### Edge Cases

- What happens when an owner ID in the URL does not correspond to any persisted record? The system throws `IllegalArgumentException` (BR-OWNERS-012).
- What happens when the owner update form submits an ID that differs from the path variable? The update is rejected with a field error on `id` (BR-OWNERS-011).
- What happens when the last-name search field is submitted with only whitespace? Whitespace is stripped and the result is equivalent to a blank search, returning all owners (BR-OWNERS-013).
- What happens when a new pet is submitted without a type? The type field is rejected by `PetValidator` (BR-OWNERS-006).
- What happens when an already-persisted pet is passed to `Owner.addPet()`? The pet is not appended again because `pet.isNew()` returns false (BR-OWNERS-009).
- What happens when a visit is submitted with a blank description? The `@NotBlank` constraint on `Visit.description` rejects the record (BR-OWNERS-014).
- What happens when a client submits a form with an `id` field populated? The `WebDataBinder` disallows binding of `id` and `*.id`, so the submitted value is ignored (BR-OWNERS-010).
- What happens when the owner search returns exactly one result? The controller redirects directly to that owner's detail page rather than displaying a list.
- What happens when the owner search returns zero results? The search form is re-displayed with a no-results indication.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow a receptionist to register a new owner by providing first name, last name, address, city, and telephone number.
- **FR-002**: The system MUST reject owner registration or update when address, city, or last name is blank.
- **FR-003**: The system MUST reject owner registration or update when the telephone number is not exactly 10 decimal digits.
- **FR-004**: The system MUST allow a receptionist to search for owners by last name, with blank or null last name returning all owners.
- **FR-005**: The system MUST strip leading and trailing whitespace from the last-name search value before executing the query.
- **FR-006**: The system MUST redirect directly to the owner detail page when a last-name search returns exactly one result.
- **FR-007**: The system MUST display a paginated list of matching owners when a last-name search returns more than one result.
- **FR-008**: The system MUST display the owner's personal information and all associated pets with their visit histories on the owner detail page.
- **FR-009**: The system MUST allow a receptionist to update an existing owner's personal information, subject to the same validation rules as registration.
- **FR-010**: The system MUST reject an owner update when the form-submitted owner ID does not match the owner ID in the URL path.
- **FR-011**: The system MUST disallow binding of `id` and `*.id` fields from web form submissions to prevent client-side ID tampering.
- **FR-012**: The system MUST return an error when an owner is requested by an ID that does not exist in the system.
- **FR-013**: The system MUST allow a receptionist to add a new pet to an existing owner by providing a non-blank name, a pet type selected from the available list, and a non-null birth date.
- **FR-014**: The system MUST reject new pet submission when the name is blank, the type is not selected, or the birth date is null.
- **FR-015**: The system MUST allow a receptionist to edit an existing pet's name, type, and birth date, subject to the same validation rules as pet creation.
- **FR-016**: The system MUST NOT add a duplicate entry to an owner's pet list when an existing pet is updated.
- **FR-017**: The system MUST allow a receptionist to schedule a visit for a pet by providing a non-blank description and a date.
- **FR-018**: The system MUST pre-populate the visit date with tomorrow's date when the new-visit form is opened.
- **FR-019**: The system MUST reject visit submission when the description is blank.
- **FR-020**: The system MUST retain all visit records permanently; visit records MUST NOT be deleted once created.
- **FR-021**: The system MUST populate the pet type selection list from the set of persisted `PetType` records.

### Key Entities

- **Owner**: A registered clinic customer identified by first name, last name, address, city, and a 10-digit telephone number. Owns zero or more pets. Sensitive fields: name, address, telephone.
- **Pet**: A pet belonging to exactly one owner, identified by a non-blank name, a mandatory pet type, and a birth date. Associated with zero or more visits.
- **PetType**: A classification category for a pet (e.g., dog, cat). Required at pet registration; sourced from a fixed persisted list.
- **Visit**: An append-only veterinary appointment record for a pet, identified by a non-blank description and a date (defaulting to tomorrow at creation). Cannot be deleted once persisted.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A receptionist can complete new owner registration — from opening the form to landing on the owner detail page — without encountering an unhandled error when all required fields are valid.
- **SC-002**: All mandatory field validation errors (blank address, blank city, invalid telephone, blank last name) are surfaced to the receptionist on the same form submission without data loss of the other entered fields.
- **SC-003**: An owner last-name search with a single matching result navigates directly to the owner detail page without an intermediate list step.
- **SC-004**: An owner last-name search with multiple matching results displays all matches in a paginated list, with each entry navigable to the corresponding owner detail page.
- **SC-005**: A new pet is visible on the owner detail page immediately after successful submission of the new-pet form.
- **SC-006**: A new visit is visible in the pet's visit history on the owner detail page immediately after successful submission of the new-visit form.
- **SC-007**: No visit record disappears from a pet's visit history after it has been successfully submitted; the history is strictly append-only.
- **SC-008**: Submitting a form with a manually injected `id` field does not alter any persisted record's identity.

---

## Assumptions

- The application is a single-clinic, server-side-rendered web application; there is no REST API or mobile client consuming these owner workflows.
- The pet type list is managed separately (outside the scope of this feature) and is assumed to contain at least one entry before pet registration is attempted.
- Pagination page size for owner search results is determined by the existing `Pageable` / `PageRequest` configuration already in place in `OwnerController`; this feature does not introduce a new page-size setting.
- Owner PII (name, address, telephone) is not exposed in application logs, error pages, or Actuator endpoints, in accordance with the project constitution's sensitive data handling principle.
- Visit records are created only through the new-visit form; there is no bulk import or programmatic creation path in scope.
- The birth date field on the pet form accepts the date as entered by the receptionist; the controller validates that it is not null but does not enforce a maximum date beyond what `PetValidator` checks.
- First name is captured for owners (inherited via `Person`) but the repository search is by last name only; first-name-only search is out of scope.
- Billing, payment, insurance, and multi-location management are explicitly out of scope per the project constitution.