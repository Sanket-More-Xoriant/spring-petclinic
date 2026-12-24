**Generated-at**: 2026-12-24T07:39:18Z
**Baseline-commit**: unknown
# Feature Specification: Visits for Spring PetClinic

**Feature Branch**: `007-visits-spring-petclinic`

**Status**: Draft

**Input**: User description: "Visits for spring-petclinic"

---

## Business Rules

### BR-VISITS-001 — Description must not be blank

Rule:
A Visit's `description` field is annotated `@NotBlank`. Any form submission that leaves the description empty is rejected by Jakarta Bean Validation before the record is persisted.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `@NotBlank` on the `description` field

Status: Verified
---

### BR-VISITS-002 — Default visit date is tomorrow

Rule:
When a new Visit object is constructed, its `date` field is initialised to `LocalDate.now().plusDays(1)`. The form is therefore pre-populated with tomorrow's date, not today's.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
- Quoted evidence: `LocalDate.now().plusDays(1)` as the field initialiser for `date`

Status: Verified
---

### BR-VISITS-003 — Submitted date must be strictly in the future

Rule:
`VisitController.processNewVisitForm` rejects any submitted visit date that is today or in the past. The rejection uses error code `typeMismatch.visitDate`.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: date validation guard that rejects dates not strictly after today, error code `typeMismatch.visitDate`

Status: Verified
---

### BR-VISITS-004 — Minimum selectable date exposed to the view is tomorrow

Rule:
A `@ModelAttribute("minVisitDate")` method on `VisitController` computes `LocalDate.now().plusDays(1)` and places it in the model, allowing the Thymeleaf template to constrain the date picker so that past and same-day dates cannot be selected.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `@ModelAttribute("minVisitDate")` returning `LocalDate.now().plusDays(1)`

Status: Verified
---

### BR-VISITS-005 — Owner and Pet must exist before a visit can be created

Rule:
`VisitController` calls `owners.findById(ownerId)` and `owner.getPet(petId)`. If either lookup returns no result, an `IllegalArgumentException` is thrown and the visit creation is aborted.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `owners.findById(ownerId)` / `owner.getPet(petId)` with `IllegalArgumentException` on failure

Status: Verified
---

### BR-VISITS-006 — Client-side ID manipulation is blocked

Rule:
The `id` field and any nested `*.id` field are disallowed from web data binding in `VisitController`, preventing a browser from overriding Visit or Pet identifiers during form submission.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
- Quoted evidence: `id` and `*.id` listed in the `@InitBinder` disallowed fields

Status: Verified
---

### BR-VISITS-007 — Visit records are append-only

Rule:
The constitution states "Visit records MUST NOT be deleted once created; visit history MUST only be appended to." No delete endpoint or repository method for visits is present in the codebase.

Source:
- `.specify/memory/constitution.md` — "Visit records MUST NOT be deleted once created"
- `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java` — no delete mapping present
Status: Inferred

_Note: demoted from Verified — cited source was not quoted from the read context._
---

### BR-VISITS-008 — Visits are stored and retrieved via the owning Pet with cascade

Rule:
`Pet.visits` is declared as `@OneToMany` with `CascadeType.ALL` and `FetchType.EAGER`, joined on `pet_id`, and ordered `@OrderBy("date ASC")`. Persisting a Pet cascades to its visits; loading a Pet eagerly loads all its visits in ascending date order.

Source:
- `src/main/java/org/springframework/samples/petclinic/owner/Pet.java`
- Quoted evidence: `@OneToMany`, `CascadeType.ALL`, `FetchType.EAGER`, `@OrderBy("date ASC")`, `@JoinColumn(name = "pet_id")`

Status: Verified
---

## User Scenarios & Testing

### User Story 1 — Schedule a New Visit for a Pet (Priority: P1)

A clinic staff member navigates to a known owner's pet detail page and books a future veterinary appointment by supplying a date (defaulting to tomorrow) and a description of the reason for the visit. On successful submission the visit appears in the pet's visit history.

**Why this priority**: This is the sole write path for the Visits feature. All other stories depend on visits existing. Without it the feature delivers no value.

**Independent Test**: Navigate to `/owners/{ownerId}/pets/{petId}/visits/new`, submit a valid future date and a non-blank description, then verify the visit record appears on the owner's pet detail page.

**Acceptance Scenarios**:

1. **Given** a valid owner and pet exist, **When** staff opens the new-visit form, **Then** the date field is pre-populated with tomorrow's date and the minimum selectable date is also tomorrow.
2. **Given** the new-visit form is open, **When** staff submits a future date and a non-blank description, **Then** the visit is saved and the staff member is redirected to the owner detail page.
3. **Given** the new-visit form is open, **When** staff submits a blank description, **Then** the form is re-displayed with a validation error and no visit is persisted.
4. **Given** the new-visit form is open, **When** staff submits today's date or a past date, **Then** the form is re-displayed with an error (`typeMismatch.visitDate`) and no visit is persisted.
5. **Given** the new-visit form is open, **When** staff submits a valid future date and description, **Then** the visit is associated with the correct pet and owner, not any other record.

---

### User Story 2 — View Visit History for a Pet (Priority: P2)

A clinic staff member views the detail page for a pet and sees all previously recorded visits listed in chronological (ascending date) order.

**Why this priority**: Reviewing visit history is the primary read path and is essential for clinical continuity, but it requires at least one visit to exist (P1 must be exercised first).

**Independent Test**: Given a pet with two or more visits on different dates, load the pet detail view and confirm visits are listed in ascending date order.

**Acceptance Scenarios**:

1. **Given** a pet has multiple visit records on different dates, **When** the pet detail page is rendered, **Then** visits are displayed in ascending date order.
2. **Given** a pet has no visit records, **When** the pet detail page is rendered, **Then** the visit history section is empty (no error is shown).
3. **Given** a pet has one visit record, **When** the pet detail page is rendered, **Then** that single visit's date and description are visible.

---

### User Story 3 — Prevent Deletion or Modification of Existing Visits (Priority: P3)

The system enforces that once a visit record is created it cannot be deleted or edited. Clinic staff have no UI affordance to remove or alter a past visit.

**Why this priority**: This is a governance constraint (append-only history) rather than a user-initiated workflow. It is verified by the absence of delete/edit endpoints rather than by a positive user action.

**Independent Test**: Confirm that no delete or edit endpoint exists for visits and that no delete or edit control appears in the visit history UI.

**Acceptance Scenarios**:

1. **Given** a visit record exists, **When** a staff member views the pet detail page, **Then** no delete or edit control is rendered for that visit.
2. **Given** a visit record exists, **When** an HTTP DELETE or PUT request is sent directly to a visit URL, **Then** the server returns a 404 or 405 response and the record is unchanged.

---

### Edge Cases

- What happens when the owner ID in the URL does not correspond to any owner record? → `VisitController` throws `IllegalArgumentException`; the request does not reach the form or persistence layer.
- What happens when the pet ID in the URL does not belong to the resolved owner? → `owner.getPet(petId)` returns null; `VisitController` throws `IllegalArgumentException`.
- What happens when a client submits a form with a manually crafted `id` field in the POST body? → The `@InitBinder` disallowed-fields rule strips `id` and `*.id` from binding; the submitted value is silently ignored.
- What happens when the description contains only whitespace? → `@NotBlank` treats whitespace-only strings as blank and rejects the submission.
- What happens when two staff members submit a visit for the same pet simultaneously? → Each submission is processed independently; both visits are persisted as separate records (no uniqueness constraint on date+pet combination is present in the codebase).
- What happens when the date field is submitted in a format other than `yyyy-MM-dd`? → Spring Format's `@DateTimeFormat(pattern = "yyyy-MM-dd")` fails to parse the value; a binding error is added to `BindingResult` and the form is re-displayed.

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST allow clinic staff to create a new visit record for a specific pet belonging to a specific owner, capturing a future date and a non-blank description.
- **FR-002**: System MUST pre-populate the visit creation form with tomorrow's date as the default and MUST prevent selection or submission of today's date or any past date.
- **FR-003**: System MUST reject a visit submission whose description is blank or whitespace-only and MUST re-display the form with a descriptive validation error.
- **FR-004**: System MUST reject a visit submission whose date is today or in the past and MUST re-display the form with an error.
- **FR-005**: System MUST associate every new visit with the pet and owner identified by the URL path variables; if either cannot be resolved, the request MUST be aborted.
- **FR-006**: System MUST persist visit records so that they survive application restarts and are retrievable via the owning pet.
- **FR-007**: System MUST display all visit records for a given pet in ascending date order on the pet detail view.
- **FR-008**: System MUST NOT provide any mechanism (UI or API endpoint) to delete or modify an existing visit record.
- **FR-009**: System MUST disallow client-supplied values for the visit `id` or pet `id` fields during form submission.

### Key Entities

- **Visit**: A single veterinary appointment record. Attributes: `id` (system-assigned, not client-settable), `date` (future date in `yyyy-MM-dd` format), `description` (non-blank free text). Belongs to exactly one Pet.
- **Pet**: The animal receiving the visit. Owns the collection of its visits. Belongs to exactly one Owner.
- **Owner**: The registered guardian of the pet. Required context for locating the correct pet when creating or viewing visits.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: A staff member can open the new-visit form, enter a description, and submit a visit record in a single form interaction without navigating away from the owner/pet context.
- **SC-002**: Every visit record created for a pet is visible on the pet detail page in chronological order immediately after submission, with no manual refresh required beyond the post-redirect.
- **SC-003**: All validation errors (blank description, past or same-day date) are surfaced to the staff member on the same form page without data loss of other entered fields.
- **SC-004**: No visit record created through the application UI can be removed or altered through any UI path or standard HTTP request, preserving a complete and unmodified visit history.
- **SC-005**: The visit creation form is accessible only for pets that belong to a valid, existing owner; attempts to access the form for non-existent owners or pets result in an error response rather than a broken or empty form.

---

## Assumptions

- Clinic staff are the sole actors interacting with the visit creation and history views; no patient-facing (owner-facing) self-service booking interface is in scope.
- The date picker constraint (minimum date = tomorrow) is enforced both client-side (via the `minVisitDate` model attribute consumed by the Thymeleaf template) and server-side (via the controller validation guard); the server-side check is authoritative.
- Visit records are not assigned to a specific veterinarian at creation time; the current codebase captures only date and description.
- The visit history displayed on the pet detail page is the complete history; there is no pagination or filtering capability in the current implementation.
- All date handling uses the server's local date (`LocalDate.now()`); no timezone selection is offered to the user.
- The H2 in-memory database is used for development and testing only; production deployments use MySQL or PostgreSQL as configured by the active Spring profile.
- Internationalisation of all new user-facing strings (validation messages, form labels) is required per the project constitution; all strings must be externalised to i18n message property files.