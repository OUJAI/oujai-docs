# OUJAI Database Data Dictionary

> **Document version:** 0.1  
> **Status:** Initial documentation draft for the approved database design  
> **Database target:** PostgreSQL 16  
> **Schema source:** [IHODT_database_schema.sql](https://github.com/OUJAI/oujai-data-science/blob/schema/bed-cleaning-maintenance/IHODT_database_schema.sql)  
> **ERD source:** [IHODT_erd.html](https://github.com/OUJAI/oujai-data-science/blob/451ad9c2a42579e34ed699e9d51f012a3cffb1d2/IHODT_erd.html)

## 1. Purpose and authority

This document describes the approved 13-table IHODT relational schema. The SQL file linked above is the physical-schema source of truth; this dictionary explains its tables, columns, keys, checks, relationships, and operational meaning.

The database design is approved as the project database model. Database, Backend, and Frontend teams jointly own its integration and must review changes that affect their shared behavior. This approval does not automatically approve every API endpoint, UI behavior, role permission, or future schema extension.

The schema is an operational model. It does not implement clinical diagnosis, clinical decision support, triage, or treatment recommendations.

## 2. Global data rules

- Use synthetic data only in development, testing, demonstration, and academic evaluation.
- Never insert real patient names, national IDs, contact details, medical record numbers, diagnoses, clinical notes, or real hospital records.
- `patient.display_code` is a pseudonymous synthetic display identifier; it must not encode a real identity.
- Use server-generated timestamps and timezone-aware PostgreSQL `TIMESTAMPTZ` values.
- Store password hashes only in `app_user.password_hash`; never store plaintext passwords.
- Do not expose internal database IDs or password hashes unless an approved API contract explicitly requires a safe representation.
- The MVP-1 hospital inventory target remains 30 beds: ER 10, ICU 8, General Ward 12. The schema does not itself enforce this inventory total; seed data and integration tests must.
- API clients must not connect directly to PostgreSQL. Backend services own authorization, validation, transactions, and database access.

## 3. Naming and notation

- **PK:** Primary key.
- **FK:** Foreign key.
- **UQ:** Unique constraint.
- **NN:** NOT NULL.
- **CHECK:** Database-level value or consistency constraint.
- Identity columns use PostgreSQL `GENERATED ALWAYS AS IDENTITY`.
- Unless a default is listed, the SQL schema does not define a default value for that column.

## 4. Table catalogue

| Table | Purpose | Primary key |
|---|---|---|
| `department` | Hospital departments | `department_id` |
| `room` | Rooms belonging to departments | `room_id` |
| `bed` | Beds belonging to rooms, including current operational status | `bed_id` |
| `patient` | Synthetic/pseudonymous patient records | `patient_id` |
| `visit` | A patient's hospital visit/admission episode | `visit_id` |
| `bed_reservation` | Reservation of a bed for a visit | `reservation_id` |
| `bed_assignment` | Time-bounded assignment of a bed to a visit | `assignment_id` |
| `patient_transfer` | Transfer request and completion between beds | `transfer_id` |
| `bed_status_history` | Historical bed-status changes | `history_id` |
| `role` | Application role catalogue | `role_id` |
| `app_user` | Application accounts and assigned roles | `user_id` |
| `audit_log` | Application activity/audit events | `log_id` |
| `alert` | Operational alerts and their lifecycle | `alert_id` |

## 5. Detailed data dictionary

### 5.1 `department`

Represents a hospital department.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `department_id` | INTEGER | Yes | PK; identity always | Internal department identifier |
| `name` | VARCHAR(100) | Yes | NN | Department display name |
| `code` | VARCHAR(20) | Yes | NN, UQ | Stable department code, e.g. ER, ICU, GW |

### 5.2 `room`

Represents a room within a department.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `room_id` | INTEGER | Yes | PK; identity always | Internal room identifier |
| `department_id` | INTEGER | Yes | FK → `department.department_id`; NN | Owning department |
| `room_number` | VARCHAR(20) | Yes | NN; UQ with department_id | Room identifier within its department |
| `floor` | INTEGER | Yes | NN | Floor number |
| `type` | VARCHAR(40) | Yes | NN | Room classification |

Unique constraint: `(department_id, room_number)`.

### 5.3 `bed`

Represents a physical bed and its current operational status.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `bed_id` | INTEGER | Yes | PK; identity always | Internal bed identifier |
| `room_id` | INTEGER | Yes | FK → `room.room_id`; NN | Room containing the bed |
| `bed_number` | VARCHAR(20) | Yes | NN; UQ with room_id | Bed number within its room |
| `status` | VARCHAR(20) | Yes | NN; default `Available`; CHECK | Current operational status |

Allowed `status` values: `Available`, `Reserved`, `Occupied`, `Unavailable`, `CLEANING`, `MAINTENANCE`. This six-state set was approved by the project owner on 2026-12-16; see ADR-004.

Unique constraint: `(room_id, bed_number)`.

### 5.4 `patient`

Represents a synthetic patient identity used to group visits. It must never contain real patient identity information.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `patient_id` | INTEGER | Yes | PK; identity always | Internal patient record identifier |
| `display_code` | VARCHAR(30) | Yes | NN, UQ | Synthetic pseudonymous code shown in operational workflows |
| `age_group` | VARCHAR(20) | No | Nullable | Synthetic age band; not a date of birth |
| `gender` | VARCHAR(20) | No | Nullable | Synthetic demographic category, if needed |

### 5.5 `visit`

Represents a hospital visit/admission associated with one synthetic patient.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `visit_id` | INTEGER | Yes | PK; identity always | Internal visit identifier |
| `patient_id` | INTEGER | Yes | FK → `patient.patient_id`; NN | Patient associated with the visit |
| `admission_time` | TIMESTAMPTZ | Yes | NN | Admission timestamp |
| `discharge_time` | TIMESTAMPTZ | No | Nullable; CHECK not earlier than admission | Discharge timestamp |
| `status` | VARCHAR(20) | Yes | NN; default `Admitted`; CHECK | Visit lifecycle status |

Allowed `status` values: `Admitted`, `In-Bed`, `Transferred`, `Discharged`.

### 5.6 `bed_reservation`

Represents a reservation of a bed for a visit.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `reservation_id` | INTEGER | Yes | PK; identity always | Internal reservation identifier |
| `visit_id` | INTEGER | Yes | FK → `visit.visit_id`; NN | Visit for which the bed is reserved |
| `bed_id` | INTEGER | Yes | FK → `bed.bed_id`; NN | Reserved bed |
| `reserved_at` | TIMESTAMPTZ | Yes | NN; default CURRENT_TIMESTAMP | Reservation creation time |
| `status` | VARCHAR(20) | Yes | NN; default `Reserved`; CHECK | Reservation lifecycle status |

Allowed `status` values: `Reserved`, `Fulfilled`, `Cancelled`, `Expired`.

### 5.7 `bed_assignment`

Represents the period during which a visit is assigned to a bed.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `assignment_id` | INTEGER | Yes | PK; identity always | Internal assignment identifier |
| `visit_id` | INTEGER | Yes | FK → `visit.visit_id`; NN | Visit occupying/assigned to the bed |
| `bed_id` | INTEGER | Yes | FK → `bed.bed_id`; NN | Assigned bed |
| `start_time` | TIMESTAMPTZ | Yes | NN | Assignment start |
| `end_time` | TIMESTAMPTZ | No | Nullable; CHECK not earlier than start | Assignment end; NULL can represent an open assignment |

The SQL currently checks that `end_time` is not earlier than `start_time`. It does not yet enforce non-overlapping assignments or a single active assignment per bed/visit; see Section 7.

### 5.8 `patient_transfer`

Represents a requested or completed transfer for a visit.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `transfer_id` | INTEGER | Yes | PK; identity always | Internal transfer identifier |
| `visit_id` | INTEGER | Yes | FK → `visit.visit_id`; NN | Visit being transferred |
| `from_bed_id` | INTEGER | No | FK → `bed.bed_id`; nullable | Source bed |
| `to_bed_id` | INTEGER | No | FK → `bed.bed_id`; nullable | Destination bed |
| `requested_at` | TIMESTAMPTZ | Yes | NN; default CURRENT_TIMESTAMP | Transfer request time |
| `completed_at` | TIMESTAMPTZ | No | Nullable; CHECK not earlier than requested | Transfer completion time |
| `status` | VARCHAR(20) | Yes | NN; default `Requested`; CHECK | Transfer lifecycle status |

Allowed `status` values: `Requested`, `In-Progress`, `Completed`, `Cancelled`.

Checks: source and destination bed IDs must be distinct; completion cannot precede request. Both bed references are nullable in the SQL.

### 5.9 `bed_status_history`

Stores historical bed status changes.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `history_id` | INTEGER | Yes | PK; identity always | Internal history record identifier |
| `bed_id` | INTEGER | Yes | FK → `bed.bed_id`; NN | Bed whose status changed |
| `old_status` | VARCHAR(20) | No | Nullable | Status before the change |
| `new_status` | VARCHAR(20) | Yes | NN; CHECK | Status after the change |
| `changed_at` | TIMESTAMPTZ | Yes | NN; default CURRENT_TIMESTAMP | Time of status change |

Allowed `new_status` values: `Available`, `Reserved`, `Occupied`, `Unavailable`, `CLEANING`, `MAINTENANCE`. The same six-state set applies to `bed.status` and `bed_status_history.new_status`.

### 5.10 `role`

Defines application roles.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `role_id` | INTEGER | Yes | PK; identity always | Internal role identifier |
| `name` | VARCHAR(50) | Yes | NN, UQ | Role name |

The SQL does not seed or constrain a fixed list of role names. The approved MVP-1 Backend policy uses `ADMIN`, `ER_OPERATOR`, `ICU_OPERATOR`, and `GW_OPERATOR`. The three operator roles map to exactly one canonical department (`ER`, `ICU`, `GW`) respectively; `ADMIN` is hospital-wide and separately permission-gated. Department scope is derived from the verified role in Backend, not stored in an additional column or accepted from client input. Unknown roles must fail closed.

### 5.11 `app_user`

Stores application accounts. This table is for system access, not patient identity.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `user_id` | INTEGER | Yes | PK; identity always | Internal user identifier |
| `role_id` | INTEGER | Yes | FK → `role.role_id`; NN | Assigned application role |
| `name` | VARCHAR(100) | Yes | NN | Synthetic/demo display name |
| `email` | VARCHAR(254) | Yes | NN, UQ | Demo account email/login identifier |
| `password_hash` | TEXT | Yes | NN | Password hash; never plaintext |
| `is_active` | BOOLEAN | Yes | NN; default TRUE | Whether the account is enabled |

### 5.12 `audit_log`

Stores application audit events.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `log_id` | BIGINT | Yes | PK; identity always | Internal audit event identifier |
| `user_id` | INTEGER | No | FK → `app_user.user_id`; nullable | User associated with the action, if available |
| `action` | VARCHAR(100) | Yes | NN | Action name |
| `entity_type` | VARCHAR(80) | Yes | NN | Type of entity affected |
| `entity_id` | BIGINT | No | Nullable | Identifier of the affected record |
| `created_at` | TIMESTAMPTZ | Yes | NN; default CURRENT_TIMESTAMP | Audit event timestamp |

The SQL defines the audit table and index but does not currently define an append-only trigger or revoke UPDATE/DELETE privileges. Append-only enforcement is a required implementation/security control, not a property to assume from this DDL alone.

### 5.13 `alert`

Stores operational alerts.

| Column | PostgreSQL type | Required | Key / default / rule | Meaning |
|---|---|---:|---|---|
| `alert_id` | INTEGER | Yes | PK; identity always | Internal alert identifier |
| `user_id` | INTEGER | No | FK → `app_user.user_id`; nullable | User associated with or assigned the alert |
| `type` | VARCHAR(50) | Yes | NN | Alert category |
| `message` | TEXT | Yes | NN | Non-clinical operational alert message |
| `severity` | VARCHAR(20) | Yes | NN; CHECK | Alert severity |
| `created_at` | TIMESTAMPTZ | Yes | NN; default CURRENT_TIMESTAMP | Alert creation timestamp |
| `status` | VARCHAR(20) | Yes | NN; default `Open`; CHECK | Alert lifecycle status |

Allowed `severity` values: `Low`, `Medium`, `High`, `Critical`.

Allowed `status` values: `Open`, `Acknowledged`, `Resolved`, `Dismissed`.

## 6. Relationships

| Parent | Child | Relationship | Foreign key |
|---|---|---|---|
| `department` | `room` | One department has many rooms | `room.department_id` |
| `room` | `bed` | One room has many beds | `bed.room_id` |
| `patient` | `visit` | One patient can have many visits | `visit.patient_id` |
| `visit` | `bed_reservation` | One visit can have many reservation records | `bed_reservation.visit_id` |
| `bed` | `bed_reservation` | One bed can have many reservation records over time | `bed_reservation.bed_id` |
| `visit` | `bed_assignment` | One visit can have many assignment periods | `bed_assignment.visit_id` |
| `bed` | `bed_assignment` | One bed can have many assignment periods over time | `bed_assignment.bed_id` |
| `visit` | `patient_transfer` | One visit can have many transfers | `patient_transfer.visit_id` |
| `bed` | `patient_transfer` | A bed can be source/destination for many transfers | `from_bed_id`, `to_bed_id` |
| `bed` | `bed_status_history` | One bed has many status-history records | `bed_status_history.bed_id` |
| `role` | `app_user` | One role can be assigned to many users | `app_user.role_id` |
| `app_user` | `audit_log` | One user can be associated with many audit events | `audit_log.user_id` |
| `app_user` | `alert` | One user can be associated with many alerts | `alert.user_id` |

## 7. Index catalogue

The SQL defines the following non-primary-key indexes:

| Index | Table | Indexed columns | Intended access pattern |
|---|---|---|---|
| `idx_room_department` | room | department_id | Find rooms by department |
| `idx_bed_room_status` | bed | room_id, status | Find beds and statuses within a room |
| `idx_visit_patient` | visit | patient_id | Retrieve visits for a patient |
| `idx_visit_status_admission` | visit | status, admission_time | Filter and order visits by lifecycle/admission |
| `idx_reservation_visit` | bed_reservation | visit_id | Retrieve reservations for a visit |
| `idx_reservation_bed_status` | bed_reservation | bed_id, status | Find reservations for a bed by status |
| `idx_assignment_visit_period` | bed_assignment | visit_id, start_time | Retrieve assignment timeline for a visit |
| `idx_assignment_bed_period` | bed_assignment | bed_id, start_time | Retrieve assignment timeline for a bed |
| `idx_transfer_visit_status` | patient_transfer | visit_id, status | Retrieve transfers for a visit by status |
| `idx_bed_history_bed_changed` | bed_status_history | bed_id, changed_at | Retrieve bed history chronologically |
| `idx_audit_log_user_created` | audit_log | user_id, created_at | Retrieve audit events by user and time |
| `idx_alert_user_status` | alert | user_id, status | Retrieve a user's alerts by status |

Primary-key and unique constraints also create their corresponding indexes in PostgreSQL.

## 8. Important business rules not fully enforced by the current DDL

These rules must be implemented and tested by the Backend and/or added as database constraints/triggers in a separately reviewed migration. Their presence in this document does not mean they are already enforced by SQL.

1. **Canonical inventory:** Seed exactly 30 beds distributed ER=10, ICU=8, General Ward=12. The current schema does not constrain department codes or total bed count.
2. **Synthetic-only boundary:** The current schema does not prove that patient demographics or display codes are synthetic. Enforce this through controlled seed/import paths, validation, access controls, and test fixtures.
3. **Assignment overlap:** Prevent conflicting time ranges for the same bed and prevent a visit from having multiple simultaneous active bed assignments.
4. **Reservation conflicts:** Prevent overlapping active reservations or reservations conflicting with active assignments, according to the approved workflow.
5. **Visit lifecycle:** Validate allowed status transitions and consistency between visit status, assignment periods, reservation status, and discharge time.
6. **Transfer lifecycle:** Validate source/destination requirements and lifecycle transitions; a completed transfer should have the required completion and assignment effects.
7. **Bed status history:** Record every applicable bed status change in the same transaction as the current bed status update.
8. **Append-only history/audit:** Prevent UPDATE and DELETE of `bed_status_history` and `audit_log` by application roles. The current DDL does not create these protections.
9. **Audit completeness:** Define the required action/entity metadata and ensure sensitive values, credentials, and patient-identifying information are not written to audit messages.
10. **Role authorization:** Define role names, permissions, department scope, and authorization rules in the Backend. A foreign key to `role` does not itself implement RBAC.
11. **Alert lifecycle:** Validate status transitions and ensure alert messages remain operational and non-clinical.
12. **Timestamp consistency:** Store and exchange timestamps as timezone-aware values and serialize API timestamps in the agreed UTC/RFC 3339 format.

## 9. Integration ownership

| Area | Primary responsibility |
|---|---|
| Database | Own DDL, migrations, constraints, indexes, seed scripts, transaction guarantees, and database-level security |
| Backend | Own ORM mapping, repositories, business validation, RBAC, API DTO mapping, transactional workflows, and error semantics |
| Frontend (Web/Mobile) | Consume approved API DTOs; render the operational model; never access the database directly or invent database semantics |
| Data Science | Consume approved synthetic datasets/exports and publish agreed analytics/forecast outputs without independently redefining operational tables |
| Project documentation | Maintain this dictionary, schema decision record, API contracts, and change history |

## 10. Change control

- Changes to tables, columns, types, keys, checks, indexes, or relationships require a reviewed database change and corresponding dictionary update.
- Backend and Frontend must review changes that alter API behavior or user workflows.
- Do not modify the approved SQL schema ad hoc in a downstream repository.
- Database migrations must be versioned, reversible where practical, tested against PostgreSQL 16, and linked to the relevant design/contract PR.
- Keep the SQL source and this dictionary synchronized; the SQL is authoritative for physical column definitions and constraints.
