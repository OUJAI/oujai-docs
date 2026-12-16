# OUJAI Database Integration Contract

> **Version:** 0.1  
> **Status:** Initial integration baseline for joint Database, Backend, and Frontend implementation  
> **Related source:** [Approved Database Data Dictionary](DATABASE_DATA_DICTIONARY.md)

## 1. Purpose

Define how the approved IHODT database schema is consumed by the application teams. This document establishes responsibilities and integration rules; it does not invent additional database tables or silently freeze API DTOs.

## 2. Authority boundaries

1. PostgreSQL is the persistence layer and source of truth for persisted operational records.
2. Backend is the only application layer that connects directly to PostgreSQL.
3. Web and Mobile communicate with Backend through authenticated REST/JSON APIs.
4. Data Science uses approved synthetic datasets, exports, or explicitly agreed interfaces; it must not independently mutate operational tables.
5. The approved physical schema is documented in `contracts/DATABASE_DATA_DICTIONARY.md`. API field names and response shapes are governed separately by the API specification.

## 3. Database model

The approved model contains 13 tables:

- Hospital structure: `department`, `room`, `bed`.
- Patient flow: `patient`, `visit`, `bed_reservation`, `bed_assignment`, `patient_transfer`.
- Bed monitoring: `bed_status_history`.
- Access management: `role`, `app_user`.
- System operations: `audit_log`, `alert`.

The SQL source is maintained in `OUJAI/oujai-data-science/IHODT_database_schema.sql`. Database table and column names are not automatically public API field names. Backend maps persistence models to approved DTOs.

## 4. Core integration flows

### 4.1 Hospital directory and bed map

- Backend reads `department`, `room`, and `bed`.
- Backend enforces user/department scope before returning data.
- Frontend receives only the approved directory/map DTO; it must not query tables directly.
- The MVP-1 target inventory is ER=10, ICU=8, General Ward=12 (30 total).
- Do not fabricate room, floor, bed-position, or coordinate values. Return null/omitted values only as permitted by the agreed DTO.

### 4.2 Admission and bed assignment

- A synthetic patient is represented by `patient`; a hospital visit is represented by `visit`.
- Reservation is represented by `bed_reservation`; actual time-bounded placement is represented by `bed_assignment`.
- Backend validates the visit and bed lifecycle, checks conflicts, and commits related writes atomically.
- A single workflow must not create inconsistent combinations of visit, reservation, assignment, bed status, history, and audit records.

### 4.3 Transfer

- A transfer request is represented by `patient_transfer`.
- Backend validates source/destination, visit ownership, department authorization, and transfer status.
- A completed transfer must reconcile assignment periods and current bed states in one consistent workflow.
- Frontend displays the transfer lifecycle returned by Backend; it does not infer completion from a button click.

### 4.4 Bed status history

- Current status is stored in `bed.status`.
- Historical changes are stored in `bed_status_history`.
- Every status change must write the current state and history event in one transaction.
- The owner-approved MVP-1 bed transition matrix and dependent Visit/Reservation/Assignment rules are recorded in [ADR-005](../decisions/ADR-005-approved-bed-lifecycle-policy.md). The Backend implements these through a controlled transition operation; clients must not bypass the lifecycle with a generic status PATCH.
- Valid bed statuses in the updated approved SQL are `Available`, `Reserved`, `Occupied`, `Unavailable`, `CLEANING`, and `MAINTENANCE`. The six-state set applies to both `bed.status` and `bed_status_history.new_status`; preserve the uppercase spelling of `CLEANING` and `MAINTENANCE`. API enum mapping and transition rules must remain aligned with this physical contract.

### 4.5 User identity, roles, and audit

- `app_user` references `role`.
- **Approved MVP-1 department-scoping decision:** retain department-level access without changing the approved 13-table schema. Seed department-scoped role names `ER_OPERATOR`, `ICU_OPERATOR`, and `GW_OPERATOR`; Backend maps each role to exactly one canonical department (`ER`, `ICU`, `GW`) and enforces that scope server-side on every relevant read and write. A hospital-wide `ADMIN` role is separate and must be explicitly permission-gated.
- Role names are not a substitute for authorization checks: the Backend must reject unknown role names, derive the actor from the verified token, and never trust a client-supplied department or role.
- Do not add `assigned_department` or a user-department table without a separately approved schema change.
- Backend derives actor identity and role from verified authentication context, never from client-supplied actor fields.
- Passwords are verified against `password_hash`; plaintext passwords are never persisted.
- `audit_log` records application actions. Database-level append-only enforcement must be implemented and tested; it is not present in the current DDL.
- Do not place passwords, tokens, secrets, real patient information, or unnecessary sensitive data in audit records.

### 4.6 Operational alerts

- Operational alerts are stored in `alert`.
- Backend owns alert creation, authorization, status transitions, and recipient/scope rules.
- Frontend renders severity and lifecycle status from the API response.
- Alert content must remain operational and non-clinical.

## 5. Data and security invariants

- Synthetic data only; no real PII/PHI or real medical records.
- One hospital branch for MVP-1.
- Canonical bed capacity: 30 (ER 10, ICU 8, General Ward 12).
- No clinical diagnosis, triage, treatment recommendation, or clinical decision support.
- PostgreSQL 16 is the target relational database.
- Timestamps use `TIMESTAMPTZ`; API timestamps use the agreed UTC/RFC 3339 representation.
- Database credentials and application secrets are never committed to Git.
- Least-privilege database roles must be used; application runtime must not use schema-owner/superuser credentials.
- Backend validates all inputs and authorization even when the database has constraints.
- Web and Mobile do not connect directly to PostgreSQL.

## 6. Cross-team API mapping

The following are conceptual mappings, not final DTO definitions:

| Database concept | Backend responsibility | Frontend responsibility |
|---|---|---|
| Department / Room / Bed | Read, scope, and map directory records | Display navigation, rooms, beds, and status |
| Patient / Visit | Manage synthetic visit lifecycle and safe identifiers | Display only approved pseudonymous operational context |
| Bed Reservation | Validate and manage reservation workflow | Submit/display reservation actions through API |
| Bed Assignment | Enforce non-overlap and active assignment rules | Display current placement and history summaries |
| Patient Transfer | Validate transfer lifecycle and access scope | Submit/display transfer state |
| Bed Status History | Write history atomically and expose approved history views | Display approved status timeline |
| Role / App User | Authenticate and authorize | Render permissions supplied by Backend |
| Audit Log | Write protected audit events | No direct audit mutation; display only approved audit views |
| Alert | Create, scope, and transition operational alerts | Display and acknowledge alerts through API |

## 7. Implementation gates

Before a workflow is declared complete:

1. Database migration applies cleanly to a fresh PostgreSQL 16 database.
2. Constraints and indexes are verified against the approved SQL.
3. Seed script creates the canonical 30-bed inventory and only synthetic data.
4. Backend integration tests cover valid and invalid lifecycle operations.
5. Concurrency tests cover conflicting assignments/reservations and bed state changes.
6. Audit/history writes are atomic with the associated operational change.
7. Append-only behavior is tested using the actual application database role.
8. Authorization tests cover role and department boundaries.
9. Web and Mobile consume the same documented DTOs and do not rely on mock-only behavior.
10. A clean local Docker Compose run validates the integrated stack.

## 8. Open implementation items

These are implementation/contract tasks, not reasons to redesign the approved schema:

- Define and test exact reservation and assignment conflict rules.
- Complete remaining visit, transfer, and alert state-transition matrices; the bed lifecycle matrix is accepted in ADR-005.
- Add database-level append-only protections for audit/history.
- Define role names, permission mapping, and department-scope behavior.
- Confirm canonical department/room seed values and room naming convention.
- Define the API DTO mapping from integer database IDs to safe client-facing identifiers.
- Record PostgreSQL test commands, environment, results, and CI evidence in the integration test report.
- Align migrations and ORM models with the approved 13-table schema without retaining conflicting duplicate models. The current backend feature branch adds the new schema alongside legacy tables; runtime cutover is still pending.

## 9. Change process

Any change to this integration contract or physical schema must:
1. Identify affected tables, APIs, Web screens, Mobile workflows, and Data Science consumers.
2. Update the database dictionary and relevant API/architecture documents.
3. Be implemented on a focused branch and submitted through a PR.
4. Pass PostgreSQL integration and cross-client contract tests.
5. Be reviewed by Database, Backend, and Frontend owners before merge.
