# Feature Specification: Owner Management Enhancements

**Feature Branch**: `005-owners-spring-petclinic`

**Created**: 2026-09-09

**Status**: Draft

**Input**: User description: "owners for spring-petclinic"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Enhance Owner Telephone Validation (Priority: P1)

Implement robust validation for the owner's telephone number to ensure data integrity and user experience.

**Why this priority**: The telephone number is a critical contact point for owners, and ensuring its accuracy and format is essential for effective communication and business operations. Existing business rules and requirements highlight the importance of this field.

**Independent Test**: Can be fully tested by attempting to create and update owner records with various valid and invalid telephone number formats and lengths, verifying that the system correctly accepts valid entries and rejects invalid ones with clear feedback.

**Acceptance Scenarios**:

1.  **Given** a new owner is being created, **When** a telephone number with exactly 10 digits is entered, **Then** the owner can be successfully saved.
2.  **Given** a new owner is being created, **When** a telephone number with 15 digits is entered, **Then** the owner can be successfully saved.
3.  **Given** a new owner is being created, **When** a telephone number with fewer than 10 digits is entered, **Then** an inline validation error message is displayed indicating the minimum length requirement, and the form submission is blocked.
4.  **Given** a new owner is being created, **When** a telephone number with more than 15 digits is entered, **Then** an inline validation error message is displayed indicating the maximum length requirement, and the form submission is blocked.
5.  **Given** a new owner is being created, **When** a telephone number containing non-numeric characters (e.g., letters, symbols) is entered, **Then** an inline validation error message is displayed indicating that only numeric characters are allowed, and the form submission is blocked.
6.  **Given** an existing owner's record is being updated, **When** their telephone number is changed to a valid 10-15 digit numeric string, **Then** the owner record is successfully updated.
7.  **Given** an existing owner's record is being updated, **When** their telephone number is changed to an invalid format (e.g., too short, contains letters), **Then** an inline validation error message is displayed, and the update is blocked.
8.  **Given** an owner record exists with a valid telephone number, **When** the owner is searched for by telephone number, **Then** the owner record is found and displayed.
9.  **Given** an owner record exists with a valid telephone number, **When** the owner is searched for by last name, **Then** the owner record is found and displayed, and the telephone number remains unchanged.

### User Story 2 - Display Visit Count Badge on Pet List (Priority: P2)

Enhance the owner details page to display the total number of visits for each pet in a clear badge.

**Why this priority**: This feature provides immediate visibility into a pet's history, aiding owners and clinic staff in understanding the pet's engagement with the clinic. It improves the user experience by providing at-a-glance information.

**Independent Test**: Can be tested by navigating to an owner's profile with pets that have varying numbers of visits (including zero), verifying that the correct badge count is displayed for each pet.

**Acceptance Scenarios**:

1.  **Given** an owner has multiple pets, and some pets have visits while others do not, **When** the owner's details page is viewed, **Then** each pet in the list displays a badge indicating its total visit count (e.g., "3 visit(s)", "1 visit", "No visits").
2.  **Given** an owner has a pet with no recorded visits, **When** the owner's details page is viewed, **Then** the pet's row displays "No visits".
3.  **Given** an owner has a pet with exactly one visit, **When** the owner's details page is viewed, **Then** the pet's row displays "1 visit".
4.  **Given** an owner has a pet with multiple visits, **When** the owner's details page is viewed, **Then** the pet's row displays "N visit(s)" where N is the correct count.

### User Story 3 - Make Pet Type Read-Only After First Save (Priority: P3)

Prevent modification of a pet's type once it has been initially saved to maintain data consistency.

**Why this priority**: Changing a pet's type after it has been established could lead to data inconsistencies, especially if historical records are linked to the original type. This ensures the integrity of pet classification.

**Independent Test**: Can be tested by creating a new pet, saving it, then attempting to edit the pet and verifying that the pet type field is disabled.

**Acceptance Scenarios**:

1.  **Given** a new pet is being created, **When** the "Edit Pet" form is accessed, **Then** the pet type field is editable.
2.  **Given** a pet record has been previously saved, **When** the "Edit Pet" form is accessed, **Then** the pet type field is displayed but disabled (read-only).
3.  **Given** a pet record has been previously saved, **When** the "Edit Pet" form is accessed, **Then** the user cannot change the value of the pet type field.

### Edge Cases

- What happens when an owner has a very large number of pets? (Consider UI rendering and performance)
- How does the system handle concurrent updates to the same owner's telephone number?
- What is the expected behavior if a pet has an extremely high number of visits?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST accept only numeric characters in the telephone field for owners.
- **FR-002**: System MUST enforce a telephone number length between 10 and 15 digits for owners.
- **FR-003**: System SHOULD display a clear validation error message inline when the owner's telephone number constraint is violated.
- **FR-004**: System SHOULD block form submission for owner creation/update until the telephone number is valid.
- **FR-005**: System MUST NOT affect existing valid telephone entries in the database when new validation rules are applied.
- **FR-006**: System MUST display a badge indicating the total number of visits for each pet on the owner details page.
- **FR-007**: The pet type field MUST be displayed but disabled (read-only) when editing an existing pet record.
- **FR-008**: System MUST allow modification of the pet type field when creating a new pet record.
- **FR-009**: System MUST paginate owner search results at 5 records per page.
- **FR-010**: System MUST navigate directly to an owner's details page if a search by last name or telephone number returns exactly one owner.
- **FR-0011**: System MUST display a 'not found' message on the search form if a search for owners by last name or telephone number returns no results.
- **FR-0012**: If both last name and telephone are provided in an owner search, the telephone number search MUST take precedence.
- **FR-0013**: A telephone search that matches no owners MUST show a not-found message on the telephone field.

### Key Entities *(include if feature involves data)*

- **Owner**: Represents a pet owner, including contact information (address, city, telephone) and a list of associated pets.
- **Pet**: Represents an animal owned by a person, including its name, birth date, type, and a history of visits.
- **Visit**: Represents a single interaction between a pet and the clinic, including the date and a description.
- **PetType**: Represents the classification of a pet (e.g., dog, cat).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of new owner records created with a telephone number will have a valid 10-15 digit numeric telephone number.
- **SC-002**: Users will receive immediate inline feedback for invalid telephone number entries, reducing submission errors by 95%.
- **SC-003**: The owner details page will load within 2 seconds, displaying accurate visit counts for all pets.
- **SC-004**: The pet type field will be correctly disabled for 100% of existing pet records upon editing.
- **SC-005**: Owner search results will be paginated correctly, displaying exactly 5 owners per page.
- **SC-006**: Search for owners by telephone number or last name will correctly identify and display single matching records directly, or display a "not found" message for zero matches, in under 1 second.

## Assumptions

- Users have stable internet connectivity when interacting with the application.
- The existing database schema for owners, pets, and visits is stable and will not undergo significant changes that would impact these enhancements.
- The primary focus is on the web interface for owner and pet management. Mobile-specific optimizations are out of scope for this iteration.
- The "owner telephone" field is intended for a single contact number.
- The definition of "visit" is consistent with existing data and business logic.
- The "PetType" is a fundamental characteristic of a pet and should not be changed after initial creation to maintain data integrity.