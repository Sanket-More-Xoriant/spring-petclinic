**Generated-at**: 2026-12-24T08:56:43Z
**Baseline-commit**: unknown
# Feature Specification: Owners Management

**Feature Branch**: `001-owners-spring-petclinic`

**Status**: Draft

**Input**: User description: "Owners for spring-petclinic"

---

## Business Rules

### BR-OWNERS-001 — Owner address must not be blank

Rule:
The `address` field on an `Owner` record is annotated `@NotBlank`. Any attempt to create or update an owner with a blank address is rejected by Jakarta Bean Validation before the record is persisted.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` on `address` field

Status: Verified
---

### BR-OWNERS-002 — Owner city must not be blank

Rule:
The `city` field on an `Owner` record is annotated `@NotBlank`. Any attempt to create or update an owner with a blank city is rejected by Jakarta Bean Validation.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` on `city` field

Status: Verified
---

### BR-OWNERS-003 — Owner telephone must be exactly 10 digits

Rule:
The `telephone` field on an `Owner` record carries both `@NotBlank` and `@Pattern(regexp="\\d{10}")`. A telephone value that is blank or does not consist of exactly ten decimal digits is rejected.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `@NotBlank` + `@Pattern(regexp = "\\d{10}")` on `telephone` field

Status: Verified
---

### BR-OWNERS-004 — Owner ID cannot be set via form submission

Rule:
`OwnerController` registers `"id"` and `"*.id"` as disallowed fields on the `WebDataBinder`. A form submission that includes an `id` value is silently ignored; the system-assigned identifier cannot be overridden through the web layer.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `dataBinder.setDisallowedFields("id", "*.id")`

Status: Verified
---

### BR-OWNERS-005 — Form owner ID must match URL path ID on update

Rule:
When processing an owner update, `OwnerController` compares the `ownerId` embedded in the submitted form against the `ownerId` in the URL path. A mismatch causes a field error to be added and the update is aborted without persisting any change.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: mismatch is rejected with a field error and the update is aborted

Status: Verified
---

### BR-OWNERS-006 — Non-existent owner ID halts processing

Rule:
Any controller operation that resolves an owner by ID (load for display, edit, pet operations, visit operations) throws `IllegalArgumentException` if no record exists for the supplied `ownerId`. Processing stops immediately.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `a non-existent ownerId throws IllegalArgumentException and halts processing`

Status: Verified
---

### BR-OWNERS-007 — Duplicate pet not re-added to owner

Rule:
`Owner.addPet()` guards against re-adding an already-persisted pet. The pet is appended to the owner's list only when `pet.isNew()` returns true; existing pets are skipped.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
- Quoted evidence: `pet.isNew()` guard in `addPet`; existing pets are not re-added

Status: Verified
---

### BR-OWNERS-008 — Pet name must not be blank

Rule:
`PetValidator` rejects a pet whose `name` field is empty or whitespace-only, checked via `StringUtils.hasText`.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `StringUtils.hasText` check on `name`

Status: Verified
---

### BR-OWNERS-009 — New pet must have a type selected

Rule:
`PetValidator` rejects a new pet (`pet.isNew()`) whose `type` is `null`. An existing pet may retain its previously assigned type without re-selection.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `pet.isNew() && pet.getType() == null` is rejected

Status: Verified
---

### BR-OWNERS-010 — Pet birth date must not be null

Rule:
`PetValidator` rejects a pet record whose `birthDate` is `null`.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java`
- Quoted evidence: `Pet birthDate must not be null`

Status: Verified
---

### BR-OWNERS-011 — Visit description must not be blank

Rule:
The `description` field on a `Visit` record is annotated `@NotBlank`. A visit submitted without a description is rejected by Jakarta Bean Validation.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on `description` field

Status: Verified
---

### BR-OWNERS-012 — New visit defaults to tomorrow's date

Rule:
When a new `Visit` object is constructed, its `date` field is initialised to `LocalDate.now().plusDays(1)`. The user may override this value, but the default presented in the form is always the next calendar day.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `defaults to LocalDate.now().plusDays(1)`

Status: Verified
---

### BR-OWNERS-013 — Owner last-name search strips whitespace; null returns all records

Rule:
Before executing a last-name search, `OwnerController` calls `lastName.strip()` to remove leading and trailing whitespace. A `null` last name is treated as an empty string, causing the query to return all owner records.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `lastName.strip()`; `a null last name is treated as an empty string to return all records`

Status: Verified
---

### BR-OWNERS-014 — Owner search results are paginated at 5 records per page

Rule:
`OwnerController.processFindForm` uses a fixed page size of 5. Regardless of total result count, at most 5 owner records are returned per page.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
- Quoted evidence: `paginated with a fixed page size of 5 records per page`

Status: Verified
---

### BR-OWNERS-015 — Visit records are append-only

Rule:
Visit records are never deleted once created. The visit history for a pet is strictly append-only; no delete or update path exists for visit records.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java` (entity design); constitution Principle II
- Quoted evidence: `visit records are append-only; stored in visits table`

Status: Verified
---

### BR-OWNERS-016 — Owner PII must not appear in logs or error responses

Rule:
Owner `name`, `address`, and `telephone` fields are designated sensitive. These values must not be written to application logs at any level, must not appear in error responses rendered to the browser, and must not be included in any endpoint response beyond what clinic operations require.

Source:
- `.specify/memory/constitution.md` — Principle III
- Quoted evidence: `MUST NOT be written to application logs at DEBUG level or above, MUST NOT be exposed in error responses or stack traces rendered to the browser`
Status: Inferred

_Note: demoted from Verified — cited source was not quoted from the read context._
---

## User Scenarios & Testing

### User Story 1 — Register a New Owner (Priority: P1)

A clinic receptionist opens the "New Owner" form, enters the owner's first name, last name, address, city, and a 10-digit telephone number, and submits. The system validates all fields and, on success, redirects to the newly created owner's detail page.

**Why this priority**: Owner registration is the entry point for all downstream activity (pet registration, visit scheduling). Without it, no other owner-related workflow can begin.

**Independent Test**: Navigate to the new-owner form, submit valid data, and confirm the owner detail page loads with the submitted values. Delivers a fully usable owner record.

**Acceptance Scenarios**:

1. **Given** the new-owner form is open, **When** all fields are filled with valid data (non-blank name/address/city, exactly 10-digit telephone) and submitted, **Then** the owner is saved and the browser redirects to that owner's detail page.
2. **Given** the new-owner form is open, **When** the telephone field contains fewer or more than 10 digits, **Then** the form is re-displayed with a validation error on the telephone field and no record is created.
3. **Given** the new-owner form is open, **When** address or city is left blank, **Then** the form is re-displayed with a validation error on the blank field and no record is created.
4. **Given** the new-owner form is open, **When** an `id` value is injected into the form payload, **Then** the system ignores the injected value and assigns its own identifier.

---

### User Story 2 — Search for an Existing Owner (Priority: P1)

A receptionist types a last name (or part of one) into the owner search form and submits. The system returns a paginated list of matching owners (5 per page). If exactly one match is found, the system redirects directly to that owner's detail page.

**Why this priority**: Search is the primary navigation path to any owner record and is a prerequisite for editing, pet management, and visit scheduling.

**Independent Test**: With at least one owner in the system, submit a last-name search and confirm the results list or direct redirect behaviour. Delivers the ability to locate any owner record.

**Acceptance Scenarios**:

1. **Given** multiple owners exist, **When** a last name matching more than one owner is submitted, **Then** a paginated list of matching owners is displayed with at most 5 records per page.
2. **Given** one owner exists with last name "Smith", **When** "Smith" is submitted as the search term, **Then** the browser redirects directly to that owner's detail page.
3. **Given** no owner matches the submitted last name, **Then** the search form is re-displayed with a message indicating no owners were found.
4. **Given** the search form is submitted with leading or trailing whitespace around the last name, **Then** the whitespace is stripped before the query executes and results are identical to a trimmed search.
5. **Given** the search form is submitted with no last name (empty field), **Then** all owners are returned, paginated at 5 per page.
6. **Given** more than 5 matching owners exist, **When** the user navigates to page 2, **Then** the next 5 results are displayed.

---

### User Story 3 — View and Edit Owner Details (Priority: P2)

A receptionist opens an owner's detail page, reviews the owner's information and associated pets, then navigates to the edit form to correct a telephone number or address. On submission the updated record is saved and the detail page reflects the change.

**Why this priority**: Owner data changes over time (address moves, telephone updates). Edit capability is essential for data accuracy but is secondary to registration and search.

**Independent Test**: Load an existing owner's edit form, change the telephone number to a valid 10-digit value, submit, and confirm the detail page shows the updated number.

**Acceptance Scenarios**:

1. **Given** an owner detail page is open, **When** the receptionist clicks "Edit Owner", **Then** the edit form is pre-populated with the owner's current data.
2. **Given** the edit form is submitted with valid data, **Then** the owner record is updated and the browser redirects to the owner's detail page showing the new values.
3. **Given** the edit form is submitted with an invalid telephone (not exactly 10 digits), **Then** the form is re-displayed with a validation error and no change is persisted.
4. **Given** a tampered form submission where the owner ID in the form body differs from the ID in the URL, **Then** the update is rejected with a field error and no change is persisted.
5. **Given** an owner ID in the URL that does not exist, **Then** processing halts and an error is returned to the caller.

---

### User Story 4 — Add a Pet to an Owner (Priority: P2)

A receptionist opens an owner's detail page and adds a new pet by providing the pet's name, birth date, and type. The pet is saved and appears in the owner's pet list.

**Why this priority**: Pet registration is required before any visit can be scheduled, but it depends on an owner already existing.

**Independent Test**: Navigate to an existing owner, add a pet with a valid name, birth date, and type, and confirm the pet appears on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** an owner detail page is open, **When** a new pet is added with a non-blank name, a non-null birth date, and a selected type, **Then** the pet is saved and listed under the owner's pets.
2. **Given** the new-pet form is submitted with a blank name, **Then** the form is re-displayed with a validation error and no pet is created.
3. **Given** the new-pet form is submitted without selecting a pet type, **Then** the form is re-displayed with a validation error and no pet is created.
4. **Given** the new-pet form is submitted without a birth date, **Then** the form is re-displayed with a validation error and no pet is created.
5. **Given** a pet already exists on the owner, **When** the same pet object is processed again, **Then** it is not duplicated in the owner's pet list.

---

### User Story 5 — Edit an Existing Pet (Priority: P3)

A receptionist corrects a pet's name or birth date via the edit-pet form. The updated pet record is saved and the owner's detail page reflects the change.

**Why this priority**: Pet data corrections are less frequent than registration and do not block any other workflow.

**Independent Test**: Open the edit form for an existing pet, change the name, submit, and confirm the owner detail page shows the updated name.

**Acceptance Scenarios**:

1. **Given** a pet edit form is open, **When** a valid name and birth date are submitted, **Then** the pet record is updated and the owner detail page reflects the change.
2. **Given** the pet edit form is submitted with a blank name, **Then** the form is re-displayed with a validation error and no change is persisted.
3. **Given** the pet edit form is submitted without a birth date, **Then** the form is re-displayed with a validation error and no change is persisted.

---

### User Story 6 — Schedule a Visit for a Pet (Priority: P2)

A receptionist opens the visit-scheduling form for a specific pet, reviews the pre-filled date (tomorrow), optionally changes it, enters a description, and submits. The visit is appended to the pet's visit history.

**Why this priority**: Visit scheduling is a core clinic operation and depends on both an owner and a pet already existing.

**Independent Test**: Navigate to a pet's visit form, submit a description with the default date, and confirm the visit appears in the pet's visit history.

**Acceptance Scenarios**:

1. **Given** the visit form is open for a pet, **When** the form loads, **Then** the date field is pre-filled with tomorrow's date.
2. **Given** the visit form is open, **When** a non-blank description is submitted, **Then** the visit is saved and appears in the pet's visit history.
3. **Given** the visit form is submitted with a blank description, **Then** the form is re-displayed with a validation error and no visit is created.
4. **Given** a visit has been saved, **When** any user views the pet's visit history, **Then** the visit record is present and cannot be deleted or modified.

---

### Edge Cases

- What happens when an owner ID in the URL path does not correspond to any record? → `IllegalArgumentException` is thrown and processing halts (BR-OWNERS-006).
- What happens when the telephone field contains letters or special characters? → The `@Pattern(regexp="\\d{10}")` constraint rejects the value and the form is re-displayed with an error (BR-OWNERS-003).
- What happens when the owner search returns exactly one result? → The controller redirects directly to that owner's detail page rather than showing a list.
- What happens when the owner search returns zero results? → The search form is re-displayed; no list is shown.
- What happens when a form submission attempts to set the owner or pet `id` field? → The `WebDataBinder` disallowed-fields configuration silently drops the value (BR-OWNERS-004).
- What happens when the visit form is submitted for a pet whose owner does not exist? → `OwnerRepository` lookup fails with `IllegalArgumentException` and processing halts (BR-OWNERS-006).
- What happens when a pet's type is changed on edit? → `PetValidator` only enforces type presence for new pets; an existing pet may be updated without re-selecting type (BR-OWNERS-009).
- What happens when the owner last-name search field contains only whitespace? → Whitespace is stripped, the effective query is empty, and all owners are returned paginated (BR-OWNERS-013).
- What happens when there are more than 5 owners matching a search? → Results are paginated; the first page shows 5 records and subsequent pages are accessible via pagination controls (BR-OWNERS-014).

---

## Requirements

### Functional Requirements

- **FR-001**: The system MUST allow a receptionist to register a new owner by providing first name, last name, address, city, and telephone number.
- **FR-002**: The system MUST reject owner registration or update when address is blank (BR-OWNERS-001).
- **FR-003**: The system MUST reject owner registration or update when city is blank (BR-OWNERS-002).
- **FR-004**: The system MUST reject owner registration or update when telephone is blank or does not consist of exactly 10 decimal digits (BR-OWNERS-003).
- **FR-005**: The system MUST prevent the owner or pet identifier from being set or overridden via form submission (BR-OWNERS-004).
- **FR-006**: The system MUST reject an owner update when the owner identifier in the submitted form does not match the identifier in the URL (BR-OWNERS-005).
- **FR-007**: The system MUST halt processing and signal an error when an owner identifier supplied in a URL does not correspond to an existing record (BR-OWNERS-006).
- **FR-008**: The system MUST allow a receptionist to search for owners by last name, with leading and trailing whitespace stripped before the query executes (BR-OWNERS-013).
- **FR-009**: The system MUST treat a null or empty last-name search as a request to return all owner records (BR-OWNERS-013).
- **FR-010**: The system MUST redirect directly to the owner detail page when a last-name search returns exactly one result.
- **FR-011**: The system MUST display owner search results paginated at 5 records per page (BR-OWNERS-014).
- **FR-012**: The system MUST allow a receptionist to edit an existing owner's address, city, and telephone number.
- **FR-013**: The system MUST allow a receptionist to add a new pet to an existing owner, requiring a non-blank name, a non-null birth date, and a selected pet type (BR-OWNERS-008, BR-OWNERS-009, BR-OWNERS-010).
- **FR-014**: The system MUST prevent a pet that already exists on an owner from being added a second time (BR-OWNERS-007).
- **FR-015**: The system MUST allow a receptionist to edit an existing pet's name and birth date, with the same name and birth-date validation applied as on creation (BR-OWNERS-008, BR-OWNERS-010).
- **FR-016**: The system MUST allow a receptionist to schedule a visit for a pet by providing a description and a date, with the date defaulting to the next calendar day (BR-OWNERS-011, BR-OWNERS-012).
- **FR-017**: The system MUST reject a visit submission when the description is blank (BR-OWNERS-011).
- **FR-018**: The system MUST display the full visit history for a pet on the owner detail page; visit records MUST NOT be deletable or editable (BR-OWNERS-015).
- **FR-019**: The system MUST NOT include owner name, address, or telephone in application logs or browser-rendered error responses (BR-OWNERS-016).
- **FR-020**: The system MUST display all pets belonging to an owner on the owner detail page, ordered by pet name.

### Key Entities

- **Owner**: A registered clinic customer identified by first name, last name, address, city, and a 10-digit telephone number. Owns zero or more pets. Sensitive fields: name, address, telephone.
- **Pet**: An animal registered under exactly one owner. Characterised by name, birth date, and a mandatory pet type. Carries an append-only list of visits.
- **PetType**: A named category for a pet (e.g., dog, cat). Selected at pet registration; required for new pets.
- **Visit**: A veterinary appointment record for a specific pet. Identified by date and a mandatory description. Immutable once created; append-only.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: A receptionist can complete new owner registration — from opening the form to landing on the owner detail page — without encountering an unexpected error when all required fields are valid.
- **SC-002**: A last-name search with a known exact match returns the correct owner detail page directly (single-result redirect behaviour is exercised without manual list navigation).
- **SC-003**: All owner, pet, and visit validation rules (BR-OWNERS-001 through BR-OWNERS-015) are enforced consistently: every invalid submission is rejected with a field-level error message and no partial data is persisted.
- **SC-004**: Owner search results never exceed 5 records on a single page regardless of total match count.
- **SC-005**: A new visit record appears in the pet's visit history immediately after submission and remains present on all subsequent views of that pet's history.
- **SC-006**: No owner PII (name, address, telephone) appears in any application log entry or browser-rendered error page produced during normal or error-path operation.
- **SC-007**: All acceptance scenarios defined in User Stories 1–6 pass without defect in the H2, MySQL, and PostgreSQL database profiles.

---

## Assumptions

- The application is operated by clinic receptionists via a desktop web browser; no mobile-specific layout is required for this feature.
- Authentication and authorisation (controlling which staff members can register or edit owners) are outside the scope of this feature; the existing application security posture is unchanged.
- The list of available pet types (`PetType` records) is pre-populated in the database and managed separately; this feature does not include pet-type administration.
- Pagination controls (page navigation UI) are already present in the Thymeleaf templates; this feature does not require changes to the pagination component itself.
- The H2 in-memory profile is used for development and unit testing only; MySQL and PostgreSQL profiles are used for integration testing via Testcontainers, consistent with the project constitution.
- Owner records are never deleted through the web interface; no delete workflow is in scope.
- The `firstName` and `lastName` fields on `Owner` are inherited from the `Person` base class and carry `@NotBlank` constraints; these constraints are treated as active and enforced even though they are not re-stated in `OwnerController` directly.
- All user-facing strings in Thymeleaf templates are externalised into message property files per constitution Principle VI; no hard-coded display strings are introduced.
- Billing, payment, inventory, insurance, and multi-clinic capabilities are explicitly out of scope per constitution Principle VII.