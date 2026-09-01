# Feature Specification: Owners for Spring Petclinic

**Feature Branch**: `001-owners-spring-petclinic`

**Created**: 2024-07-30

**Status**: Draft

**Input**: User description: "owners for spring-petclinic"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Validate and Format Owner Telephone Number (Priority: P1)

Given a user is adding or editing an owner, When they enter a telephone number, Then the system must ensure the telephone number contains only numeric characters and is between 10 and 15 digits. If the input violates these constraints, a clear inline validation error message should be displayed, and form submission should be blocked until the telephone number is valid.

**Why this priority**: This directly addresses critical business rules (BR-007, BR-008) and functional requirements (FR-001, FR-002, FR-003, FR-004) related to data integrity and user experience for a core entity.

**Independent Test**: Can be fully tested by attempting to add/edit an owner with various valid and invalid telephone number formats, verifying error messages and submission blocking.

**Acceptance Scenarios**:

1. **Given** the owner creation/edit form is displayed, **When** a user enters "1234567890" in the telephone field and attempts to submit, **Then** the form is submitted successfully.
2. **Given** the owner creation/edit form is displayed, **When** a user enters "123-456-7890" in the telephone field and attempts to submit, **Then** an inline validation error for "telephone" is displayed, and the form is not submitted.
3. **Given** the owner creation/edit form is displayed, **When** a user enters "12345" in the telephone field and attempts to submit, **Then** an inline validation error for "telephone" is displayed, and the form is not submitted.
4. **Given** the owner creation/edit form is displayed, **When** a user enters "1234567890123456" in the telephone field and attempts to submit, **Then** an inline validation error for "telephone" is displayed, and the form is not submitted.
5. **Given** the owner creation/edit form is displayed, **When** a user enters "abcdefghij" in the telephone field and attempts to submit, **Then** an inline validation error for "telephone" is displayed, and the form is not submitted.

---

### User Story 2 - Reject Future Birth Dates When Adding or Editing a Pet (Priority: P2)

Given a user is adding or editing a pet, When a birth date in the future is submitted, Then a field-level validation error for "birthDate" is displayed, and the form is not submitted.

**Why this priority**: This addresses a specific business rule (BR-004) and ensures data accuracy for pet records.

**Independent Test**: Can be fully tested by attempting to add/edit a pet with a future birth date and verifying the validation error.

**Acceptance Scenarios**:

1. **Given** the pet creation/edit form is displayed, **When** a user enters a birth date in the future and attempts to submit, **Then** a field-level validation error for "birthDate" is displayed, and the form is not submitted.
2. **Given** the pet creation/edit form is displayed, **When** a user enters a valid past birth date and attempts to submit, **Then** the form is submitted successfully.

---

### User Story 3 - Search Owners by Phone Number or Partial Last Name (Priority: P2)

Given a user is on the "Find Owners" screen, When they enter a phone number or a partial last name into the search field and submit, Then the search results are paginated with 5 records per page, displaying matching owners.

**Why this priority**: This enhances the usability of the owner search functionality, allowing for more flexible and efficient owner discovery.

**Independent Test**: Can be fully tested by searching with various valid phone numbers and partial last names, verifying the pagination and accuracy of results.

**Acceptance Scenarios**:

1. **Given** the "Find Owners" screen is displayed, **When** a user enters a valid phone number (e.g., "1234567890") and submits, **Then** a paginated list of owners matching that phone number is displayed, with 5 results per page.
2. **Given** the "Find Owners" screen is displayed, **When** a user enters a partial last name (e.g., "Smith") and submits, **Then** a paginated list of owners matching that partial last name is displayed, with 5 results per page.
3. **Given** the "Find Owners" screen is displayed, **When** a user enters a search term that yields more than 5 results, **Then** pagination controls are displayed, allowing navigation through the results.

---

### User Story 4 - Display Total Visit Count Badge on Pet List in Owner Profile (Priority: P3)

Given an owner has multiple pets, When the owner's details page is viewed, Then each pet listed displays a badge indicating its total number of visits, showing "N visit(s)" or "No visits".

**Why this priority**: This provides a quick visual summary of a pet's history, improving the owner profile's information density and user experience.

**Independent Test**: Can be fully tested by viewing an owner's profile with pets that have varying numbers of visits (including zero) and verifying the presence and accuracy of the visit count badges.

**Acceptance Scenarios**:

1. **Given** an owner has a pet with 3 visits, **When** the owner's details page is viewed, **Then** the pet's entry in the list displays a badge showing "3 visit(s)".
2. **Given** an owner has a pet with 0 visits, **When** the owner's details page is viewed, **Then** the pet's entry in the list displays a badge showing "No visits".
3. **Given** an owner has multiple pets with different visit counts, **When** the owner's details page is viewed, **Then** each pet's entry accurately displays its respective visit count badge.

---

### Edge Cases

- **Blank First Name**: Owner creation/update with a blank first name → validation error.
- **Blank Last Name**: Owner creation/update with a blank last name → validation error.
- **Invalid Email Format**: Owner creation/update with an invalid email format → validation error.
- **Invalid Phone Number Characters**: Owner creation/update with invalid characters in the phone number → validation error.
- **Phone Number Too Short**: Owner creation/update with a phone number that is too short → validation error.
- **Future Visit Date**: Visit creation/update with a visit date in the future → validation error `typeMismatch.visitDate` is rejected.
- **Duplicate Pet Name for Same Owner**: Attempting to add a pet with a name that already exists for the same owner → `DataIntegrityViolationException` caught and a "duplicate" error is added to the pet's name field.
- **Missing Owner ID**: Attempting to load a visit for a non-existent owner ID → `IllegalArgumentException` is thrown with a message indicating the owner was not found.
- **Missing Pet ID**: Attempting to edit a non-existent pet ID → behavior not explicitly defined for error handling in provided snippets.
- **Invalid Visit Date**: Visit creation/update with a visit date that is not in the future (i.e., today or in the past) → validation error `typeMismatch.visitDate` is rejected.
- **Blank Address**: Owner creation/update with a blank address → validation error.
- **Blank Telephone**: Owner creation/update with a blank telephone number → validation error.
- **Missing Pet Type**: Pet creation with a missing pet type → validation error `required` is added to the pet's type field.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST only accept numeric characters in the telephone field for owners.
- **FR-002**: System MUST ensure the owner's telephone number is between 10 and 15 digits.
- **FR-003**: System SHOULD display a clear validation error message inline when the owner's telephone number constraint is violated.
- **FR-004**: System SHOULD block form submission until the owner's telephone number is valid.
- **FR-005**: System MUST NOT affect existing valid telephone entries in the database.
- **FR-006**: System MUST reject pet creation/update if a future birth date is provided.
- **FR-007**: System MUST display a validation error for "birthDate" when a future date is submitted for a pet.
- **FR-008**: System MUST allow searching for owners by phone number.
- **FR-009**: System MUST allow searching for owners by partial last name.
- **FR-010**: Owner search results MUST be paginated with 5 records per page.
- **FR-011**: System MUST display a visit count badge for each pet on the owner's details page.
- **FR-012**: The visit count badge MUST display "N visit(s)" or "No visits".
- **FR-013**: System MUST validate that owner first names are not blank.
- **FR-014**: System MUST validate that owner last names are not blank.
- **FR-015**: System MUST validate that pet names are not blank.
- **FR-016**: System MUST prevent adding a pet with a name that already exists for the same owner.
- **FR-017**: System MUST handle attempts to load visits for non-existent owner IDs by throwing an `IllegalArgumentException`.
- **FR-018**: System MUST validate that owner addresses are not blank.
- **FR-019**: System MUST validate that owner telephone numbers are not blank.
- **FR-020**: System MUST validate that pet types are not missing during pet creation.

### Key Entities *(include if feature involves data)*

- **Owner**: Represents a pet owner. Key attributes include first name, last name, address, city, telephone, and associated pets.
- **Pet**: Represents a pet belonging to an owner. Key attributes include name, birth date, type, and owner.
- **PetType**: Represents the type of a pet (e.g., Cat, Dog).
- **Visit**: Represents a visit to the clinic for a pet. Key attributes include visit date and description.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of owner telephone number entries are validated to be numeric and between 10-15 digits upon submission.
- **SC-002**: 100% of pet birth date entries are validated to be in the past upon submission.
- **SC-003**: Owner search results for phone number and partial last name queries are displayed with 5 records per page, and accuracy is verified through test cases.
- **SC-004**: 100% of pets displayed on the owner details page correctly show their visit count badge.
- **SC-005**: All mandatory fields for Owner and Pet creation/update (first name, last name, address, telephone, pet name, pet type) are validated, and submission is blocked on violation.
- **SC-006**: Support tickets related to invalid owner telephone numbers or future pet birth dates are reduced by 90%.

## Assumptions

- Users have stable internet connectivity.
- The existing `OwnerRepository`, `PetRepository`, `PetTypeRepository`, and `VisitRepository` are available and functional for data access.
- The `org.springframework.samples.petclinic.model` package, providing `NamedEntity` and `Person` base classes, is accessible.
- The `org.springframework.samples.petclinic.system` package, including `CacheConfiguration`, is available for potential caching mechanisms.
- The `org.springframework.samples.petclinic.vet` package, specifically `Specialty`, is available, though not directly used by the owner module's core functionality.
- The `PetController` and `VisitController` will correctly interact with the owner module's data and services.
- The `WelcomeController` and `CrashController` may interact with owner data, but their specific interactions are out of scope for this feature.
- The `spring-petclinic` project structure and build system are in place.
- The validation annotations (`@NotBlank`, `@Pattern`, `@DateTimeFormat`) are correctly configured and applied.
- The `DataIntegrityViolationException` is handled appropriately by the framework or application logic when duplicate pet names are encountered.
- The `IllegalArgumentException` is handled appropriately by the framework or application logic when non-existent owner IDs are referenced.
- The `typeMismatch.visitDate` error code is correctly mapped for visit date validation.
- The `required` error code is correctly mapped for missing pet type validation.
- The default behavior for handling missing pet IDs during edit operations will be to either prevent the operation or provide a clear error message.
- The default behavior for handling invalid email formats will be to display a validation error.
- The default behavior for handling blank addresses and telephone numbers will be to display a validation error.