# OUJAI Database Design Decision Record

> **Decision ID:** DB-001  
> **Version:** 1.0  
> **Status:** Approved project design; implementation and cross-repository integration continue  
> **Decision scope:** Physical relational database model for OUJAI IHODT

## 1. Decision

The project adopts the 13-table schema defined in `OUJAI/oujai-data-science/IHODT_database_schema.sql` as the approved database design.

This is an independent, project-level database design. It is not required to preserve the names, identifiers, or table layout of the earlier Backend database model. The approved design is the target that Database and Backend implementation must align to, while Frontend consumes the agreed API representation.

Database, Backend, and Frontend are joint integration stakeholders. Changes affecting shared behavior require coordinated review; no team should independently redefine the model or its public API mapping.

## 2. Authoritative artifacts

| Artifact | Location | Role |
|---|---|---|
| SQL schema | [IHODT_database_schema.sql](https://github.com/OUJAI/oujai-data-science/blob/451ad9c2a42579e34ed699e9d51f012a3cffb1d2/IHODT_database_schema.sql) | Physical schema source of truth |
| ERD | [IHODT_erd.html](https://github.com/OUJAI/oujai-data-science/blob/451ad9c2a42579e34ed699e9d51f012a3cffb1d2/IHODT_erd.html) | Visual representation |
| Data dictionary | [DATABASE_DATA_DICTIONARY.md](DATABASE_DATA_DICTIONARY.md) | Column-level documentation |
| Integration contract | [DATABASE_INTEGRATION_CONTRACT.md](DATABASE_INTEGRATION_CONTRACT.md) | Team boundaries and workflow rules |

Schema source commit: `451ad9c2a42579e34ed699e9d51f012a3cffb1d2`.

## 3. Adopted model

The schema contains 13 tables:

- `department`, `room`, `bed`
- `patient`, `visit`, `bed_reservation`, `bed_assignment`, `patient_transfer`
- `bed_status_history`
- `role`, `app_user`
- `audit_log`, `alert`

The model covers hospital structure, synthetic patient visits and bed flow, bed status history, application roles/users, audit events, and operational alerts.

## 4. Project constraints retained

The database design is used within the OUJAI project boundary:

- One secondary-care hospital branch for MVP-1.
- 30 beds: ER=10, ICU=8, General Ward=12.
- Synthetic operational data only; no real patient PII/PHI or real medical records.
- No diagnosis, clinical decision support, clinical triage, or treatment recommendations.
- PostgreSQL 16; local Docker Compose is the target deployment environment.
- REST/JSON polling for MVP-1; WebSockets are deferred to GP II.
- Physical IoT/MQTT is not an active MVP-1 dependency.

## 5. Validation record

The project owner confirms that the schema was tested collaboratively in the working session before this documentation task. The detailed reproducible test report (commands, database version, assertions, and result log) has not yet been attached to this repository and remains a documentation/evidence follow-up.

The Data Science CI workflow success must not be treated by itself as proof that this SQL file was executed against PostgreSQL; the SQL schema test evidence should be recorded separately.

## 6. Compatibility and migration policy

- The new schema is the target design; it is not a proposal to be reconciled back into the earlier Backend table names.
- Backend ORM models, repositories, migrations, seed data, and APIs must be aligned to this approved model.
- Existing backend behavior and previously tested security controls must be preserved where applicable, but their table/column assumptions must be reimplemented against the adopted schema.
- No destructive migration or deletion of existing data/history is authorized by this decision alone.
- The API contract remains a separate artifact. Database column names do not automatically become API field names.
- Frontend and Backend owners must agree on stable client-facing IDs, DTO fields, status mappings, error semantics, and authorization behavior.

## 7. Known implementation controls not fully represented in current DDL

The approved schema is the target physical design. The following required controls must be implemented and tested as part of database/backend integration:

1. No overlapping active bed assignments or conflicting active reservations.
2. Consistent visit, reservation, assignment, transfer, and bed-status lifecycle transitions.
3. Atomic writes across operational state, assignment/transfer records, bed history, and audit events.
4. Database-level append-only protection for `audit_log` and `bed_status_history`.
5. Canonical 30-bed synthetic seed inventory.
6. Least-privilege runtime database roles and protected credentials.
7. Synthetic-only patient data validation and safe audit logging.

These controls do not change the approved table design; they define implementation and test obligations. Any required DDL extension must be proposed through a reviewed migration.

## 8. Consequences

### Positive
- One agreed database model for the three application teams.
- Explicit separation between persistence schema and API contracts.
- Clear implementation path for patient visits, reservations, assignments, transfers, history, users, audit, and alerts.

### Required work
- Align Backend ORM and Alembic migrations to all 13 tables.
- Build deterministic synthetic seed data for the canonical inventory.
- Implement missing database constraints/triggers and lifecycle rules through reviewed migrations.
- Update API specification and Web/Mobile DTO integration against the approved model.
- Publish reproducible PostgreSQL validation evidence.

## 9. Review ownership

Database, Backend, and Frontend owners review changes to the shared data model and integration behavior. Project documentation maintains this decision record and the linked dictionary/contract. Data Science maintains the authoritative SQL/ERD artifacts unless repository ownership is changed by the project.
