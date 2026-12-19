# Courier Management System — Architecture Modernization Specification

**Status:** Proposed / Approved Design Baseline  
**Date:** 2026-12-19  
**Tech Stack:** Java 21, Spring Boot 4.2.0, Spring MVC + Thymeleaf, Spring Data JPA, Spring Security, MySQL / H2, Lombok, ZXing, Maven Checkstyle (`google_checks.xml`)

---

## 1. Goals & Architectural Direction

Modernize the existing Spring Boot + Thymeleaf monolith in-place without rewriting the UI into a separate SPA or splitting into microservices. The primary objectives are:

- **Clear domain boundaries** via package-by-feature organization.
- **Type safety and domain invariants** via enums, `BigDecimal`, `java.time.*`, and an enforced shipment status state machine.
- **Clean web/persistence separation** via Java `record` DTOs and explicit mappers instead of binding JPA entities directly in controllers.
- **Real authentication, CSRF protection, and RBAC** via Spring Security.
- **Repeatable schema evolution** via Flyway while preserving existing table and column names.
- **Comprehensive verification** via a testing pyramid (`JUnit 5 + Mockito`, `@WebMvcTest`, `@DataJpaTest`) and Maven Checkstyle.

---

## 2. Target Package Structure (Package-by-Feature)

Reorganize `com.courier.management` from technical-layer packages (`controller`, `service`, `repository`, `entity`, `dto`) into cohesive feature modules:

```text
com.courier.management
├── CourierManagementApplication.java
├── common/
│   ├── config/          # AppProperties, JpaConfig, Thymeleaf/Web config
│   ├── exception/       # DomainException, ResourceNotFoundException, InvalidStatusTransitionException
│   └── web/             # GlobalExceptionHandler (@ControllerAdvice), shared view attributes
├── auth/
│   ├── AuthController.java
│   ├── OfficerUserDetailsService.java
│   └── SecurityConfig.java
├── shipment/
│   ├── ShipmentController.java
│   ├── ShipmentService.java
│   ├── ShipmentRepository.java
│   ├── Courier.java                 # JPA Entity (tbl_courier)
│   ├── ShipmentStatus.java          # Enum + state machine transitions
│   ├── BookingMode.java             # Enum
│   ├── dto/                         # Java record Form/Request/Response DTOs
│   └── mapper/                      # Explicit / MapStruct mappers
├── tracking/
│   ├── CourierTrackController.java
│   ├── QrTrackingController.java
│   ├── CourierTrackService.java
│   ├── LiveTrackingService.java
│   ├── QrCodeService.java
│   ├── CourierTrackRepository.java
│   ├── CourierTrack.java            # JPA Entity (tbl_courier_track)
│   └── dto/                         # TrackingEventDto, TrackingStatusDto, etc.
├── office/
│   ├── OfficeController.java
│   ├── OfficeService.java
│   ├── OfficeRepository.java
│   ├── Office.java                  # JPA Entity
│   └── dto/
├── officer/
│   ├── CourierOfficerController.java
│   ├── CourierOfficerService.java
│   ├── CourierOfficerRepository.java
│   ├── CourierOfficer.java          # JPA Entity
│   └── dto/
└── report/
    ├── ReportController.java
    └── ReportService.java
```

---

## 3. Data Model, Schema Compatibility & Flyway

### 3.1 Legacy Column Compatibility
Preserve existing table and column names (e.g., `tbl_courier` with `cid`, `cons_no`, `ship_name`, `s_add`, `rev_name`, `r_add`, `invice_no`, `book_mode`, `book_date`; `tbl_courier_track` with `cid`, `cons_no`, `current_city`, `bk_time`) so existing `data.sql` seeds and databases remain compatible.

### 3.2 Java Type Upgrades
Upgrade raw `String` and `Double` fields on JPA entities to strong domain types:
- `Courier.status` / `CourierTrack.status` (`String` → `ShipmentStatus` with `@Enumerated(EnumType.STRING)`)
- `Courier.bookingMode` (`String` → `BookingMode` with `@Enumerated(EnumType.STRING)`)
- `Courier.freight` / `Courier.weight` (`Double` → `BigDecimal` with explicit precision/scale)
- `Courier.pickUpDate` (`String` → `LocalDate`) and `Courier.pickUpTime` (`String` → `LocalTime`)
- Replace `@Data` on JPA entities with explicit `@Getter`, `@Setter`, and safe `equals`/`hashCode` (based on business key or non-lazy identifier) to avoid Lombok `toString`/`hashCode` lazy-loading issues.

### 3.3 Flyway Migrations
- Add `flyway-core` (and `flyway-mysql` for MySQL environments).
- Baseline the existing schema as `V1__baseline_schema.sql` and apply all future schema changes (indexes, constraints, audit columns) via versioned migrations.

---

## 4. Shipment Lifecycle & Tracking State Machine

### 4.1 `ShipmentStatus` Transitions
Enforce valid transitions inside `ShipmentStatus` (or a dedicated domain method on `Courier`):

```text
BOOKED ──▶ PICKED_UP ──▶ IN_TRANSIT ──▶ OUT_FOR_DELIVERY ──▶ DELIVERED
  │            │              │                │
  └────────────┴──────────────┴────────────────┴──▶ CANCELLED
```

- Attempting an invalid transition (e.g., `DELIVERED → BOOKED` or `CANCELLED → IN_TRANSIT`) throws `InvalidStatusTransitionException`.

### 4.2 Automatic Tracking History
- Every status transition through `ShipmentService` / `CourierTrackService` atomically updates `Courier.status` and inserts a corresponding `CourierTrack` event within the same `@Transactional` boundary so shipment state and tracking history never drift.

---

## 5. Web Boundary, DTOs & Error Handling

### 5.1 Controller & DTO Discipline
- Controllers must **never** bind or return JPA entities directly (`@ModelAttribute("courier") Courier` in `CourierController` will be replaced).
- Use Java `record` DTOs for form binding, API payloads, and view models, with Jakarta Bean Validation annotations (`@NotBlank`, `@Positive`, `@Size`, etc.) on the boundary DTOs.
- Use explicit mapper classes (or MapStruct) to convert between DTOs and entities.

### 5.2 Domain Exceptions & `@ControllerAdvice`
- Replace generic `RuntimeException("... not found")` and broad `try { ... } catch (Exception e)` blocks in controllers with typed domain exceptions:
  - `ResourceNotFoundException` (HTTP 404 / user-friendly error view)
  - `InvalidStatusTransitionException` (HTTP 400 / validation flash message)
  - `DuplicateResourceException` (HTTP 409 / validation error)
- Centralize exception-to-view / exception-to-JSON mapping in a `@ControllerAdvice` (`GlobalExceptionHandler`).

---

## 6. Security & Authorization (`SecurityConfig`)

Replace the current `permitAll()` + `csrf.disable()` + `formLogin.disable()` configuration in `SecurityConfig.java`:

- **Authentication:** `UserDetailsService` backed by `CourierOfficerRepository`, using `BCryptPasswordEncoder` for password storage and verification.
- **CSRF:** Re-enable CSRF protection for all state-changing Thymeleaf forms (and include CSRF tokens in forms/AJAX calls).
- **Authorization (RBAC):**
  - **Public (`permitAll`):** `/`, `/about`, `/contact`, `/login`, `/track/**`, `/qr/**`, static assets (`/css/**`, `/js/**`, `/images/**`).
  - **`ROLE_OFFICER` & `ROLE_ADMIN`:** `/couriers/**`, `/tracking/**`, `/reports/**`.
  - **`ROLE_ADMIN` only:** `/admin/**`, `/offices/**`, `/officers/**`.

---

## 7. Testing Pyramid & Quality Gates

1. **Unit Tests (`JUnit 5` + `Mockito`):**
   - `ShipmentStatus` transition matrix (all valid and invalid transitions).
   - Service-layer business logic (`ShipmentService`, `CourierTrackService`, `OfficeService`) with mocked repositories.
2. **Web / Security Slice Tests (`@WebMvcTest` + `spring-security-test`):**
   - Controller validation, CSRF enforcement, role-based access (`403` vs `200`/`302`), and `@ControllerAdvice` error handling.
3. **Persistence Slice Tests (`@DataJpaTest`):**
   - Custom repository queries, enum/date/decimal mappings, and constraint checks against H2.
4. **Build & Style Gate:**
   - All changes must pass `mvn test` and `maven-checkstyle-plugin` (`google_checks.xml`).

---

## 8. Phased Implementation Roadmap

| Phase | Scope | Key Deliverables |
| :--- | :--- | :--- |
| **Phase 1** | Foundation & Safety Net | Domain exceptions, `GlobalExceptionHandler`, `ShipmentStatus` enum + state machine, Flyway baseline (`V1`), unit tests for state machine |
| **Phase 2** | Security Hardening | `OfficerUserDetailsService`, `BCryptPasswordEncoder`, RBAC + CSRF in `SecurityConfig`, `@WebMvcTest` security tests |
| **Phase 3** | Shipment & Tracking Refactor | `shipment/` and `tracking/` feature packages, `record` DTOs, mappers, typed entity fields, auto-tracking on status change |
| **Phase 4** | Office, Officer & Report Modules | `office/`, `officer/`, `report/` feature packages, DTOs, `@DataJpaTest` and `@WebMvcTest` coverage |
| **Phase 5** | Verification & Cleanup | Remove legacy `controller/`/`service/`/`entity/` packages, full `mvn verify` (tests + Checkstyle) |
