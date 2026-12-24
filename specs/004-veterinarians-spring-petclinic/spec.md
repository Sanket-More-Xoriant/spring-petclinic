**Generated-at**: 2026-12-24T07:31:20Z
**Baseline-commit**: unknown
# Feature Specification: Veterinarians Directory

**Feature Branch**: `004-veterinarians-spring-petclinic`

**Status**: Draft

**Input**: User description: "Veterinarians for spring-petclinic"

---

## Business Rules

### BR-VETERINARIANS-001 — Vet list is never null

Rule:
When the `Vets` container object's internal list has not been initialised, accessing it via `getVetList()` replaces the null reference with an empty `ArrayList` before returning, so callers always receive a non-null list.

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

### BR-VETERINARIANS-002 — Vets container is XML-serialisable

Rule:
The `Vets` wrapper class is annotated `@XmlRootElement` and its list accessor is annotated `@XmlElement`, making the full veterinarian list serialisable as a valid XML document for the `MarshallingView` endpoint.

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

### BR-VETERINARIANS-003 — Veterinarian specialties are optional

Rule:
A `Vet` entity may have zero or many `Specialty` entries. No minimum cardinality is enforced on the `specialties` set.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/Vet.java` — `specialties` field (`Set<Specialty>`, `@ManyToMany`)
- Quoted evidence (from repository context): `specialties` (`Set<Specialty>`, eagerly fetched) — `@ManyToMany` to `Specialty` via join table `vet_specialties`

Status: Verified
---

### BR-VETERINARIANS-004 — Vet lookup results are cached

Rule:
All `findAll()` calls on `VetRepository` are annotated `@Cacheable("vets")`, meaning results are stored in the named `"vets"` cache after the first database read and served from cache on subsequent calls.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java` — `findAll()` overloads
- Quoted evidence (from repository context): `@Cacheable("vets")` on both `findAll()` overloads

Status: Verified
---

### BR-VETERINARIANS-005 — Vets cache is initialised at startup with statistics enabled

Rule:
A `JCacheManagerCustomizer` bean creates the `"vets"` named cache at application startup with `MutableConfiguration.setStatisticsEnabled(true)`, enabling JMX monitoring of cache performance from the moment the application is running.

Source:
- `src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java` — `JCacheManagerCustomizer` bean
- Quoted evidence (from repository context): `JCacheManagerCustomizer` bean, `MutableConfiguration.setStatisticsEnabled(true)`

Status: Verified
---

### BR-VETERINARIANS-006 — Vet repository reads are transactional read-only

Rule:
All read operations on `VetRepository` are annotated `@Transactional(readOnly = true)`, ensuring data consistency and permitting the persistence provider to apply read-optimisation strategies.

Source:
- `src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java` — repository interface
- Quoted evidence (from repository context): `@Transactional(readOnly = true)` on `VetRepository` read operations

Status: Verified
---

## User Scenarios & Testing

### User Story 1 — Browse the Full Veterinarian Directory (Priority: P1)

A clinic visitor or staff member navigates to the veterinarians section of the application and sees a list of all vets currently registered in the system, including each vet's full name and their assigned specialties (if any).

**Why this priority**: This is the primary read path for the entire module. Every other story depends on the directory being retrievable. It is the only user-visible surface the repository context confirms exists.

**Independent Test**: Can be fully tested by loading the veterinarians page and verifying that all seeded vets appear with correct names and specialties. Delivers a usable read-only directory with no other stories required.

**Acceptance Scenarios**:

1. **Given** the application is running and vets are present in the data store, **When** a user navigates to the veterinarians listing, **Then** every registered vet is displayed with their first name, last name, and all assigned specialties.
2. **Given** a vet has no specialties assigned, **When** the directory is displayed, **Then** that vet appears in the list with their name and an empty or absent specialties field — they are not hidden or omitted.
3. **Given** the veterinarian list has been loaded at least once, **When** a subsequent request is made for the same listing, **Then** the response is served from the `"vets"` cache without an additional database read.

---

### User Story 2 — Retrieve the Veterinarian List as XML (Priority: P2)

An external consumer or integration client requests the veterinarian list in XML format and receives a well-formed XML document rooted at `<vets>` containing one `<vet>` element per registered veterinarian.

**Why this priority**: The `Vets` wrapper and its `@XmlRootElement` / `@XmlElement` annotations exist specifically to support this serialisation path. It is a confirmed, distinct delivery format alongside the HTML view.

**Independent Test**: Can be fully tested by issuing a request that triggers the `MarshallingView` XML response and asserting the document structure matches the `@XmlRootElement` contract — root element `<vets>`, child elements `<vet>` with name and specialty data.

**Acceptance Scenarios**:

1. **Given** the application is running and vets are present in the data store, **When** a client requests the veterinarian list in XML format, **Then** the response is a valid XML document with a `<vets>` root element containing one `<vet>` child per registered vet.
2. **Given** no vets are registered in the data store, **When** a client requests the veterinarian list in XML format, **Then** the response is a valid XML document with an empty `<vets>` root element — not an error and not a null body.
3. **Given** a vet has multiple specialties, **When** the XML response is returned, **Then** all specialties for that vet are present within the corresponding `<vet>` element.

---

### User Story 3 — Retrieve the Veterinarian List as JSON (Priority: P3)

An external consumer or integration client requests the veterinarian list in JSON format and receives a structured JSON representation of all registered veterinarians and their specialties.

**Why this priority**: The repository context confirms the `/vets` endpoint supports dual XML/JSON format. JSON is a secondary serialisation format alongside XML; the core directory (P1) and XML path (P2) take precedence.

**Independent Test**: Can be fully tested by issuing a request that triggers a JSON response from the veterinarians endpoint and asserting the payload contains the expected vet records with name and specialty fields.

**Acceptance Scenarios**:

1. **Given** the application is running and vets are present in the data store, **When** a client requests the veterinarian list in JSON format, **Then** the response is a valid JSON payload containing an array of vet objects, each with name and specialties fields.
2. **Given** no vets are registered, **When** a client requests the veterinarian list in JSON format, **Then** the response is a valid JSON payload with an empty array — not an error.

---

### Edge Cases

- What happens when the `vets` internal list inside the `Vets` container is `null` at the time `getVetList()` is called? The list is lazily initialised to an empty `ArrayList`, so callers always receive a non-null collection (BR-VETERINARIANS-001).
- What happens when a vet has zero specialties? The vet is still included in the directory listing; the specialties collection is empty but the vet record is not suppressed (BR-VETERINARIANS-003).
- What happens when the `"vets"` cache has not yet been populated on first request? The repository executes a database read, populates the cache, and returns the result; subsequent requests are served from cache (BR-VETERINARIANS-004).
- What happens when the application starts and the `"vets"` cache does not yet exist? The `JCacheManagerCustomizer` bean creates it at startup before any request is served (BR-VETERINARIANS-005).

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST expose a mechanism to retrieve all registered veterinarians from the data store, returning the complete collection in a single response or in paginated form.
- **FR-002**: System MUST wrap the list of veterinarians in a container object that is serialisable as a valid XML document, with the container as the root element and each veterinarian as a child element.
- **FR-003**: System MUST serve the veterinarian listing in both XML and JSON formats from the same endpoint, selecting the format based on the client's request.
- **FR-004**: System MUST cache veterinarian lookup results under a named `"vets"` cache so that repeated requests do not trigger repeated database reads.
- **FR-005**: System MUST initialise the `"vets"` cache at application startup with cache statistics collection enabled.
- **FR-006**: System MUST enforce all veterinarian read operations as read-only transactions.
- **FR-007**: System MUST display each veterinarian's first name, last name, and all assigned specialties (zero or many) in the directory listing.
- **FR-008**: System MUST include a veterinarian in the directory listing even when that veterinarian has no specialties assigned.

### Key Entities

- **Vet**: Represents a single veterinarian. Carries a first name and last name (both mandatory, non-blank). May be associated with zero or many `Specialty` entries via a many-to-many relationship. Inherits a surrogate integer identifier.
- **Specialty**: Represents a veterinary area of expertise (e.g., radiology, surgery, dentistry). Carries a mandatory non-blank name. Referenced as the inverse side of the `Vet`–`Specialty` relationship; not independently managed through this feature.
- **Vets**: A non-persistent container object that wraps a list of `Vet` instances for serialisation purposes. Not a domain entity; exists solely to support XML and JSON marshalling of the veterinarian collection.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: All registered veterinarians are visible in the directory listing on a single page load, with no vet omitted regardless of specialty count.
- **SC-002**: A veterinarian with zero specialties appears in the listing without error or suppression.
- **SC-003**: The veterinarian listing is returned in valid, well-formed XML when an XML format is requested, and in valid JSON when a JSON format is requested.
- **SC-004**: Repeated requests for the veterinarian listing are served from cache after the first database read, so the data store is not queried on every request.
- **SC-005**: Cache statistics are observable at runtime, confirming the `"vets"` cache was created and is active from application startup.
- **SC-006**: The veterinarian listing remains available and correct under concurrent access without data inconsistency.

---

## Assumptions

- The veterinarian directory is read-only through this feature; adding, editing, or removing veterinarian records is out of scope for this specification.
- Specialty management (creating or assigning specialties) is out of scope; this feature only displays specialties already associated with vets in the data store.
- The `"vets"` cache is the sole named cache managed by this feature; no other caches are created or modified.
- The HTML directory view is rendered server-side via Thymeleaf, consistent with the application's modular monolith architecture.
- The XML and JSON serialisation formats are served from the same `/vets` endpoint using content negotiation, not separate endpoints.
- Pagination of the veterinarian list is supported at the repository level but the primary user-facing view presents the full list; paginated access is available to programmatic consumers.
- No authentication or authorisation is required to view the veterinarian directory, consistent with the existing application behaviour observed in the repository context.
- The seeded data set (used in development and CI) contains a small, fixed number of vets and specialties; production data volume is not specified in the repository context and no performance SLA is asserted here.