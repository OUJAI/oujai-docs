# ADR-005: Approve MVP-1 Bed Lifecycle Transition Policy

- **Status:** Accepted by project owner; cross-team review pending
- **Date:** 2026-12-16
- **Scope:** OUJAI MVP-1 Backend lifecycle behavior over the approved 13-table physical schema
- **Related:** ADR-004 (six physical bed states), Database Integration Contract, Backend PR #7

## Context

ADR-004 aligned the approved physical database constraints with six operational bed states. A shared set of allowed values is not sufficient to prevent invalid operational transitions or inconsistent combinations of bed, visit, reservation, assignment, history, and audit records.

The project owner approved a specific bed lifecycle transition matrix and the related transactional invariants for MVP-1.

## Decision

Adopt the following transition matrix as the official MVP-1 bed lifecycle policy:

| Current state | Allowed next states |
|---|---|
| Available | Reserved, Occupied, CLEANING, MAINTENANCE, Unavailable |
| Reserved | Occupied, Available |
| Occupied | CLEANING |
| CLEANING | Available, MAINTENANCE, Unavailable |
| MAINTENANCE | Available, Unavailable |
| Unavailable | Available, MAINTENANCE |

Preserve the exact uppercase literals CLEANING and MAINTENANCE.

## Required lifecycle invariants

1. **Available → Reserved:** requires an existing Admitted visit and creates a matching Reserved bed_reservation.
2. **Available → Occupied:** requires an Admitted visit, no active reservation for the bed or visit, creates a bed_assignment, and changes the visit to In-Bed.
3. **Reserved → Occupied:** requires the matching active reservation for the same bed and visit, marks it Fulfilled, creates the assignment, and changes the visit to In-Bed.
4. **Reserved → Available:** requires the matching active reservation and Admitted visit; the reservation must be cancelled before the bed is released.
5. **Occupied → CLEANING:** requires the matching In-Bed visit and active assignment; closes the assignment and records the visit outcome as Discharged or Transferred. Discharged sets discharge_time. Transferred requires a matching Completed patient_transfer record from the source bed.
6. Every accepted state change updates bed.status and appends bed_status_history and audit_log in the same database transaction. Any failure rolls the entire transaction back.
7. Backend derives the actor and department scope from authenticated database role. Client-supplied department/role values are never trusted.
8. PostgreSQL service operations lock the bed row and, where applicable, the visit row using SELECT FOR UPDATE.

## API and implementation boundary

The controlled Backend operation is:

- POST /api/v1/approved/beds/{bed_id}/transition

The request uses target_status and conditionally visit_id and visit_outcome. A generic state PATCH that bypasses reservation/visit/assignment validation is not accepted for the approved schema.

The backend implementation is tracked in [OUJAI/oujai-backend PR #7](https://github.com/OUJAI/oujai-backend/pull/7), with the policy/API details in docs/APPROVED_BED_LIFECYCLE_POLICY.md. The PR remains open for cross-team review and is not a deployed release.

## Consequences and explicit follow-up work

- No physical schema table, column, key, or relationship is added or removed by this decision.
- Web and Mobile remain read-only until the Backend endpoint and contract are reviewed and adopted by the client teams.
- Reservation expiry scheduling is not implemented by this decision.
- A dedicated transfer command/endpoint remains separate; a source-bed release with Transferred outcome requires an already completed transfer record.
- The approved schema does not independently enforce non-overlapping assignment periods. Service-level row locks protect service-mediated operations; a separately reviewed database integrity strategy and concurrency test coverage remain required before claiming complete concurrency hardening.
- Remaining visit, transfer, and alert lifecycle matrices are separate decisions/work items.

## Validation gates

1. Verify the exact transition matrix in backend policy tests.
2. Verify reservation → occupancy → discharge/cleaning updates visit, reservation, assignment, bed, history, and audit atomically.
3. Verify invalid transitions and department-scope violations are rejected without partial writes.
4. Verify the PostgreSQL runtime role can perform only the required column-scoped writes.
5. Verify append-only history/audit protections using PostgreSQL.
6. Complete Database, Backend, Web, and Mobile review before release.
