# OUJAI MVP-1 API Specification — Proposal

> Status: Proposed for review with Contract v1.1. Not an implementation claim and not active until approved and merged.
> Scope: One branch, 30 synthetic beds, REST/JSON, authenticated clients, polling/refresh. No WebSocket or MQTT dependency.

## 1. Normative constraints
- Synthetic data only. Never expose real patient identifiers, names, diagnoses, notes, or hospital records.
- Canonical capacity is ER=10, ICU=8, GW=12 (30 total). A 60-bed/two-floor topology is not approved.
- Backend is authoritative for identity, role, department scope, state transitions, and audit.
- Non-ADMIN users are restricted to their assigned department. Missing/invalid assignment fails closed. Cross-department resources return 404.
- Bed mutation and audit insertion are one transaction; concurrent mutation is serialized at database level.
- MVP-1 uses REST polling or explicit refresh. WebSockets are GP-II deferred; MQTT is retired from active scope.
- Timestamps are RFC 3339 UTC strings.

## 2. API conventions
Base URL: /api/v1. Append relative paths below exactly once.
Protected routes require Authorization: Bearer <access_token>.
Content type: application/json.
Proposed common error body:
```json
{"detail":"Human-readable, non-sensitive explanation."}
```
Status semantics: 400 invalid operation; 401 missing/invalid/expired credentials; 403 authenticated but unauthorized or invalid department assignment; 404 absent or out-of-scope resource; 409 conflict; 422 schema validation; 503 required dependency unavailable.
Current FastAPI code uses the detail shape for observed routes. A new error envelope must not be introduced silently.

## 3. Existing implementation surface (verified from backend main branch)
| Method | Relative path | Status | Notes |
|---|---|---|---|
| GET | /health | Implemented | DB-backed health and department counts |
| POST | /auth/token | Implemented | Username/password; returns bearer token, expiry seconds, role |
| GET | /beds | Implemented | Authenticated; ADMIN hospital-wide, others department-scoped |
| PATCH | /beds/{bed_id}/state | Implemented | Authenticated; target_state and optional episode_id |
| POST | /telemetry/ingest | Retired response | Deprecated route returns 410; not active integration |

Important: the observed login path is /auth/token, not the legacy /auth/login. No verified /auth/me, directory, map, patient-flow, KPI, alerts, episode, or forecast route was found in inspected app/main.py.

## 4. Proposed endpoint catalog
| Priority | Method + path | Purpose | Scope / permission | Status |
|---|---|---|---|---|
| P0 | GET /auth/me | Current profile and effective permissions | Authenticated; assigned scope | Proposed |
| P0 | GET /departments | Canonical department directory and capacity | Authenticated; visibility policy to approve | Proposed |
| P0 | GET /directory/rooms | Room/bed directory for map navigation | beds:read; department-scoped | Proposed |
| P0 | GET /map/status | Current 30-bed map state and coordinates | beds:read; department-scoped | Proposed |
| P1 | GET /patient-flow | Aggregated synthetic transfers and flow | Read permission; both transfer ends scoped | Proposed |
| P1 | POST /episodes/admit | Create synthetic episode and assign bed | episodes:write; lifecycle approval required | Proposed |
| P1 | POST /episodes/{episode_id}/transfer | Transfer episode between beds | episodes:write; source and destination authorization | Proposed |
| P1 | POST /episodes/{episode_id}/discharge | Discharge episode and release bed | Explicit discharge permission required | Proposed |

P0 is the minimum map/directory integration slice. P1 depends on approved episode lifecycle and role-to-action matrix; do not implement semantics by guessing.

## 5. DTO proposals

### GET /auth/me
```json
{
  "user_id": "2f9d8a17-0f8a-4a75-9e3f-8f45b2f4e810",
  "username": "demo_er_viewer",
  "role": "VIEWER",
  "assigned_department": "ER",
  "permissions": ["beds:read", "forecasts:read"]
}
```
Synthetic example only. Never return password hashes or token secrets. Permissions are computed server-side from the persisted role.

### GET /departments
```json
{
  "items": [
    {"code": "ER", "name": "Emergency Department", "capacity": 10},
    {"code": "ICU", "name": "Intensive Care Unit", "capacity": 8},
    {"code": "GW", "name": "General Ward", "capacity": 12}
  ],
  "total": 3
}
```
A department-scoped user should receive only their assigned department unless hospital-wide static-directory visibility is explicitly approved. Capacity is canonical configuration, not live occupancy.

### GET /directory/rooms
Optional query: department=ER|ICU|GW. Server intersects the filter with authenticated scope; it never widens access.
```json
{
  "items": [
    {
      "department": "ER",
      "room_code": "ER-ROOM-01",
      "beds": [{"bed_id": "ER-01", "pos_x": 2.0, "pos_y": 0.0, "pos_z": 2.0}]
    }
  ],
  "coordinate_system": "local_cartesian"
}
```
This is a proposal, not a statement that a Room table exists. Current Bed model has nullable room_code and pos_x/pos_y/pos_z; no separate Room entity or approved floor metadata was verified. Until room codes are populated and naming approved, return no fabricated room/floor assignments.

### GET /map/status
Optional query: department=ER|ICU|GW.
```json
{
  "generated_at_utc": "2026-12-11T12:00:00Z",
  "inventory": {"total": 30, "ER": 10, "ICU": 8, "GW": 12},
  "items": [{
    "bed_id": "ER-01",
    "department": "ER",
    "room_code": null,
    "position": {"x": 2.0, "y": 0.0, "z": 2.0},
    "operational_state": "AVAILABLE",
    "sensor_state": "EMPTY_SIGNAL",
    "active_episode_id": null,
    "updated_at": "2026-12-11T11:59:00Z"
  }]
}
```
Must read PostgreSQL Bed rows, not an in-memory default. For department-scoped users, both items and inventory are scoped; do not leak hospital-wide totals. States: AVAILABLE, RESERVED, OCCUPIED, CLEANING, MAINTENANCE. Sensor state must never drive operational state. Whether sensor_state remains in MVP-1 DTOs requires approval.

### GET /patient-flow
Proposed query: from_utc and to_utc (required RFC 3339 UTC), optional department, optional group_by=department.
```json
{
  "from_utc": "2026-12-01T00:00:00Z",
  "to_utc": "2026-12-08T00:00:00Z",
  "groups": [{
    "from_department": "ER",
    "to_department": "ICU",
    "transfer_count": 4,
    "mean_wait_minutes": 37.5
  }],
  "total_transfers": 4
}
```
Aggregate synthetic PatientTransfer records only. Mean wait uses completed_at minus requested_at for completed transfers; return null when there are no completed samples. Department-scoped users may see only transfers whose source AND destination are in their scope. Do not include synthetic patient codes or episode IDs.

## 6. Existing bed DTOs

### GET /beds
Observed item:
```json
{
  "bed_id": "ER-01",
  "department": "ER",
  "operational_state": "AVAILABLE",
  "sensor_state": "EMPTY_SIGNAL",
  "active_episode_id": null,
  "pos_x": 2.0,
  "pos_y": 0.0,
  "pos_z": 2.0
}
```
Returns a list. Department filtering is derived from authenticated user; clients cannot widen scope with query parameters.

### PATCH /beds/{bed_id}/state
Request:
```json
{"target_state":"CLEANING","episode_id":null}
```
No actor role, actor ID, or department is accepted from the client. Backend derives actor from bearer token. Current endpoint requires beds:write; final transition-specific role matrix remains an approval gate. A 404 means absent or inaccessible; clients must not enumerate bed IDs.

## 7. Polling proposal
- Initial load: fetch /auth/me, then required directory/map/bed data.
- A 10–15 second refresh cadence for the live bed board is a proposal, not a server guarantee; approve with team and profile backend load.
- Keep one in-flight request per resource; ignore stale responses after navigation.
- On 401 clear local session; on 403 show permission/assignment error; on 404 show unavailable resource without probing alternate IDs.
- Back off on repeated 5xx; no WebSocket fallback in MVP-1.

## 8. Approvals required before implementation
1. Static department directory visibility: hospital-wide or department-scoped.
2. Room-code convention and whether a Room table is required.
3. Patient-flow visibility and wait-time definition.
4. Role-to-action and bed-transition matrices, especially Nurse/Doctor/Bed Manager.
5. Polling cadence and sensor_state inclusion.
6. Error envelope standard.
7. Final route names and DTO field names.

## 9. Endpoint acceptance gates
- OpenAPI exposes agreed paths, parameters, DTOs, and response codes.
- Authentication and department scope tested for every role.
- Cross-department IDs return 404; invalid/missing non-admin assignment fails closed.
- Responses are database-backed; synthetic-only boundary preserved.
- Unit and PostgreSQL integration tests pass.
- Web and Mobile consume the same schemas without client-invented fields.
