# OUJAI Database Migration Gap Analysis

> **Version:** 0.1  
> **Status:** Verified source comparison; implementation plan only  
> **Target schema:** Approved 13-table schema in `oujai-data-science`  
> **Backend baseline reviewed:** `OUJAI/oujai-backend` main, commit `ff5d39507bf33884e22987f6bc2fa3a2e4f362a9`  
> **Scope:** Identify what must change to align the existing Backend persistence layer with the approved independent database design.

## 1. Executive finding

The current Backend database model is materially different from the approved 13-table schema. This is not a small rename or additive migration. It is a controlled persistence-model transition that affects ORM models, Alembic migrations, seed data, repositories, services, API DTOs, tests, authorization, and audit behavior.

**Do not apply the new SQL directly to the existing Backend database or replace migration history.** The backend feature branch now adds the approved 13-table schema alongside legacy tables using an additive Alembic migration. It does not copy or delete legacy records. Validate clean PostgreSQL 16 installation and coexistence first; data reconciliation and runtime cutover remain separate reviewed steps. No real patient data is permitted.

## 2. Existing Backend persistence model

The inspected Backend ORM currently defines these tables:

- `users`
- `synthetic_episodes`
- `beds`
- `bed_state_transitions`
- `patient_transfers`
- `telemetry_events`
- `operational_alerts`
- `bed_demand_forecasts`

The initial Alembic migration creates the same operational model. A later migration installs an append-only trigger on `bed_state_transitions`.

Source files reviewed:
- [Backend ORM models](https://github.com/OUJAI/oujai-backend/blob/ff5d39507bf33884e22987f6bc2fa3a2e4f362a9/app/models/db_models.py)
- [Backend API routes](https://github.com/OUJAI/oujai-backend/blob/ff5d39507bf33884e22987f6bc2fa3a2e4f362a9/app/main.py)
- [Initial Backend migration](https://github.com/OUJAI/oujai-backend/blob/ff5d39507bf33884e22987f6bc2fa3a2e4f362a9/alembic/versions/cc0b9e7f9fa6_create_initial_oujai_operational_schema.py)
- [Existing append-only migration](https://github.com/OUJAI/oujai-backend/blob/ff5d39507bf33884e22987f6bc2fa3a2e4f362a9/alembic/versions/9d12c4a7f6b1_enforce_append_only_bed_audit.py)

## 3. Target-to-current mapping

| Current Backend table/model | Approved target table(s) | Main difference / required work |
|---|---|---|
| `users` / `User` | `app_user`, `role` | UUID ID becomes integer identity; username/password_hash/role/assigned_department model differs from name/email/password_hash/role_id; department assignment is not a column in target app_user and needs an agreed authorization mapping. |
| `synthetic_episodes` / `SyntheticEpisode` | `patient`, `visit` | Split patient identity from visit lifecycle; episode_id and acuity_level have no direct target columns; synthetic_patient_code maps conceptually to display_code; age_bracket may map to age_group after vocabulary approval. |
| `beds` / `Bed` | `department`, `room`, `bed` | String IDs such as ER-01 become integer identity; department moves from bed to room → department relationship; room_code and map coordinates are not in target bed table; sensor fields and active_episode_id are not in target. |
| `bed_state_transitions` / `BedStateTransition` | `bed_status_history` and possibly `audit_log` | New history has old_status/new_status/changed_at; old model also records trigger_source and actor_user_id. Decide which event details belong in history vs audit_log. |
| `patient_transfers` / `PatientTransfer` | `patient_transfer` | Plural table name becomes singular; episode_id becomes visit_id; department columns are not stored directly; target adds status and nullable source/destination references. |
| `telemetry_events` / `TelemetryEvent` | No direct target table | Physical IoT/MQTT is retired from active MVP-1. Preserve repository history; decide whether the legacy table is excluded from the target operational schema or retained only in a separate historical migration/archive context. |
| `operational_alerts` / `OperationalAlert` | `alert` | Target alert is not bed-bound; severity/status vocabularies differ; acknowledgement fields are not direct target columns; target has optional user_id. |
| `bed_demand_forecasts` / `BedDemandForecast` | No direct target table | Forecast persistence is absent from the approved 13-table SQL. Decide whether forecasts are served from Data Science artifacts/API or need a separately approved schema extension; do not silently re-add a 14th table. |

This table is a conceptual mapping, not permission to copy data or infer one-to-one field equivalence.

## 4. High-impact compatibility decisions

### 4.1 IDs and references
- Current Backend uses UUID user IDs and string bed IDs.
- Target schema uses integer identity keys for users, beds, rooms, departments, visits, patients, and related entities.
- API-facing identifiers may remain opaque strings if the Backend maps them safely, but this must be specified explicitly.
- Migration must rebuild foreign-key relationships consistently; changing only primary-key columns is insufficient.

### 4.2 Department scope and RBAC
- Current Backend stores `assigned_department` directly on `users`.
- Target schema links `app_user` to `role`, but does not include an assigned-department column or user-department association table.
- **Decision approved by the project owner:** preserve department-level authorization in MVP-1 without changing the approved 13-table schema. Use the role names `ER_OPERATOR`, `ICU_OPERATOR`, and `GW_OPERATOR`, each mapped in Backend policy to exactly one canonical department (`ER`, `ICU`, `GW`). Keep `ADMIN` as a separately permission-gated hospital-wide role.
- Backend must validate role names against an explicit allowlist and derive scope from the authenticated database role; never accept role or department scope from request payloads. Unknown or unmapped roles fail closed.
- Do not add `assigned_department` or a user-department association table unless a separate schema change is approved.

### 4.3 Bed states
- Current Backend values: `AVAILABLE`, `OCCUPIED`, `RESERVED`, `CLEANING`, `MAINTENANCE`.
- Updated approved target SQL values (owner-approved 2026-12-16): `Available`, `Reserved`, `Occupied`, `Unavailable`, `CLEANING`, `MAINTENANCE`.
- `CLEANING` and `MAINTENANCE` are retained as distinct target values in both `bed.status` and `bed_status_history.new_status`; do not collapse them into `Unavailable`.
- Define the API/persistence mapping and transition matrix before changing endpoint behavior.

### 4.4 Audit and history
- Existing Backend protects `bed_state_transitions` with a PostgreSQL trigger.
- Target schema has `bed_status_history` and `audit_log`, but the supplied SQL does not add append-only triggers.
- Recreate database-level protections for both target tables, define runtime privileges, and test UPDATE/DELETE rejection using the actual application database role.
- Preserve actor and trigger/source information in the appropriate approved record(s); do not lose audit context during migration.

### 4.5 Room and map data
- Target schema introduces required `room` rows and requires every bed to reference a room.
- Current Backend bed records have nullable `room_code` and coordinates but no Room entity.
- Room codes, floors, and bed-to-room mapping must be defined in synthetic seed data. Do not fabricate floor/coordinate assignments.

### 4.6 Forecast storage
- Current Backend has `bed_demand_forecasts`; target 13-table SQL does not.
- Forecasting remains in project scope, but its persistence/serving path is not decided by the physical schema alone.
- Keep forecast API/data integration separate until the team decides whether to store forecast rows elsewhere or approve a schema extension.

## 5. Required migration workstreams

| Order | Workstream | Deliverable | Acceptance evidence |
|---:|---|---|---|
| 1 | Contract decisions | ID mapping, department-scope model, status mapping, audit/history split, forecast storage decision | Approved decision/contract updates |
| 2 | Database migration design | Alembic upgrade/downgrade plan from current schema to target | Migration review and clean PostgreSQL 16 test |
| 3 | ORM alignment | SQLAlchemy models for all approved target tables | Metadata matches DDL; model tests pass |
| 4 | Seed data | Departments, rooms, 30 beds, roles, demo users, synthetic patients/visits | Repeatable seed; exact 30-bed distribution |
| 5 | Domain services | Reservation, assignment, transfer, discharge, alert, and bed-state lifecycle | Unit + PostgreSQL integration tests |
| 6 | Security | RBAC mapping, least privilege, append-only history/audit, atomic writes | Permission tests and mutation-rejection tests |
| 7 | API compatibility | DTO mapping and endpoint behavior against target entities | OpenAPI and API contract tests |
| 8 | Client integration | Web/Mobile consume stable API DTOs | Cross-client acceptance tests |
| 9 | Data Science integration | Synthetic dataset and forecast exchange/serving contract | Reproducible pipeline/integration test |
| 10 | Release validation | Clean Compose bootstrap and full regression | CI evidence, test report, known gaps |

## 6. Migration safety requirements

- Do not overwrite the existing Alembic history or run the target SQL on a database containing the current Backend schema without a reviewed migration.
- Keep the existing main branch and working database recoverable until migration acceptance.
- Test upgrade from a clean current-schema database and bootstrap from a clean target-schema database.
- Define backup/restore and rollback procedures before any shared environment migration.
- Preserve only synthetic records that have a defined target mapping; record excluded/retired telemetry and forecast data handling.
- Validate row counts, foreign keys, uniqueness, allowed status values, and canonical bed inventory after migration.
- Run authorization, concurrency, transaction atomicity, and append-only tests against PostgreSQL 16.
- Never copy real patient data into migration fixtures or logs.

## 7. Immediate next actions

1. Database + Backend: agree on department assignment and role mapping.
2. Database + Backend + Frontend: agree on bed-state vocabulary and client-facing IDs.
3. Backend + Database: decide where actor/source metadata is stored across `bed_status_history` and `audit_log`.
4. Data Science + Backend: decide forecast storage/serving without silently changing the approved 13-table schema.
5. Database: publish a migration proposal and deterministic target seed.
6. Backend: implement the target models and migration on a dedicated feature branch, not directly on `main`.
7. Frontend: wait for the API DTO mapping; do not bind UI components directly to SQL column names.

## 8. Completion definition

Database alignment is complete only when the approved schema, ORM metadata, Alembic migrations, seed data, API DTOs, security invariants, PostgreSQL integration tests, and Web/Mobile consumers all agree. A passing unit-test suite alone is not sufficient.
