**Generated-at**: 2026-12-24T07:39:47Z
**Baseline-commit**: unknown
# Feature Specification: Veterinarians Directory

**Feature Branch**: `008-veterinarians-spring-petclinic`

**Status**: Draft

**Input**: User description: "Veterinarians for spring-petclinic"

---

## Business Rules

### BR-VETERINARIANS-001 — Vet list is never null

Rule:
When the `Vets` wrapper object's internal list has not been populated, calling `getVetList()` initialises it to an empty `ArrayList` before returning, ensuring callers always receive a non-null list.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/Vets.java` — `getVetList()`
- Quoted evidence:
  ```java
  if (vets == null) {
      vets = new ArrayList<>();
  }
  return vets;
  ```

Status: Verified
---

### BR-VETERINARIANS-002 — Vets wrapper is XML-serialisable

Rule:
The `Vets` container class is annotated `@XmlRootElement` and its list accessor is annotated `@XmlElement`, making the veterinarian list serialisable as a valid XML document for consumption by `MarshallingView`.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/Vets.java` — class declaration and `getVetList()`
- Quoted evidence:
  ```java
  @XmlRootElement
  public class Vets {
      @XmlElement
      public List<Vet> getVetList() { ... }
  }
  ```

Status: Verified
---

### BR-VETERINARIANS-003 — Veterinarian specialty assignment is optional

Rule:
A `Vet` entity may have zero or many `Specialty` entries. No minimum cardinality is enforced on the `specialties` set.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/Vet.java` — `specialties` field (`@ManyToMany`, `Set<Specialty>`)
- Constitution: "Veterinarian specialty assignments are optional (zero or many per vet)."

Status: Inferred
---

### BR-VETERINARIANS-004 — Vet name fields are mandatory

Rule:
A `Vet` entity inherits `firstName` and `lastName` from `Person`, both constrained `@NotBlank`, so a vet record cannot be persisted without both name fields populated.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/Vet.java` — inherits from `Person` (`firstName`, `lastName` `@NotBlank`)

Status: Inferred
---

### BR-VETERINARIANS-005 — Vet lookups are cached under the "vets" cache

Rule:
Both `findAll()` overloads on `VetRepository` are annotated `@Cacheable("vets")`, so repeated calls to retrieve all veterinarians are served from the named cache rather than hitting the database each time.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java` — `findAll()` (both overloads)
- `src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java` — `JCacheManagerCustomizer` bean creating the `"vets"` cache

Status: Inferred
---

### BR-VETERINARIANS-006 — Cache statistics are enabled for the "vets" cache

Rule:
The `"vets"` JCache cache is initialised at application startup with `MutableConfiguration.setStatisticsEnabled(true)`, enabling JMX monitoring of cache hit/miss rates.

Source:
- `src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java` — `JCacheManagerCustomizer` bean

Status: Inferred
---

### BR-VETERINARIANS-007 — Vet repository reads are read-only transactions

Rule:
All `VetRepository` query methods are annotated `@Transactional(readOnly = true)`, preventing unintended write operations during veterinarian data retrieval.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java` — repository interface

Status: Inferred
---

## User Scenarios & Testing

### User Story 1 — Browse the Veterinarian Directory (Priority: P1)

A clinic visitor or staff member navigates to the Veterinarians page and sees a list of all vets employed at the clinic, together with each vet's name and any specialties they hold.

**Why this priority**: This is the primary read path for the entire module. Every other story depends on the directory being visible and correct. It is the only user-facing surface confirmed by the repository context.

**Independent Test**: Navigate to the veterinarians listing page. Verify that each vet's first name, last name, and specialties (or "none" when the set is empty) are displayed. This delivers the complete read-only directory with no other stories required.

**Acceptance Scenarios**:

1. **Given** the clinic has at least one vet record in the data store, **When** a user opens the veterinarians page, **Then** every vet's full name and their specialties are shown, one row per vet.
2. **Given** a vet has no specialties assigned, **When** the veterinarians page is displayed, **Then** that vet's specialty column shows a "none" or equivalent empty indicator rather than a blank or error.
3. **Given** the clinic has multiple vets, **When** the page loads, **Then** all vets are listed without omission.

---

### User Story 2 — Retrieve Veterinarian List as JSON (Priority: P2)

An API consumer (e.g., a mobile client or integration partner) requests the veterinarian list in JSON format and receives a structured response containing all vets and their specialties.

**Why this priority**: The repository context confirms a REST endpoint exists alongside the HTML view. JSON consumption is a secondary but confirmed delivery channel.

**Independent Test**: Issue an HTTP GET to the vets endpoint with `Accept: application/json`. Verify the response body contains a list of vet objects, each with name and specialties fields, and that the HTTP status is 200.

**Acceptance Scenarios**:

1. **Given** the vets endpoint is available, **When** a client requests the vet list with `Accept: application/json`, **Then** the response is HTTP 200 with a JSON body containing all vets and their specialties.
2. **Given** no vets exist in the data store, **When** the JSON endpoint is called, **Then** the response contains an empty list rather than an error or null.

---

### User Story 3 — Retrieve Veterinarian List as XML (Priority: P3)

An integration consumer requests the veterinarian list in XML format and receives a well-formed XML document rooted at `<vets>` containing all vet records.

**Why this priority**: XML serialisation via `MarshallingView` is explicitly modelled in `Vets.java` (BR-VETERINARIANS-002). It is a confirmed secondary content type, lower priority than the HTML and JSON paths.

**Independent Test**: Issue an HTTP GET to the vets endpoint with `Accept: application/xml`. Verify the response is a well-formed XML document with a `<vets>` root element and one `<vet>` child per vet record.

**Acceptance Scenarios**:

1. **Given** the vets endpoint is available, **When** a client requests the vet list with `Accept: application/xml`, **Then** the response is HTTP 200 with a well-formed XML document rooted at `<vets>`.
2. **Given** a vet has no specialties, **When** the XML response is returned, **Then** that vet's `<specialties>` element is present but empty rather than absent or malformed.

---

### User Story 4 — Paginated Veterinarian Listing (Priority: P4)

A staff member or administrator views the veterinarian list across multiple pages when the number of vets exceeds a single page.

**Why this priority**: `VetRepository` exposes a paginated `findAll(Pageable)` overload, confirming pagination is a supported retrieval mode. It is lower priority than the basic listing because the clinic data set is typically small.

**Independent Test**: Request the vets listing with a page size smaller than the total number of vets. Verify that only the expected subset of vets appears on each page and that navigation to subsequent pages returns the remaining records.

**Acceptance Scenarios**:

1. **Given** more vets exist than fit on one page, **When** the first page is requested, **Then** only the first page's worth of vets is returned along with pagination metadata.
2. **Given** a valid page number beyond the first, **When** that page is requested, **Then** the correct subset of vets is returned.
3. **Given** a page number beyond the last page, **When** that page is requested, **Then** an empty list is returned rather than an error.

---

### Edge Cases

- What happens when the `Vets` wrapper's internal list is `null` at serialisation time? — BR-VETERINARIANS-001 guarantees `getVetList()` initialises it to an empty `ArrayList`; the serialised output must be an empty list, not null or absent.
- What happens when a vet has zero specialties? — The specialty set is empty; the display and serialised forms must represent this explicitly (e.g., "none" in HTML, empty array in JSON, empty element in XML) rather than omitting the field.
- What happens when the `"vets"` cache is cold (first request after startup)? — The repository query executes against the database and the result is stored in the cache; subsequent requests are served from cache without a database round-trip.
- What happens when a vet's `firstName` or `lastName` is blank? — Bean Validation (`@NotBlank`) prevents persistence of such a record; the system must reject the record before it reaches the data store.
- What happens when the paginated endpoint receives a negative page number or zero page size? — The system must return a client error rather than an unhandled exception.

---

## Requirements

### Functional Requirements

- **FR-001**: The system MUST display a list of all veterinarians, showing each vet's full name (first and last) and their assigned specialties, on the veterinarians directory page.
- **FR-002**: The system MUST show an explicit "none" indicator for a vet who has no specialties, rather than leaving the field blank or absent.
- **FR-003**: The system MUST expose the veterinarian list via an HTTP endpoint that serves both HTML (for browser navigation) and JSON (for API consumers) based on the client's requested content type.
- **FR-004**: The system MUST expose the veterinarian list via the same HTTP endpoint in XML format, serialised as a well-formed document rooted at `<vets>`, when the client requests `application/xml`.
- **FR-005**: The system MUST support paginated retrieval of the veterinarian list, returning a bounded subset of vets per page together with sufficient metadata for the caller to request subsequent pages.
- **FR-006**: The system MUST serve repeated veterinarian list requests from a named cache (`"vets"`) so that the underlying data store is not queried on every request after the first.
- **FR-007**: The system MUST initialise the `"vets"` cache at application startup with statistics collection enabled, so that cache performance is observable via JMX monitoring.
- **FR-008**: The system MUST enforce that all veterinarian data retrieval operations are read-only, preventing any unintended modification of vet records during a listing operation.
- **FR-009**: The system MUST reject any attempt to persist a vet record that is missing a first name or last name.

### Key Entities

- **Vet**: Represents a single veterinarian employed at the clinic. Identified by a surrogate integer ID inherited from `BaseEntity`. Carries a first name and last name (both mandatory, non-blank) inherited from `Person`. Holds zero or many `Specialty` entries.
- **Specialty**: Represents a veterinary area of expertise (e.g., radiology, surgery, dentistry). Identified by a surrogate integer ID and a non-blank name. Associated with zero or many `Vet` entities.
- **Vets**: A transport wrapper holding a list of `Vet` objects. Used as the response body for both JSON and XML serialisation. The list is never null; it is initialised to empty when unpopulated.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: All veterinarians stored in the data store appear on the directory page without omission when the page is loaded.
- **SC-002**: A vet with no specialties is displayed with an explicit empty-specialty indicator on every request; no vet record ever shows a blank or missing specialty field without explanation.
- **SC-003**: After the first request warms the cache, subsequent requests for the veterinarian list do not trigger additional data store queries for the same data within the same application session.
- **SC-004**: The veterinarian list endpoint returns a valid, well-formed response for all three supported content types (HTML, JSON, XML) without error.
- **SC-005**: Paginated requests return exactly the number of records specified by the page size, and navigating through all pages yields every vet record exactly once with no duplicates or omissions.
- **SC-006**: Any attempt to create a vet record with a blank first or last name is rejected before the record reaches the data store, and the user receives a clear indication of the validation failure.

---

## Assumptions

- The veterinarian directory is read-only from the perspective of this feature; adding, editing, or removing vet records is handled by a separate administrative capability and is not in scope here.
- The single clinic model described in the constitution applies; there is no multi-location filtering of the vet list.
- The `"vets"` cache is scoped to the application instance; distributed cache invalidation across multiple instances is out of scope.
- Specialty reference data (the set of valid specialty names) is pre-populated in the data store and is not managed through this feature.
- The paginated endpoint uses the same `"vets"` cache as the non-paginated endpoint; cache key design for paginated results is an implementation concern and does not alter the user-facing behaviour described here.
- Performance targets (e.g., maximum acceptable page load time) are not specified in the repository context and are therefore not included as success criteria; standard web application responsiveness is assumed.
- The HTML view is rendered server-side via Thymeleaf, consistent with the constitution's modular monolith principle; no client-side rendering framework is introduced.