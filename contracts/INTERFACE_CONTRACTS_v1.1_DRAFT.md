# OUJAI — Cross-Repository Interface Contracts

> **Version:** 1.1-draft  
> **Status:** Proposed for team review. This draft does not become active until the Pull Request is reviewed and merged.  
> **Current baseline:** v1.0 remains published until v1.1 is approved.

## 1. Purpose and authority

OUJAI (Integrated Hospital Operations Digital Twin) is an academic operational digital twin for one hospital branch. It models bed readiness, synthetic admissions/transfers/discharges, operational alerts, analytics, and synthetic demand forecasts. It is not a clinical decision-support system.

This repository is the source of truth for interfaces shared by backend, web, mobile, data science, and infrastructure. Downstream implementation changes must follow an approved contract.

## 2. Data and privacy boundary

- All development, testing, demonstration, and evaluation data must be synthetic.
- Real patient names, identifiers, contact details, medical record numbers, diagnoses, clinical notes, and real hospital records are prohibited.
- Use pseudonymous identifiers such as PAT-SYN-00042 and EPI-SYN-2026-0001.
- OUJAI does not diagnose, triage clinically, prescribe, or recommend treatment.
- Every forecast and dashboard must disclose that results use synthetic operational data and are not clinically validated.
- A future real-data pilot is out of scope unless ADR-008 prerequisites are met, including institutional approval, legal/data-protection review, and security controls.

## 3. Canonical MVP-1 inventory

The current MVP-1 baseline is **30 beds**:

| Department | Code | Capacity | Canonical IDs |
|---|---:|---:|---|
| Emergency Department | ER | 10 | ER-01 … ER-10 |
| Intensive Care Unit | ICU | 8 | ICU-01 … ICU-08 |
| General Ward | GW | 12 | GW-01 … GW-12 |
| **Total** | | **30** | |

A 60-bed / two-floor expansion has appeared in planning material, but is **not adopted** by this draft. Capacity, department distribution, floor assignment, identifiers, and migration strategy require a separate approved decision before implementation changes.

## 4. Operational bed-state contract

The authoritative bed state is staff-controlled and persisted by the backend. MVP states:

- AVAILABLE
- RESERVED
- OCCUPIED
- CLEANING
- MAINTENANCE

Mandatory invariants:

1. Only an authenticated and authorized backend operation may change an operational bed state.
2. The backend derives the acting user and role from verified authentication context. Clients must never submit an authoritative actor_role, actor_user_id, or equivalent privilege field.
3. Every transition is validated against an approved state-transition matrix.
4. Concurrent changes to one bed must be serialized at database level; an application-level read/modify/write without row locking or an equivalent concurrency guard is insufficient.
5. The bed update and its audit event must commit or roll back together.
6. Audit records capture actor, UTC timestamp, bed, previous state, new state, and source/reason where applicable. Application code alone does not make an audit table immutable; database permissions and/or triggers must enforce append-only behavior.
7. The server remains authoritative for permissions, transition validity, and actor identity.

The complete allowed-transition matrix and role-to-action matrix remain open review items and must be finalized before the related endpoint is declared stable.

## 5. Telemetry and IoT scope decision

**Physical IoT pressure sensors, MQTT ingestion, Mosquitto, and the MQTT simulator are retired from the current project scope.**

- Operational bed state is managed through staff workflows and synthetic operational events.
- The backend must not depend on an MQTT broker or physical sensor to start or operate MVP-1.
- The existing oujai-iot-simulator repository and MQTT code are retained as historical work until the team separately approves archival or removal. They are not active runtime dependencies.
- Existing telemetry endpoints, MQTT schemas, simulator payloads, and Mosquitto services are legacy interfaces and must not be extended as part of the current MVP.
- Do not delete historical data or repository history as part of this contract update.

## 6. MVP-1 API and client communication

### 6.1 Transport

- MVP-1 uses authenticated REST/JSON APIs.
- Web and mobile clients use polling or explicit refresh for operational updates.
- WebSockets are deferred to GP II. No MVP-1 client may depend on a WebSocket event for correctness.
- MQTT is not part of the active MVP-1 integration path.

### 6.2 Existing backend routes observed in the current implementation

These entries describe the current implementation surface, not a claim that all business requirements are complete:

| Method | Route | Current purpose | Contract status |
|---|---|---|---|
| GET | /api/v1/health | Service health and inventory summary | Existing; reports database-backed state |
| POST | /api/v1/auth/token | Exchange credentials for bearer access token | Existing |
| GET | /api/v1/beds | Read bed inventory and operational states | Existing; department-scoped |
| PATCH | /api/v1/beds/{bed_id}/state | Request an operational bed-state transition | Existing; actor derived from authenticated user |
| POST | /api/v1/telemetry/ingest | Legacy telemetry ingestion | Retired; responds 410 |

The observed login route is /api/v1/auth/token. The legacy v1.0 /api/v1/auth/login path is not the current implementation path. No /auth/me, departments, directory, map/status, patient-flow, KPI, alerts, episode, or forecast route was verified in the inspected app/main.py.

### 6.3 Proposed MVP-1 endpoint scope

The detailed DTOs, examples, query parameters, status semantics, and acceptance gates are maintained in [MVP-1 API Specification v1.1 Draft](MVP1_API_SPECIFICATION_v1.1_DRAFT.md).

| Priority | Method | Proposed path | Status |
|---|---|---|---|
| P0 | GET | /api/v1/auth/me | Proposed |
| P0 | GET | /api/v1/departments | Proposed |
| P0 | GET | /api/v1/directory/rooms | Proposed |
| P0 | GET | /api/v1/map/status | Proposed |
| P1 | GET | /api/v1/patient-flow | Proposed; transfer visibility approval required |
| P1 | POST | /api/v1/episodes/admit | Proposed; lifecycle/permission approval required |
| P1 | POST | /api/v1/episodes/{episode_id}/transfer | Proposed; lifecycle/permission approval required |
| P1 | POST | /api/v1/episodes/{episode_id}/discharge | Proposed; lifecycle/permission approval required |

P0 is the minimum directory/map integration slice. P1 must not be implemented until the episode lifecycle and role-to-action rules are approved. Proposed contracts are not evidence of implemented endpoints.

## 7. Authentication and authorization

- Protected endpoints require a verified server-side identity.
- Roles and permissions are enforced by the backend, not merely by hiding UI controls.
- The client must not choose its role or claim an identity through request-body fields.
- Current code contains ADMIN, BED_MANAGER, NURSE, DOCTOR, and VIEWER role keys. User-facing labels may differ; API values must be normalized and approved.
- A non-ADMIN user must have a valid assigned department. Missing or invalid assignment fails closed.
- Cross-department bed access returns 404 to avoid disclosing resource existence; permission failures return 403.
- Effective permissions in any profile response are computed by the backend from the persisted user role.

The exact transition-specific permission matrix remains an approval gate. Generic beds:write must not be treated as blanket authorization for admission, transfer, discharge, or every possible state transition.

## 8. Forecasting interface and academic validity

### GP I / MVP-1

- Forecast target: hourly department-level occupancy / bed demand for the next **24 hours**.
- Evaluation comparison: Ridge_Lag24_48_168_Cyclical versus SeasonalNaive_168h.
- Report MAE and RMSE.
- MAPE must be null when actual occupancy is zero under the agreed zero-denominator rule; do not emit infinity or a misleading percentage.
- Forecast outputs include generation time, target time, department, prediction, model identifier, and synthetic-data disclaimer. Exact JSON field names must be frozen in a dedicated forecast schema before integration.

### GP II

- Extend to **24–72 hours** only after the GP II model and output schema are approved.
- Candidate models and confidence intervals must be recorded with reproducible evaluation evidence.
- Synthetic evaluation validates pipeline mechanics only; it does not establish clinical validity or real-hospital predictive performance.

## 9. Audit and operational event contract

- Operational state changes are auditable events, not silent field overwrites.
- State mutation and audit write are one database transaction.
- Audit history is append-only for application roles; corrections are represented by new events, not editing or deleting earlier events.
- Audit timestamps are UTC and server-generated.
- Actor identity comes from verified authentication context, never a client-supplied actor field.

## 10. Versioning and change control

1. Update this repository first for cross-repository interface changes.
2. Link downstream implementation PRs to the approved contract PR.
3. Do not merge producer/consumer code that relies on an unapproved contract.
4. Mark a contract version active only after review and merge.
5. Record breaking changes, migration steps, and affected repositories in the PR description.

## 11. Open decisions before final approval

- 60-bed / two-floor topology: explicitly outside MVP-1 until separately approved.
- Final RBAC permission matrix and role naming.
- Complete bed-state transition matrix and episode assignment rules.
- Department directory visibility for department-scoped users.
- Room-code convention and whether a dedicated Room table is required.
- Patient-flow visibility and transfer wait-time definition.
- Polling cadence and whether legacy sensor_state remains in MVP-1 DTOs.
- Error envelope standard and exact OpenAPI schemas.
- Whether the historical IoT simulator repository is archived, retained read-only, or repurposed. This draft authorizes no destructive action.

## 12. Related decisions

- ADR-003: REST polling in MVP-1; WebSockets deferred to GP II.
- ADR-006: Staff-controlled operational states; physical IoT/MQTT retired from current scope.
- ADR-007: Synthetic 24-hour forecast evaluation and zero-safe MAPE handling.
- ADR-008: Security and governance prerequisites for any future real-data pilot.

## 13. Integration readiness

The proposed cross-client validation sequence and acceptance tests are maintained in [MVP-1 Integration Readiness & Test Plan](../governance/INTEGRATION_READINESS_TEST_PLAN_v1.1_DRAFT.md). The plan distinguishes verified current backend routes from proposed routes and does not mark work complete without test evidence.
