# Feature Specification: Visits for Spring Petclinic

**Feature Branch**: `007-visits-spring-petclinic`

**Created**: 2026-09-09

**Status**: Draft

**Input**: User description: "visits for spring-petclinic"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Add a new visit for a pet (Priority: P1)

As a clinic staff member, I want to be able to add a new visit record for a pet, so that I can track their medical history.

**Why this priority**: This is a core functionality for managing pet health records.

**Independent Test**: Can be fully tested by navigating to a pet's profile, initiating the "Add Visit" action, filling in the required details, and saving. This delivers the fundamental ability to record a visit.

**Acceptance Scenarios**:

1. **Given** I am logged in as a clinic staff member and viewing a specific pet's profile, **When** I click the "Add Visit" button, **Then** I am presented with a form to enter visit details (date, description).
2. **Given** I am on the "Add Visit" form for a pet, **When** I enter a valid date and description and click "Save", **Then** the new visit is recorded and associated with the pet, and I am redirected to the pet's detail page showing the new visit.
3. **Given** I am on the "Add Visit" form for a pet, **When** I leave the description blank, **Then** an error message is displayed indicating the description is required, and the visit is not saved.

---

### User Story 2 - View a pet's visit history (Priority: P1)

As a clinic staff member, I want to view the complete visit history for a pet, so that I can understand their past medical treatments and conditions.

**Why this priority**: Essential for providing informed care and making treatment decisions.

**Independent Test**: Can be fully tested by navigating to a pet's profile and verifying that all previously added visits are displayed in a clear, chronological order. This delivers the ability to review a pet's medical past.

**Acceptance Scenarios**:

1. **Given** a pet has multiple recorded visits, **When** I view the pet's profile, **Then** all visits are displayed in a list, ordered by date (most recent first).
2. **Given** a pet has no recorded visits, **When** I view the pet's profile, **Then** a message indicating "No visits" is displayed.
3. **Given** a pet has recorded visits, **When** I view the pet's profile, **Then** each visit record displays the date and description.

---

### User Story 3 - Display visit count on owner detail page (Priority: P2)

As a clinic staff member, I want to see the total number of visits for each pet displayed on the owner's detail page, so that I can quickly gauge the pet's medical activity.

**Why this priority**: Provides a useful summary at the owner level, aiding in quick assessment.

**Independent Test**: Can be fully tested by navigating to an owner's detail page and verifying that each of their pets has a visit count displayed next to their name. This delivers a summary view of pet activity.

**Acceptance Scenarios**:

1. **Given** an owner has multiple pets, and some pets have visits while others do not, **When** I view the owner's detail page, **Then** each pet's name is followed by a badge showing their total visit count (e.g., "Buddy - 3 visit(s)").
2. **Given** a pet has zero recorded visits, **When** I view the owner's detail page, **Then** the pet's name is followed by the text "No visits".

---

### User Story 4 - Assign a veterinarian to a visit (Priority: P2)

As a clinic staff member, when creating a new visit, I want to be able to assign a specific veterinarian to that visit, so that the visit record accurately reflects who provided the care.

**Why this priority**: Important for accountability and tracking veterinarian workload.

**Independent Test**: Can be fully tested by creating a new visit and selecting a veterinarian from a dropdown list. This delivers the ability to link a visit to a specific vet.

**Acceptance Scenarios**:

1. **Given** I am creating a new visit for a pet, **When** I select a veterinarian from the available list, **Then** the selected veterinarian's name is associated with the visit upon saving.
2. **Given** a visit has an assigned veterinarian, **When** I view the visit details or the pet's visit history, **Then** the assigned veterinarian's name is displayed.

---

### User Story 5 - Save a visit without assigning a veterinarian (Priority: P3)

As a clinic staff member, when creating a new visit, I want the option to save the visit without assigning a veterinarian, so that I can record visits even if a vet isn't immediately assigned or if it's a general administrative task.

**Why this priority**: Provides flexibility in data entry.

**Independent Test**: Can be fully tested by creating a new visit and choosing not to select a veterinarian. This delivers the ability to record visits without a specific vet assignment.

**Acceptance Scenarios**:

1. **Given** I am creating a new visit for a pet, **When** I choose not to select a veterinarian from the list and save the visit, **Then** the visit is saved and displayed as 'Unassigned' in the visit history.

---

### Edge Cases

- What happens when a pet is deleted after visits have been recorded for it? (Assumption: Visits will be orphaned or cascade-deleted based on database configuration, but the UI should handle this gracefully by not showing visits for non-existent pets).
- How does the system handle concurrent edits to the same pet's visit history? (Assumption: Standard optimistic locking or database-level concurrency controls will prevent data corruption).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST display the count of visits for each pet on the owner detail page.
- **FR-002**: System MUST display the badge as "N visit(s)" where N is the total number of visits for that pet.
- **FR-003**: System SHOULD display "No visits" if a pet has zero recorded visits.
- **FR-004**: System MUST reflect all historical visits in the count, not just upcoming ones.
- **FR-005**: System MUST load visit counts in a single query per owner to avoid N+1 query issues.
- **FR-006**: System MUST allow clinic staff to add a new visit for a pet, including a date and description.
- **FR-007**: System MUST allow clinic staff to view the complete visit history for a pet.
- **FR-008**: System MUST allow clinic staff to assign a veterinarian to a visit.
- **FR-009**: System MUST display 'Unassigned' for visits where no veterinarian has been assigned.

### Key Entities *(include if feature involves data)*

- **Visit**: Represents a single veterinary visit for a pet. Key attributes include date and description. It is associated with a Pet and optionally a Veterinarian.
- **Pet**: Represents an animal receiving veterinary care. It has a birth date and type, and is associated with an Owner. It has a collection of Visits.
- **Owner**: Represents the owner of a pet. Key attributes include address, city, and telephone. It has a collection of Pets.
- **Vet**: Represents a veterinarian. (Implicitly required for assignment, though not explicitly detailed in the provided context for this feature).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The visit count displayed on the owner detail page is accurate for 100% of pets.
- **SC-002**: Users can add a new visit for any pet in under 1 minute.
- **SC-003**: The visit history for any pet loads completely within 2 seconds.
- **SC-004**: The visit count query on the owner detail page executes in a single database query per owner.
- **SC-005**: 95% of clinic staff can successfully add a visit without errors.

## Assumptions

- Users have stable internet connectivity.
- The system will reuse the existing `Vet` entity and its associated data for veterinarian assignments.
- Data retention policies for visits are handled at the database level and are not a concern for this feature's scope.
- The primary users for adding and viewing visits are clinic staff members.
- The existing `Owner`, `Pet`, and `Visit` entities are correctly implemented and available for use.