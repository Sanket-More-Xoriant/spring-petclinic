# Feature Specification: Pet Management

**Feature Branch**: `003-pets-spring-petclinic`

**Created**: 2024-07-30

**Status**: Draft

**Input**: User description: "pets for spring-petclinic"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Add and Edit Pet Information (Priority: P1)

As a clinic staff member, I want to be able to add new pets and edit existing pet details, so that I can maintain accurate records for all animals in our care.

**Why this priority**: This is a core functionality for managing pets within the clinic.

**Independent Test**: Can be fully tested by navigating to the add/edit pet forms, entering valid data, and verifying the pet is saved correctly.

**Acceptance Scenarios**:

1. **Given** I am on the "Add New Pet" form, **When** I enter a valid pet name, select a pet type, and enter a birth date that is not in the future, **Then** the pet is successfully added to the system and displayed on the owner's profile.
2. **Given** I am on the "Edit Pet" form for an existing pet, **When** I modify the pet's name, select a different pet type, or update the birth date (not in the future), **Then** the pet's information is updated successfully.
3. **Given** I am on the "Add New Pet" or "Edit Pet" form, **When** I enter a birth date in the future, **Then** a field-level validation error "already exists" is displayed for the name field, and the form is re-displayed with the error.

---

### User Story 2 - Prevent Duplicate Pet Names for the Same Owner (Priority: P1)

As a clinic staff member, I want to prevent adding a new pet with a name that already exists for the same owner, to avoid confusion and maintain data integrity.

**Why this priority**: Duplicate names for the same owner can lead to significant confusion and errors in record-keeping.

**Independent Test**: Can be tested by attempting to add a second pet with the same name to an owner who already has a pet with that name.

**Acceptance Scenarios**:

1. **Given** an owner already has a pet named "Buddy", **When** I attempt to add a new pet for the same owner and enter "buddy" (case-insensitive) as the name, **Then** a `DataIntegrityViolationException` is thrown, and the error message "duplicate" is added to the "name" field, preventing the pet from being saved.

---

### User Story 3 - Display Calculated Pet Age (Priority: P2)

As a clinic staff member, I want to see the calculated age of a pet displayed on the owner's profile page, so that I can quickly understand the pet's life stage.

**Why this priority**: Age is a crucial piece of information for veterinary care and client communication.

**Independent Test**: Can be tested by adding a pet with a known birth date and verifying the calculated age displayed on the owner's profile.

**Acceptance Scenarios**:

1. **Given** a pet has a recorded date of birth, **When** the owner's profile page is rendered, **Then** the pet's age is displayed in years and months next to its date of birth.

---

### User Story 4 - Validate Visit Treatment Tag 'Surgery' (Priority: P3)

As a clinic staff member, I want the system to automatically set the visit status to 'Completed' only after a vet check-out is recorded when the treatment tag is 'Surgery', to ensure proper workflow for surgical procedures.

**Why this priority**: Ensures critical surgical visit workflows are managed correctly.

**Independent Test**: Can be tested by creating a visit with 'Surgery' tag and verifying status changes only after check-out.

**Acceptance Scenarios**:

1. **Given** a visit is created with the treatment tag 'Surgery', **When** a vet check-out is recorded for that visit, **Then** the visit status is automatically set to 'Completed'.
2. **Given** a visit is created with the treatment tag 'Surgery', **When** a vet check-out is **not** yet recorded, **Then** the visit status remains in its current state (e.g., 'Pending').

---

### User Story 5 - Validate Diagnosis Code Format (Priority: P3)

As a clinic staff member, I want the system to validate that any provided diagnosis code matches the pattern of one letter followed by 2-4 digits, to ensure standardized and accurate diagnostic recording.

**Why this priority**: Standardizes diagnostic codes for better data analysis and consistency.

**Independent Test**: Can be tested by attempting to enter valid and invalid diagnosis codes.

**Acceptance Scenarios**:

1. **Given** I am entering a diagnosis code, **When** I enter a code that matches the pattern (e.g., "A123"), **Then** the code is accepted.
2. **Given** I am entering a diagnosis code, **When** I enter a code that does not match the pattern (e.g., "123A", "AB12345"), **Then** a validation error is displayed, and the code is not saved.

---

### Edge Cases

- **Blank Pet Name**: Pet name is blank → system rejects with "required" validation error.
- **Missing Pet Type**: Pet type is not provided for a new pet → system rejects with "required" validation error.
- **Missing Pet Birth Date**: Pet birth date is not provided → system rejects with "required" validation error.
- **Future Pet Birth Date**: Pet birth date is a future date → system rejects with validation error.
- **Future Visit Date**: Visit date is a future date → system rejects with "typeMismatch.visitDate" error.
- **Blank Owner First Name**: Owner first name is blank → system rejects with "required" validation error.
- **Blank Owner Last Name**: Owner last name is blank → system rejects with "required" validation error.
- **Invalid Owner Name Characters**: Owner name contains invalid/special characters → system rejects with validation error.
- **Invalid Email Format**: Owner email address does not follow a valid format → system rejects with validation error.
- **Invalid Phone Number**: Owner phone number contains invalid characters or is an inappropriate length → system rejects with validation error.
- **Non-existent Owner ID**: A visit is submitted for a non-existent owner ID → system throws `IllegalArgumentException` with message "Owner not found with id: [ID]. Please ensure the ID is correct and the owner exists in the database."

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST only accept numeric characters in the telephone field.
- **FR-002**: System MUST ensure the telephone number is between 10 and 15 digits.
- **FR-003**: System SHOULD display a clear validation error message inline when the telephone number constraint is violated.
- **FR-004**: System SHOULD block form submission until the telephone number is valid.
- **FR-005**: System SHOULD not affect existing valid telephone entries in the database.
- **FR-006**: System MUST accept a pet name that is not blank.
- **FR-007**: System MUST accept a pet type selection.
- **FR-008**: System MUST accept a pet birth date that is not blank and not in the future.
- **FR-009**: System MUST prevent duplicate pet names for the same owner (case-insensitive).
- **FR-010**: System MUST calculate and display the pet's age in years and months on the owner profile page.
- **FR-011**: System MUST automatically set visit status to 'Completed' when a 'Surgery' treatment tag is used and vet check-out is recorded.
- **FR-012**: System MUST validate diagnosis codes to match the pattern: one letter followed by 2-4 digits.
- **FR-013**: System MUST validate owner first name is not blank.
- **FR-014**: System MUST validate owner last name is not blank.
- **FR-015**: System MUST validate owner email address format.
- **FR-016**: System MUST reject visits submitted for a non-existent owner ID with an appropriate error message.

### Key Entities *(include if feature involves data)*

- **Pet**: Represents an animal in the clinic. Attributes include name (String), birthDate (LocalDate), and type (PetType). Has a relationship with PetType (ManyToOne) and Visits (OneToMany).
- **PetType**: Represents categories of pets (e.g., Cat, Dog). Attributes include name (String).
- **Visit**: Represents a medical visit for a pet. Attributes include date (LocalDate) and description (String).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can successfully add or edit pet information in under 1 minute per pet.
- **SC-002**: Duplicate pet names for the same owner are prevented 100% of the time.
- **SC-003**: Pet age is displayed accurately on owner profiles for 99% of pets with valid birth dates.
- **SC-004**: Support tickets related to incorrect pet data entry are reduced by 30%.
- **SC-005**: The system correctly enforces telephone number validation rules for 100% of new entries.

## Assumptions

- Users interacting with the pet management system are clinic staff with appropriate permissions.
- The system has access to a valid list of `PetType` options.
- The `LocalDate` and `DateTimeFormat` are correctly handled by the underlying framework.
- The `DataIntegrityViolationException` is the standard exception for duplicate data entries.
- The `IllegalArgumentException` is the standard exception for invalid owner IDs.
- The project has a mechanism for generating unique identifiers for new entities.
- The `spring-petclinic` project's existing architecture and base entities (like `NamedEntity`, `BaseEntity`, `Person`) will be leveraged.