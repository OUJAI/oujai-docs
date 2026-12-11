# OUJAI MVP-1 Integration Readiness & Test Plan

> Status: Proposed execution plan. Not evidence that listed tests have run.
> Target: Backend ↔ Web ↔ Mobile integration for the 30-bed synthetic MVP-1.

## 1. Release boundary
- One branch; ER=10, ICU=8, GW=12; total 30.
- Synthetic data only; no real patient PII/PHI or clinical records.
- REST/JSON with polling or explicit refresh. WebSockets are GP-II deferred.
- Physical IoT, MQTT, Mosquitto, and simulator are not active MVP-1 dependencies.
- No 60-bed/two-floor expansion without separate approval.

## 2. Workstreams and exit conditions
| Workstream | Contributors | Deliverable | Exit condition |
|---|---|---|---|
| Contract governance | Docs + Backend + Web + Mobile | Approved v1.1 DTOs | PR merged; downstream PRs link to it |
| Backend API | Backend | Auth/me, directory, map/status, approved patient-flow | OpenAPI and DB-backed tests |
| Web | Web | Shared API client, login/session, map/bed board | Approved DTOs; no mock-only success path |
| Mobile | Mobile | Runnable Flutter app, auth/session, department-scoped views | Same DTOs and role scope |
| Synthetic fixtures | Backend + DS | Reproducible synthetic beds/episodes/transfers | No real data; stable seed |
| Local integration | Infrastructure + all | Compose smoke test | Fresh environment reaches healthy API and clients connect |
| Evidence | All | Test report and known gaps | Claims linked to CI/runtime evidence |

## 3. Critical path
1. Review and approve Contract v1.1 and API DTOs.
2. Approve role-to-action and bed-transition matrices.
3. Implement backend P0: /auth/me, /departments, /directory/rooms, /map/status.
4. Add PostgreSQL tests for role and department isolation.
5. Implement Web API client and connect login, bed board, map.
6. Make Mobile runnable; implement API client/auth and approved bed workflows.
7. Implement patient-flow aggregation only after transfer lifecycle and visibility approval.
8. Run fresh Compose smoke test and cross-client acceptance.
9. Freeze release candidate with evidence and known limitations.

## 4. Backend test matrix
| ID | Scenario | Expected |
|---|---|---|
| AUTH-01 | No bearer token on protected endpoint | 401 |
| AUTH-02 | Invalid/expired token | 401 |
| AUTH-03 | Inactive user token | 401 |
| AUTH-04 | Valid token | 200; server-derived profile |
| RBAC-01 | ADMIN reads beds | 30 records |
| RBAC-02 | ER user reads beds | ER-only records |
| RBAC-03 | ER user requests ICU bed | 404 |
| RBAC-04 | Non-admin missing/invalid department | 403 |
| RBAC-05 | Role without write permission mutates bed | 403 |
| MAP-01 | ADMIN map response | 30 canonical bed records |
| MAP-02 | ER map response | ER only; no hospital-wide totals |
| MAP-03 | Unknown department filter | 400/422 per approved convention; no scope widening |
| MAP-04 | Coordinates and states | Match database and approved enums |
| DIR-01 | Department directory | ER10 / ICU8 / GW12 |
| DIR-02 | Room codes absent | No fabricated room/floor values |
| FLOW-01 | Completed transfer in range | Included once |
| FLOW-02 | Incomplete transfer | Excluded from completed wait-time mean |
| FLOW-03 | No completed transfers | mean_wait_minutes is null |
| FLOW-04 | Department-scoped user | Only edges with both ends in allowed scope |
| BED-01 | Valid transition | Bed and audit commit atomically |
| BED-02 | Invalid transition | 400; no partial write |
| BED-03 | Concurrent conflicting updates | Serialized; state and audit consistent |
| BED-04 | Cross-department bed mutation | 404 |
| DATA-01 | Synthetic-only fixture validation | No real patient data |
| DATA-02 | Canonical inventory | Exactly 30; ER10 / ICU8 / GW12 |

## 5. Web acceptance
- Login uses approved token endpoint; token stays in intended session mechanism.
- Protected calls attach bearer token; logout/401 clears session.
- Profile and navigation permissions come from /auth/me, not hard-coded role assumptions.
- Bed board renders only backend records; no client-generated hospital-wide counts.
- Map uses approved coordinates; missing room/floor data is unavailable, not guessed.
- State mutation sends only approved fields; no actor identity from client.
- Polling avoids overlap and stops when view/session is inactive.
- 403, 404, 422, and 5xx have explicit UX.
- Patient-flow view uses aggregate synthetic DTOs only.

## 6. Mobile acceptance
- Flutter app has runnable entry point and builds in CI.
- Login, token expiry, logout, and protected API calls work.
- User and department scope come from backend.
- Bed list and state actions use same DTOs and permissions as Web.
- No client-supplied actor role or actor ID.
- Network failures and unauthorized responses are recoverable.
- No patient-identifying details are rendered or logged.

## 7. Local Compose / CI release gate
From a clean checkout:
1. Build images without relying on existing local layers.
2. Start database and one-shot initialization/migration/seed jobs.
3. Wait for healthy PostgreSQL and backend checks.
4. Assert 30 beds: ER10 / ICU8 / GW12.
5. Run backend unit and PostgreSQL integration tests.
6. Build Web and Mobile artifacts in separate CI jobs.
7. Run API contract tests against OpenAPI.
8. Run client smoke tests against Compose backend.
9. Capture commit SHAs, CI URLs, test counts, and sanitized logs.

Never include passwords, JWTs, connection strings, secret file contents, or real patient data in artifacts.

## 8. Verified gaps from reviewed main-branch source
- Backend exposes health, auth/token, beds GET, bed-state PATCH, and a retired telemetry route returning 410. Proposed /auth/me, departments, directory, map/status, and patient-flow were not present in inspected app/main.py.
- Bed model has nullable room_code and pos_x/pos_y/pos_z; no separate Room model was found in inspected model file.
- PatientTransfer model exists, but no patient-flow route was verified.
- Roles and permissions exist; final transition-specific role matrix still needs approval.
- Web: src/services/apiClient.ts contains only DEFAULT_API_BASE_URL; no HTTP request, authentication, token, or polling methods were found in that file. package.json has dev/build/preview/test scripts and React 18/Vite 5 dependencies. This is not evidence that the full Web application is buildable or integrated.
- Mobile: lib/main.dart contains an assertion but no runApp call, so the inspected main-branch entrypoint is not a runnable Flutter application. lib/services/oujai_api_service.dart contains URL constants only; no HTTP/auth/polling implementation was found. pubspec.yaml declares Flutter, http, and WebSocket dependencies, but dependency presence does not establish a working app.
- These are source inspections of the files fetched from main, not fresh local builds. CI/build results must be collected before assigning final client readiness.
- Keep gaps open in ClickUp until implementation and tests are evidenced.

## 9. Suggested ClickUp breakdown
1. Approve Contract v1.1 and DTO proposal (Docs / cross-team).
2. Implement GET /auth/me and profile/permission schema (Backend).
3. Implement departments and room directory endpoints (Backend).
4. Implement GET /map/status from PostgreSQL with department scope (Backend).
5. Approve episode lifecycle and patient-flow visibility rules (Docs + Backend).
6. Implement patient-flow aggregation and PostgreSQL tests (Backend).
7. Implement shared authenticated API client and bed board/map integration (Web).
8. Make Flutter app runnable and integrate auth/bed APIs (Mobile).
9. Add cross-role PostgreSQL integration suite (Backend).
10. Add clean Compose full-stack integration smoke test (Infrastructure + Web + Mobile).

Only close tasks when exit conditions and evidence are recorded.
