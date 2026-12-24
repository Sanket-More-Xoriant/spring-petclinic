**Generated-at**: 2026-12-24T07:30:07Z
**Baseline-commit**: unknown
# Feature Specification: Owners

**Feature Branch**: `001-owners-spring-petclinic`

**Status**: Draft

**Input**: User description: "Owners for spring-petclinic"

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Register a New Owner (Priority: P1)

A clinic receptionist fills in a registration form with the new owner's first name, last name, address, city, and telephone number. On successful submission the owner is saved and the receptionist is redirected to the owner's detail page.

**Why this priority**: Owner registration is the entry point for every downstream workflow (pet registration, visit scheduling). Without it no other owner-scoped operation is possible.

**Independent Test**: Navigate to the new-owner form, submit valid data, and confirm the owner detail page is displayed with the submitted values.

**Acceptance Scenarios**:

1. **Given** the receptionist is on the new-owner form, **When** they submit first name, last name, a non-blank address, a non-blank city, and a 10-digit telephone number, **Then** the owner is persisted and the owner detail page is shown.
2. **Given** the receptionist submits the form with a blank address, **When** the form is submitted, **Then** a validation error is shown and the owner is not saved. *(BR-001)*
3. **Given** the receptionist submits the form with a blank city, **When** the form is submitted, **Then** a validation error is shown and the owner is not saved. *(BR-002)*
4. **Given** the receptionist submits the form with a telephone number that is not exactly 10 digits (e.g., letters, fewer or more digits), **When** the form is submitted, **Then** a validation error is shown and the owner is not saved. *(BR-003)*
5. **Given** the receptionist submits the form with a blank last name, **When** the form is submitted, **Then** a validation error is shown and the owner is not saved. *(BR-004)*
6. **Given** a form submission that includes an `id` field in the request body, **When** the form is processed, **Then** the supplied `id` value is ignored and cannot override the system-assigned identifier. *(BR-005)*

---

### User Story 2 — Search for Existing Owners (Priority: P1)

A receptionist searches for owners by last name to locate a specific customer's record. The results are displayed in a paginated list of five records per page.

**Why this priority**: Finding an existing owner is a prerequisite for editing owner details, adding pets, and scheduling visits.

**Independent Test**: Seed several owners with known last names, perform a search, and verify the correct subset is returned in pages of five.

**Acceptance Scenarios**:

1. **Given** owners exist whose last name starts with "Smith", **When** the receptionist searches for "Smith", **Then** only matching owners are listed, five per page.
2. **Given** the receptionist searches with leading or trailing whitespace around a last name, **When** the search is submitted, **Then** the whitespace is stripped and results match as if no whitespace were present. *(BR-014)*
3. **Given** the receptionist submits the search form with no last name (empty input), **When** the search is submitted, **Then** all owners are returned, paginated at five per page. *(BR-014, BR-015)*
4. **Given** a search returns exactly one matching owner, **When** the result is processed, **Then** the receptionist is redirected directly to that owner's detail page rather than a list.
5. **Given** a search returns no matching owners, **When** the result is processed, **Then** an appropriate "no owners found" message is displayed.

---

### User Story 3 — View Owner Details (Priority: P1)

A receptionist opens an owner's detail page to see the owner's personal information and the full list of their registered pets, including each pet's name, type, birth date, and visit history.

**Why this priority**: The detail page is the hub from which pet registration and visit scheduling are initiated.

**Independent Test**: Load the detail page for a known owner ID and verify all owner fields and associated pets are displayed.

**Acceptance Scenarios**:

1. **Given** a valid owner ID, **When** the detail page is requested, **Then** the owner's first name, last name, address, city, telephone, and all associated pets are displayed.
2. **Given** an owner ID that does not exist in the system, **When** the detail page is requested, **Then** an error is raised and no detail page is rendered. *(BR-007)*

---

### User Story 4 — Edit an Existing Owner (Priority: P2)

A receptionist updates an owner's address, city, or telephone number to keep contact details current.

**Why this priority**: Contact details change over time; keeping them accurate is operationally important but does not block initial registration or visit scheduling.

**Independent Test**: Load the edit form for an existing owner, change the telephone number to a valid 10-digit value, submit, and confirm the updated value is shown on the detail page.

**Acceptance Scenarios**:

1. **Given** an existing owner, **When** the receptionist submits the edit form with valid updated values, **Then** the owner record is updated and the detail page reflects the new values.
2. **Given** the edit form is submitted with a telephone number that is not exactly 10 digits, **When** the form is processed, **Then** a validation error is shown and the record is not updated. *(BR-003)*
3. **Given** the edit form is submitted with a blank address or blank city, **When** the form is processed, **Then** a validation error is shown and the record is not updated. *(BR-001, BR-002)*
4. **Given** the owner ID embedded in the submitted form does not match the ID in the URL path, **When** the form is processed, **Then** a field error is raised and the update is aborted. *(BR-006)*
5. **Given** a form submission that includes an `id` field in the request body, **When** the form is processed, **Then** the supplied `id` value is ignored. *(BR-005)*

---

### User Story 5 — Add a Pet to an Owner (Priority: P2)

A receptionist registers a new pet under an existing owner by providing the pet's name, birth date, and type (e.g., dog, cat).

**Why this priority**: Pet registration is required before any visit can be scheduled, but the owner must exist first.

**Independent Test**: Navigate to the add-pet form for an existing owner, submit valid pet data, and confirm the pet appears on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** an existing owner, **When** the receptionist submits the add-pet form with a non-blank name, a valid birth date, and a selected pet type, **Then** the pet is saved and appears in the owner's pet list.
2. **Given** the add-pet form is submitted with a blank pet name, **When** the form is processed, **Then** a validation error is shown and the pet is not saved. *(BR-009)*
3. **Given** the add-pet form is submitted without selecting a pet type, **When** the form is processed, **Then** a validation error is shown and the pet is not saved. *(BR-010)*
4. **Given** the add-pet form is submitted without a birth date, **When** the form is processed, **Then** a validation error is shown and the pet is not saved. *(BR-011)*
5. **Given** a pet that already exists under the owner is submitted again (non-new pet), **When** the `addPet` guard is evaluated, **Then** the duplicate is silently ignored and the existing pet list is unchanged. *(BR-008)*

---

### User Story 6 — Edit an Existing Pet (Priority: P2)

A receptionist corrects or updates a pet's name, birth date, or type on an existing pet record.

**Why this priority**: Pet details may need correction after initial registration; this is lower priority than initial registration.

**Independent Test**: Load the edit-pet form for a known pet, change the birth date to a valid past date, submit, and confirm the updated value is shown on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** the receptionist submits the edit-pet form with valid updated values, **Then** the pet record is updated and the owner detail page reflects the changes.
2. **Given** the edit-pet form is submitted with a blank name, **When** the form is processed, **Then** a validation error is shown and the record is not updated. *(BR-009)*
3. **Given** the edit-pet form is submitted without a birth date, **When** the form is processed, **Then** a validation error is shown and the record is not updated. *(BR-011)*

---

### User Story 7 — Schedule a Visit for a Pet (Priority: P2)

A receptionist books a new veterinary visit for a specific pet by providing a visit date and a description of the reason for the visit.

**Why this priority**: Visit scheduling is a core clinic workflow but depends on both owner and pet already existing.

**Independent Test**: Navigate to the add-visit form for a known pet, submit a description with the pre-populated tomorrow date, and confirm the visit appears in the pet's visit history.

**Acceptance Scenarios**:

1. **Given** an existing pet, **When** the receptionist opens the add-visit form, **Then** the date field is pre-populated with tomorrow's date. *(BR-013)*
2. **Given** the add-visit form is displayed, **When** the receptionist submits a non-blank description, **Then** the visit is saved and appears in the pet's visit history.
3. **Given** the add-visit form is submitted with a blank description, **When** the form is processed, **Then** a validation error is shown and the visit is not saved. *(BR-012)*

---

### Edge Cases

- What happens when an owner ID supplied in the URL does not correspond to any stored record? The system raises an `IllegalArgumentException` and no owner-scoped page is rendered. *(BR-007)*
- What happens when the telephone field contains letters, special characters, or a number with fewer or more than 10 digits? The field-level pattern validation rejects the submission. *(BR-003)*
- What happens when the search last-name input contains only whitespace? After stripping, it is treated as an empty string and all owners are returned. *(BR-014)*
- What happens when a client attempts to supply an owner `id` or a nested `*.id` via form submission? The data binder disallows those fields and they are silently dropped. *(BR-005)*
- What happens when the owner ID in the edit form body differs from the path variable? The update is rejected with a field error. *(BR-006)*
- What happens when a pet with no type is submitted on the new-pet form? The `PetValidator` rejects the submission with a type-required error. *(BR-010)*
- What happens when a visit record already exists and a deletion is attempted? Visit records are append-only; deletion is not supported by the domain model. *(Constitution Principle II)*
- What happens when the search result set spans multiple pages? Results are paginated at exactly five records per page; the receptionist navigates between pages. *(BR-015)*

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow a receptionist to register a new owner by providing first name, last name, address, city, and telephone number.
- **FR-002**: The system MUST reject owner registration or update when `address` is blank. *(BR-001)*
- **FR-003**: The system MUST reject owner registration or update when `city` is blank. *(BR-002)*
- **FR-004**: The system MUST reject owner registration or update when `telephone` is blank or does not consist of exactly 10 digits. *(BR-003)*
- **FR-005**: The system MUST reject owner registration or update when `lastName` is blank. *(BR-004)*
- **FR-006**: The system MUST prevent clients from supplying or overriding an owner's `id` or any nested `*.id` via form submission. *(BR-005)*
- **FR-007**: The system MUST reject an owner update when the `id` value embedded in the submitted form does not match the owner ID in the URL path. *(BR-006)*
- **FR-008**: The system MUST raise an error when any owner-scoped operation references an owner ID that does not exist. *(BR-007)*
- **FR-009**: The system MUST allow a receptionist to search for owners by last name, stripping leading and trailing whitespace from the search input before querying. *(BR-014)*
- **FR-010**: The system MUST treat a null or empty last-name search input as a request to return all owners. *(BR-014)*
- **FR-011**: The system MUST paginate owner search results at exactly five records per page. *(BR-015)*
- **FR-012**: The system MUST redirect directly to the owner detail page when a last-name search returns exactly one matching owner.
- **FR-013**: The system MUST display an owner's personal details and the full list of associated pets on the owner detail page.
- **FR-014**: The system MUST allow a receptionist to update an existing owner's personal details subject to the same validation rules as registration.
- **FR-015**: The system MUST allow a receptionist to add a new pet to an existing owner, providing pet name, birth date, and pet type.
- **FR-016**: The system MUST reject a new-pet submission when the pet name is blank. *(BR-009)*
- **FR-017**: The system MUST reject a new-pet submission when no pet type is selected. *(BR-010)*
- **FR-018**: The system MUST reject a new-pet submission when no birth date is provided. *(BR-011)*
- **FR-019**: The system MUST silently ignore an attempt to add a pet that is not new (already persisted) to an owner's pet list. *(BR-008)*
- **FR-020**: The system MUST allow a receptionist to edit an existing pet's name, birth date, and type, subject to the same validation rules as pet creation.
- **FR-021**: The system MUST allow a receptionist to schedule a new visit for a pet by providing a visit date and a non-blank description.
- **FR-022**: The system MUST pre-populate the visit date field with tomorrow's date when the add-visit form is opened. *(BR-013)*
- **FR-023**: The system MUST reject a visit submission when the description is blank. *(BR-012)*
- **FR-024**: The system MUST NOT permit deletion of existing visit records; visit history is append-only. *(Constitution Principle II)*
- **FR-025**: The system MUST present pet type options sourced from the `PetType` reference data when displaying pet creation or edit forms.

### Key Entities

- **Owner**: A registered clinic customer. Mandatory attributes: first name, last name, address, city, telephone (exactly 10 digits). Owns zero or more Pets. Sensitive fields: name, address, telephone. *(Constitution Principle V)*
- **Pet**: A pet belonging to exactly one Owner. Mandatory attributes: name (non-blank), birth date (non-null), type (non-null PetType). Holds an ordered, append-only list of Visits.
- **PetType**: A reference classification for a pet (e.g., dog, cat). Mandatory attribute: name. Used as a mandatory foreign reference on Pet.
- **Visit**: A veterinary appointment record for a Pet. Mandatory attributes: date (defaults to tomorrow), description (non-blank). Immutable once created; append-only.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A receptionist can complete new owner registration — from opening the form to seeing the owner detail page — without encountering an unhandled error when all required fields are valid.
- **SC-002**: A receptionist can locate any existing owner by last name within two interactions (enter search term, view results or detail page).
- **SC-003**: Owner search results never display more than five records on a single page, regardless of total result set size. *(BR-015)*
- **SC-004**: All mandatory field validation errors (blank address, blank city, invalid telephone, blank last name) are surfaced to the receptionist on the same form page without data loss of other entered values.
- **SC-005**: A receptionist can add a pet to an existing owner and immediately see the pet listed on the owner detail page within the same session.
- **SC-006**: A receptionist can schedule a visit for a pet and immediately see the visit in the pet's visit history within the same session.
- **SC-007**: No owner, pet, or visit record is silently lost or corrupted as a result of a concurrent create or update operation. *(Constitution — Concurrency tests)*
- **SC-008**: Owner PII (name, address, telephone) is never written to application logs or exposed in browser error messages. *(Constitution Principle V)*

---

## Assumptions

- The application is a single-clinic, server-side-rendered web application; no REST API exposure of owner data is in scope beyond the existing `/vets` endpoint pattern. *(Constitution Principle I)*
- Authentication and authorisation of the receptionist role are out of scope for this feature; access control is not modelled in the current codebase.
- Billing, payment, insurance, and inventory workflows are explicitly out of scope. *(Constitution Principle VI)*
- The H2 in-memory database is used for development and CI; MySQL and PostgreSQL are the production-representative profiles. *(Constitution Principle IV)*
- Pet birth date validation (non-null, not after current date) is enforced by `PetValidator`; the spec reflects the validator's current behaviour as observed in the codebase.
- Visit date defaulting to tomorrow is a constructor-level default; the form does not enforce a hard minimum date beyond this default at the UI layer based on available evidence.
- Owner PII fields must not appear in logs at INFO level or below, in unprotected actuator endpoints, or in browser error messages. *(Constitution Principle V)*
- All user-facing strings are externalised to `messages_*.properties` files; any new form labels or error messages added for this feature must follow the same i18n pattern. *(Constitution — Internationalisation)*

---

## Business Rules

### BR-OWNERS-001 — Owner address must not be blank

**Rule**: An owner's `address` field is annotated `@NotBlank`; a blank address causes bean validation to reject the owner form submission.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` on `address` field

**Status**: Verified
---

### BR-OWNERS-002 — Owner city must not be blank

**Rule**: An owner's `city` field is annotated `@NotBlank`; a blank city causes bean validation to reject the owner form submission.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` on `city` field

**Status**: Verified
---

### BR-OWNERS-003 — Owner telephone must be exactly 10 digits

**Rule**: An owner's `telephone` field is annotated `@NotBlank` and `@Pattern(regexp="\\d{10}")`; any value that is blank or does not consist of exactly 10 decimal digits is rejected.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` + `@Pattern(regexp = "\\d{10}")` on `telephone` field

**Status**: Verified
---

### BR-OWNERS-004 — Owner last name must not be blank

**Rule**: `lastName` is inherited via `Person` → `NamedEntity`; the `name` field on `NamedEntity` is annotated `@NotBlank`, so a blank last name is rejected by bean validation.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java`
- Quoted evidence: `@NotBlank` on `name` field in `NamedEntity`

**Status**: Verified
---

### BR-OWNERS-005 — Owner ID cannot be supplied via form binding

**Rule**: `OwnerController` calls `dataBinder.setDisallowedFields("id", "*.id")`, preventing clients from setting or overriding an owner's ID through form submission.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `dataBinder.setDisallowedFields("id", "*.id")`

**Status**: Verified
---

### BR-OWNERS-006 — Owner ID in form body must match path variable on update

**Rule**: On update, `OwnerController` compares the `id` value in the submitted form against the `ownerId` path variable; a mismatch results in a field error and the update is aborted.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: mismatch is rejected with a field error and the update is aborted

**Status**: Verified
---

### BR-OWNERS-007 — Non-existent owner ID raises an error

**Rule**: An owner lookup by ID that yields no result throws `IllegalArgumentException`; no owner-scoped operation can proceed with an unknown ID.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `IllegalArgumentException` thrown when owner ID yields no result

**Status**: Verified
---

### BR-OWNERS-008 — Duplicate pets are silently ignored on addPet

**Rule**: `Owner.addPet` appends a pet to the owner's list only when `pet.isNew()` is true; an already-persisted pet passed to `addPet` is silently ignored.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `pet.isNew()` guard in `addPet`

**Status**: Verified
---

### BR-OWNERS-009 — Pet name must not be blank

**Rule**: `PetValidator` checks `StringUtils.hasText(pet.getName())`; an empty or whitespace-only name is rejected with a validation error.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `StringUtils.hasText` check rejects empty/whitespace names

**Status**: Verified
---

### BR-OWNERS-010 — New pet must have a type selected

**Rule**: `PetValidator` rejects a new pet submission when `type` is null; an existing pet is not re-validated for type.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: a null type on a new pet is rejected (validated programmatically via `PetValidator`)

**Status**: Verified
---

### BR-OWNERS-011 — Pet birth date must not be null

**Rule**: `PetValidator` rejects a pet submission when `birthDate` is null.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `Pet birthDate must not be null (validated programmatically via PetValidator)`

**Status**: Verified
---

### BR-OWNERS-012 — Visit description must not be blank

**Rule**: `Visit.description` is annotated `@NotBlank`; a blank description causes bean validation to reject the visit form submission.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on `description` field

**Status**: Verified
---

### BR-OWNERS-013 — New visit date defaults to tomorrow

**Rule**: The `Visit` constructor initialises `date` to `LocalDate.now().plusDays(1)`; the form pre-populates with this value.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `LocalDate.now().plusDays(1)` as default date in constructor

**Status**: Verified
---

### BR-OWNERS-014 — Owner search strips whitespace; null treated as empty

**Rule**: `OwnerController.processFindForm` calls `lastName.strip()` before querying; a null last name is coerced to an empty string, causing all owners to be returned.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `lastName.strip()`; a null last name is treated as an empty string to return all owners

**Status**: Verified
---

### BR-OWNERS-015 — Owner search results paginated at five per page

**Rule**: `OwnerController.processFindForm` uses a fixed page size of 5 when constructing the `PageRequest` for owner search queries.

**Source**:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: fixed page size of 5 records per page

**Status**: Verified