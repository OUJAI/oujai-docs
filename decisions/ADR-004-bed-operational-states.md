# ADR-004: Extend Bed Operational States

- **Status:** Accepted by project owner; cross-team review pending
- **Date:** 2026-12-16
- **Scope:** OUJAI MVP-1 physical database contract and Backend integration

## Context

The legacy backend operational-state model already includes `CLEANING` and `MAINTENANCE`. The approved 13-table physical schema initially allowed only `Available`, `Reserved`, `Occupied`, and `Unavailable` for current bed state and bed status history. This mismatch prevents the new implementation from representing the existing operational lifecycle faithfully.

## Decision

Extend both physical constraints to accept exactly these six bed states:

- `Available`
- `Reserved`
- `Occupied`
- `Unavailable`
- `CLEANING`
- `MAINTENANCE`

Apply the same allowed-value set to `bed.status` and `bed_status_history.new_status`. Preserve the uppercase literals `CLEANING` and `MAINTENANCE` to remain compatible with the legacy operational-state values.

## Consequences

- The schema remains at 13 tables; no table, column, key, or relationship is added or removed.
- Backend enums, ORM check constraints, API validation/serialization, seed data, and tests must use the same six-value set.
- A forward-only migration is required for databases already created from the four-state DDL; do not rewrite or discard existing Alembic history.
- Existing bed records retain their current statuses. No automatic conversion to either new state is performed.
- The Data Dictionary and Database Integration Contract must be synchronized before the schema change is considered fully documented.
- Web and Mobile owners must review status display and filtering behavior before release.

## Validation gates

1. Apply the updated DDL to a clean PostgreSQL 16 database.
2. Verify all six states are accepted by both constraints.
3. Verify an unsupported seventh value is rejected by both constraints.
4. Apply the forward migration to a database created from the previous four-state schema and verify existing data is preserved.
5. Run Backend PostgreSQL integration tests and cross-client API contract tests.
6. Complete Database, Backend, and Frontend review before merging the schema change.
