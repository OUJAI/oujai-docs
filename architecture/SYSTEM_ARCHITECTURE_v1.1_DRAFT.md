# OUJAI — System Architecture (Scope-Aligned Draft)

> **Status:** Draft aligned to current GP-I / GP-II decisions. The older architecture document remains historical until this draft is reviewed and approved.

## 1. System purpose

OUJAI (Integrated Hospital Operations Digital Twin) is a single-branch, bed-centric operational digital twin. It models bed readiness, synthetic patient episodes, admissions, transfers, discharges, operational alerts, analytics, and synthetic demand forecasts. It does not provide diagnosis, clinical triage, treatment recommendations, or clinical decision support.

## 2. Architecture principles

1. **Modular monolith:** One FastAPI backend with domain modules and one PostgreSQL 16 database.
2. **Contract-first integration:** oujai-docs/contracts/INTERFACE_CONTRACTS.md governs cross-repository interfaces.
3. **Synthetic-only data:** No real patient PII/PHI, clinical notes, or real hospital records.
4. **Backend authority:** The backend derives actor identity and permissions from verified authentication context.
5. **Transactional operations:** Bed state and audit history are persisted atomically, with database-level concurrency protection.
6. **Local-first deployment:** Docker Compose on one development host; no mandatory cloud spend.
7. **No unnecessary infrastructure:** No microservices, Kubernetes, Redis, or Unity in the current project architecture.

## 3. MVP-1 inventory

The current baseline is 30 beds: ER=10, ICU=8, General Ward=12. A proposed 60-bed / two-floor expansion is not canonical and requires a separate approved decision before changing identifiers, seed data, database constraints, or UI maps.

## 4. Runtime components

| Component | Responsibility |
|---|---|
| oujai-web | React operational dashboard, bed board, map visualization with 2D fallback, patient-flow and KPI views |
| oujai-mobile | Flutter operational assistant for authorized bed workflows and alert acknowledgment |
| oujai-backend | FastAPI modular monolith; authentication/authorization, bed operations, episodes, alerts, analytics, forecast API |
| PostgreSQL 16 | Authoritative operational state, synthetic episodes, transitions, alerts, analytics, and forecast records |
| oujai-data-science | Deterministic synthetic data, KPI validation, 24-hour forecast pipeline and GP-II extension |
| oujai-infrastructure | Docker Compose, database bootstrap, health checks, local integration and CI support |

Physical IoT devices, MQTT, Mosquitto, and the MQTT simulator are retired from current scope. The existing simulator repository is retained as historical work pending a separate archive/retention decision; it is not a runtime dependency.

## 5. MVP-1 data flow

```mermaid
flowchart TD
  DS["Synthetic data and forecast pipeline"] -->|"Approved synthetic seeds and forecast outputs"| BE
  WEB["React web dashboard"] <-->|"REST polling / JSON"| BE["FastAPI modular monolith"]
  MOB["Flutter mobile assistant"] <-->|"REST polling / JSON"| BE
  BE <-->|"SQLAlchemy transactions"| PG[("PostgreSQL 16")]
  BE --> AUTH["Server-side authentication and RBAC"]
  BE --> AUDIT["Append-only operational audit trail"]
```

## 6. Bed-state transaction boundary

A bed-state operation must:
1. Authenticate the request.
2. Derive the actor and role from verified server context.
3. Lock or otherwise serialize the target bed row.
4. Validate the requested transition and episode relationship.
5. Persist the bed state and append the audit event in the same transaction.
6. Commit both or roll back both.

The database must prevent concurrent requests from producing conflicting transitions. An ORM call without row locking or an equivalent concurrency guard is insufficient. Application roles must not update or delete prior audit events.

## 7. Client communication

- GP I / MVP-1: REST/JSON with polling or explicit refresh.
- GP II: WebSockets may be added after the event contract and security model are approved.
- MQTT is not an active integration mechanism.

## 8. Forecasting stages

- **GP I:** 24-hour hourly department-level synthetic occupancy forecast; compare Ridge_Lag24_48_168_Cyclical with SeasonalNaive_168h; report MAE, RMSE, and null-safe MAPE.
- **GP II:** extend to a 24–72-hour horizon after model evaluation and output-contract approval.
- All forecasts carry a synthetic-data / non-clinical-validity disclaimer.

## 9. Security and privacy boundary

- JWT/RBAC must be enforced by the backend.
- Never trust client-supplied actor_role or actor identifiers.
- Secrets are injected through environment configuration and never committed.
- No real patient data is allowed.
- Any future real-data pilot requires the governance prerequisites in ADR-008.

## 10. Deferred and unresolved decisions

- 60-bed / two-floor topology and department distribution.
- Final RBAC permissions and role-to-action matrix.
- Complete bed transition matrix.
- Exact API schemas and error envelope.
- Forecast JSON schema and GP-II model selection.
- Archive/retention policy for the historical IoT simulator repository.
