**Generated-at**: 2026-12-24T07:38:22Z
**Baseline-commit**: unknown
# Feature Specification: Owners

**Feature Branch**: `005-owners-spring-petclinic`

**Status**: Draft

**Input**: User description: "Owners for spring-petclinic"

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Register a New Owner (Priority: P1)

A clinic receptionist fills in the new-owner form with the owner's first name, last name, address, city, and a 10-digit telephone number, then submits it. The system validates the data, persists the new owner record, and redirects the receptionist to that owner's detail page.

**Why this priority**: Owner registration is the entry point for all downstream activity (pet registration, visit scheduling). Without a persisted owner, no other workflow can proceed.

**Independent Test**: Navigate to `/owners/new`, submit a valid form, and confirm the browser redirects to `/owners/{id}` showing the submitted details.

**Acceptance Scenarios**:

1. **Given** the receptionist is on the new-owner form, **When** they submit first name, last name, a non-blank address, a non-blank city, and exactly 10 digits as the telephone number, **Then** the owner is saved and the browser redirects to `/owners/{newId}`.
2. **Given** the receptionist submits the form with a blank address, **Then** the form is re-displayed with a validation error on the address field and no record is persisted.
3. **Given** the receptionist submits the form with a blank city, **Then** the form is re-displayed with a validation error on the city field and no record is persisted.
4. **Given** the receptionist submits the form with a telephone number that is not exactly 10 digits (e.g., letters, fewer digits, more digits), **Then** the form is re-displayed with a validation error on the telephone field and no record is persisted.
5. **Given** the receptionist submits the form with a blank telephone number, **Then** the form is re-displayed with a validation error on the telephone field and no record is persisted.

---

### User Story 2 — Find an Existing Owner (Priority: P1)

A receptionist searches for owners by last name. The system returns a paginated list of matching owners. If exactly one match is found, the system redirects directly to that owner's detail page. If no match is found, the search form is re-displayed with a message indicating no owners were found.

**Why this priority**: Finding an owner is required before editing their record, adding a pet, or scheduling a visit. It is the primary navigation path for all owner-related operations.

**Independent Test**: Navigate to `/owners`, submit a last-name search, and verify the results list or direct redirect behaviour for single and multiple matches.

**Acceptance Scenarios**:

1. **Given** the receptionist submits a last-name search that matches multiple owners, **When** the results are returned, **Then** a paginated list of matching owners is displayed at `/owners?page=1`.
2. **Given** the receptionist submits a last-name search that matches exactly one owner, **Then** the browser redirects directly to `/owners/{id}` for that owner.
3. **Given** the receptionist submits a last-name search that matches no owners, **Then** the search form is re-displayed with a message indicating no owners were found.
4. **Given** the receptionist submits an empty last-name search, **Then** all owners are returned in a paginated list.

---

### User Story 3 — View Owner Details (Priority: P1)

A receptionist views the detail page for a specific owner. The page displays the owner's personal information and the full list of their pets (ordered by name), with each pet's type, birth date, and visit history shown.

**Why this priority**: The owner detail page is the hub from which pet management and visit scheduling are initiated.

**Independent Test**: Navigate to `/owners/{id}` for a known owner and verify that personal details and the pet list (ordered by name) are displayed correctly.

**Acceptance Scenarios**:

1. **Given** a valid owner ID, **When** the receptionist navigates to `/owners/{id}`, **Then** the owner's first name, last name, address, city, and telephone are displayed.
2. **Given** an owner with multiple pets, **When** the detail page loads, **Then** pets are listed in alphabetical order by name.
3. **Given** an owner ID that does not exist in the database, **When** the receptionist navigates to `/owners/{id}`, **Then** the system raises an error (IllegalArgumentException) and the request does not complete normally.

---

### User Story 4 — Edit an Existing Owner (Priority: P2)

A receptionist updates an existing owner's address, city, or telephone number. The system validates the updated data and persists the changes, then redirects to the owner's detail page.

**Why this priority**: Owner contact details change over time; the clinic must be able to keep records current. This is secondary to registration and lookup but essential for data accuracy.

**Independent Test**: Navigate to `/owners/{id}/edit`, submit a changed telephone number, and confirm the detail page reflects the update.

**Acceptance Scenarios**:

1. **Given** the receptionist is on the edit form for an existing owner, **When** they submit valid updated details, **Then** the changes are persisted and the browser redirects to `/owners/{id}`.
2. **Given** the receptionist submits the edit form with an invalid telephone number, **Then** the form is re-displayed with a validation error and no changes are persisted.
3. **Given** the form submission contains an owner ID in the form body that does not match the `{id}` in the URL, **Then** the submission is rejected with a field error on the ID field and no changes are persisted.
4. **Given** the receptionist attempts to edit an owner that does not exist, **Then** the system raises an error and the request does not complete normally.

---

### User Story 5 — Add a Pet to an Owner (Priority: P2)

A receptionist adds a new pet to an existing owner's record. The pet requires a non-blank name, a non-null pet type selected from the available reference list, and a non-null birth date. On success, the pet is associated with the owner and the owner's detail page is shown.

**Why this priority**: Pet registration is required before visits can be scheduled. It depends on owner registration (P1) being complete.

**Independent Test**: Navigate to `/owners/{id}/pets/new`, submit a valid pet form, and confirm the pet appears on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** the receptionist submits a new-pet form with a non-blank name, a selected pet type, and a valid birth date, **Then** the pet is saved and associated with the owner, and the browser redirects to `/owners/{id}`.
2. **Given** the receptionist submits a new-pet form with a blank name, **Then** the form is re-displayed with a validation error on the name field.
3. **Given** the receptionist submits a new-pet form without selecting a pet type, **Then** the form is re-displayed with a validation error on the type field.
4. **Given** the receptionist submits a new-pet form without a birth date, **Then** the form is re-displayed with a validation error on the birth date field.

---

### User Story 6 — Edit an Existing Pet (Priority: P3)

A receptionist updates the name, type, or birth date of an existing pet. The system validates the changes and persists them, then redirects to the owner's detail page.

**Why this priority**: Pet details may need correction after initial registration. This is lower priority than adding a pet because it does not block visit scheduling.

**Independent Test**: Navigate to `/owners/{id}/pets/{petId}/edit`, submit a changed birth date, and confirm the detail page reflects the update.

**Acceptance Scenarios**:

1. **Given** the receptionist submits a valid edit for an existing pet, **Then** the changes are persisted and the browser redirects to `/owners/{id}`.
2. **Given** the receptionist clears the pet name and submits, **Then** the form is re-displayed with a validation error on the name field.
3. **Given** the receptionist clears the birth date and submits, **Then** the form is re-displayed with a validation error on the birth date field.

---

### User Story 7 — Schedule a Visit for a Pet (Priority: P2)

A receptionist books a new veterinary visit for a specific pet. The visit form pre-populates the date with tomorrow's date. The receptionist provides a non-blank description. On success, the visit is appended to the pet's visit history and the owner's detail page is shown.

**Why this priority**: Visit scheduling is a core clinic workflow. It depends on both owner and pet existing (P1/P2).

**Independent Test**: Navigate to `/owners/{id}/pets/{petId}/visits/new`, submit a valid visit form, and confirm the visit appears in the pet's visit history on the owner's detail page.

**Acceptance Scenarios**:

1. **Given** the receptionist opens the new-visit form, **Then** the date field is pre-populated with tomorrow's date.
2. **Given** the receptionist submits a visit with a non-blank description, **Then** the visit is saved and the browser redirects to `/owners/{id}`.
3. **Given** the receptionist submits a visit with a blank description, **Then** the form is re-displayed with a validation error on the description field.
4. **Given** a visit has been saved, **When** the receptionist views the owner's detail page, **Then** the visit appears in the pet's visit history and cannot be deleted.

---

### Edge Cases

- What happens when an owner ID in the URL does not exist in the database? The system throws `IllegalArgumentException`; the request does not complete normally (BR-006).
- What happens when the form-submitted owner ID does not match the URL path ID on an edit? The submission is rejected with a field error on the `id` field (BR-005).
- What happens when a receptionist attempts to set the owner or pet `id` via a form field? The `id` and `*.id` fields are disallowed from web binding and are silently ignored (BR-004).
- What happens when a pet is added to an owner who already has that pet object in memory? The `addPet` guard (`pet.isNew()`) prevents duplicate addition of an already-persisted pet (BR-010).
- What happens when the last-name search returns a very large result set? Results are paginated; the receptionist navigates pages rather than receiving an unbounded list.
- What happens when a pet type reference list is empty? The new-pet form renders with no type options; submission without a type is rejected by validation (BR-008).
- What happens when a visit date is not provided? The system defaults to tomorrow's date; the receptionist may override it (BR-012).

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow a receptionist to register a new owner by providing first name, last name, address, city, and telephone number via a web form at `/owners/new`.
- **FR-002**: The system MUST reject owner registration or update when `address` is blank, `city` is blank, `telephone` is blank, or `telephone` does not consist of exactly 10 digits; the form MUST be re-displayed with field-level validation errors.
- **FR-003**: The system MUST allow a receptionist to search for owners by last name (prefix match) and display results in a paginated list; when exactly one result is found, the system MUST redirect directly to that owner's detail page.
- **FR-004**: The system MUST display an owner's personal details and their full list of pets (ordered alphabetically by pet name) on the owner detail page at `/owners/{id}`.
- **FR-005**: The system MUST allow a receptionist to edit an existing owner's details via a form at `/owners/{id}/edit`; the system MUST reject the submission if the owner ID embedded in the form body does not match the `{id}` path variable.
- **FR-006**: The system MUST prevent the `id` field and any nested `*.id` field from being set via web form binding on owner and pet forms.
- **FR-007**: The system MUST raise an error when an operation is attempted on an owner ID that does not exist in the database.
- **FR-008**: The system MUST allow a receptionist to add a new pet to an existing owner via a form at `/owners/{id}/pets/new`; the pet MUST have a non-blank name, a selected pet type from the reference list, and a non-null birth date.
- **FR-009**: The system MUST allow a receptionist to edit an existing pet's name, type, or birth date via a form at `/owners/{id}/pets/{petId}/edit`; the same validation rules as pet creation apply.
- **FR-010**: The system MUST allow a receptionist to schedule a new visit for a pet via a form at `/owners/{id}/pets/{petId}/visits/new`; the visit MUST have a non-blank description; the date field MUST default to tomorrow's date.
- **FR-011**: The system MUST append visit records to a pet's visit history and MUST NOT permit deletion of existing visit records.
- **FR-012**: All pet lifecycle operations (create, update, delete) MUST cascade automatically from the owning owner record.
- **FR-013**: Owner PII fields (name, address, telephone) MUST NOT appear in application logs at INFO level or below, in unmasked error responses rendered to the browser, or in externally exposed metrics or tracing spans.

### Key Entities

- **Owner**: A registered clinic customer identified by first name, last name, address, city, and a 10-digit telephone number. Owns zero or more pets. Sensitive record: name, address, and telephone are PII.
- **Pet**: An animal belonging to exactly one owner. Identified by name, birth date, and pet type. Accumulates an ordered list of visits over time.
- **PetType**: A named reference category for a pet (e.g., dog, cat). Required at pet registration; selected from a pre-populated reference list.
- **Visit**: An immutable veterinary appointment record associated with exactly one pet. Has a date (defaults to tomorrow) and a non-blank description. Records are append-only.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A receptionist can complete new-owner registration from form open to confirmation redirect without encountering an unhandled error.
- **SC-002**: A last-name search with a single matching result redirects the receptionist directly to the owner detail page without requiring an additional selection step.
- **SC-003**: All owner and pet form submissions with invalid data are rejected and the form is re-displayed with field-level error messages identifying each invalid field, with no partial data persisted.
- **SC-004**: The owner detail page displays pets in alphabetical order by name on every load, regardless of the order in which pets were added.
- **SC-005**: A new visit record appears in the pet's visit history immediately after the scheduling form is submitted successfully, and the record remains present on all subsequent views of the owner detail page.
- **SC-006**: No owner PII (name, address, telephone) appears in application log output at INFO level or below during any owner registration, search, edit, or display operation.
- **SC-007**: An attempt to access or modify an owner record using a non-existent owner ID results in a handled error response; the application does not enter an inconsistent state.

---

## Assumptions

- The pet type reference list is pre-populated in the database; this feature does not include management of pet type records.
- The application operates as a single-clinic system; multi-location or multi-tenant scenarios are out of scope.
- Authentication and authorisation of the receptionist role are handled outside this feature; all described endpoints are accessible to authenticated clinic staff.
- The H2 in-memory database is used for development and testing only; production deployments use MySQL or PostgreSQL as configured by the active Spring profile.
- Visit records are append-only by design; no delete or edit capability for visits is in scope.
- Owner PII handling rules (no logging at INFO or below, no unmasked display in error responses, no inclusion in metrics) apply to all code paths touching owner name, address, and telephone fields, as established by the project constitution.
- The paginated owner search uses last-name prefix matching; exact-match-only or full-text search is not in scope.
- The `id` field protection via `setDisallowedFields` applies to all owner and pet web forms; this is a security control, not a user-facing feature.