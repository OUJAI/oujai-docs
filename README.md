# OUJAI — Integrated Hospital Operations Digital Twin

Central source of truth for OUJAI project scope, architecture, cross-repository contracts, synthetic data definitions, governance, and execution planning.

## Current project boundary

OUJAI is an academic operational digital twin for one hospital branch. It models bed readiness, synthetic admissions/transfers/discharges, operational alerts, analytics, and synthetic bed-demand forecasts. It is not a clinical decision-support system.

- **MVP-1 inventory:** 30 beds — ER 10, ICU 8, General Ward 12.
- **Data:** Synthetic only. No real patient PII/PHI, diagnoses, clinical notes, or real hospital records.
- **MVP-1 transport:** REST/JSON with polling or explicit refresh.
- **Deferred to GP II:** WebSockets and 24–72-hour forecasting extension.
- **Retired from active scope:** Physical IoT sensors, MQTT, Mosquitto, and the MQTT simulator. The historical simulator repository is retained pending a separate archive/retention decision.
- **Not yet approved:** 60-bed / two-floor expansion. It must not be implemented until capacity, distribution, identifiers, and floor mapping are approved.

## Database design status

- **Approved physical database design:** [DB-001 — Approved Database Design](architecture/DB-001_APPROVED_DATABASE_DESIGN.md).
- **Data dictionary:** [DATABASE_DATA_DICTIONARY.md](contracts/DATABASE_DATA_DICTIONARY.md) — initial v0.1 documentation of the approved 13-table schema.
- **Bed lifecycle policy:** [ADR-005 — Approved Bed Lifecycle Policy](decisions/ADR-005-approved-bed-lifecycle-policy.md) — owner-approved MVP-1 six-state transition matrix and transactional invariants.
- **Database integration rules:** [DATABASE_INTEGRATION_CONTRACT.md](contracts/DATABASE_INTEGRATION_CONTRACT.md).
- **Backend alignment review:** [DATABASE_MIGRATION_GAP_ANALYSIS.md](contracts/DATABASE_MIGRATION_GAP_ANALYSIS.md) compares the current Backend ORM/migrations with the approved schema and defines safe migration workstreams.
- **Authoritative SQL and ERD:** maintained in [oujai-data-science](https://github.com/OUJAI/oujai-data-science).
- The approved database design is independent of the earlier Backend table layout. Backend ORM/migrations and application integration must align to it. Database, Backend, and Frontend jointly review shared integration changes.
- The data dictionary is an initial documentation draft; implementation constraints, lifecycle rules, append-only protections, seed data, and reproducible PostgreSQL evidence remain tracked implementation work.

## Contract status

- [contracts/INTERFACE_CONTRACTS.md](contracts/INTERFACE_CONTRACTS.md) is the existing v1.0 published baseline and contains legacy MQTT/WebSocket assumptions.
- [contracts/INTERFACE_CONTRACTS_v1.1_DRAFT.md](contracts/INTERFACE_CONTRACTS_v1.1_DRAFT.md) is the proposed scope-aligned draft under review. It is not active until approved and merged.
- [contracts/MVP1_API_SPECIFICATION_v1.1_DRAFT.md](contracts/MVP1_API_SPECIFICATION_v1.1_DRAFT.md) contains proposed REST endpoints, DTO examples, authorization scope, and endpoint acceptance gates.
- [architecture/SYSTEM_ARCHITECTURE_v1.1_DRAFT.md](architecture/SYSTEM_ARCHITECTURE_v1.1_DRAFT.md) is the matching architecture draft.
- [governance/INTEGRATION_READINESS_TEST_PLAN_v1.1_DRAFT.md](governance/INTEGRATION_READINESS_TEST_PLAN_v1.1_DRAFT.md) defines the Backend/Web/Mobile critical path and cross-role acceptance tests.
- Database design approval does not automatically approve the API or every application workflow. Do not make downstream producer/consumer changes against unapproved API details.

## Repository structure

- architecture/ — system architecture and Architecture Decision Records.
- contracts/ — cross-repository interfaces, API specifications, data dictionary, and KPI formulas.
- governance/ — team workstreams, Git workflow, roadmap, and release gates.

## Core technical direction

| Layer | Current direction |
|---|---|
| Backend | Python 3.11+, FastAPI modular monolith, SQLAlchemy, Alembic |
| Database | PostgreSQL 16; approved 13-table relational design |
| Web | React + TypeScript; 3D map with 2D fallback |
| Mobile | Flutter operational assistant |
| Data science | Synthetic data, KPI validation, 24-hour hourly forecast for GP-I |
| Infrastructure | Local Docker Compose; no mandatory cloud spend |
| Integration | REST polling for MVP-1; WebSockets deferred to GP II |

## Security invariants

- Server derives actor identity and role from verified authentication context.
- Client-supplied actor_role / actor identifiers are never authoritative.
- Bed state changes and corresponding history/audit writes are one transaction.
- Database-level concurrency protection is required for bed transitions and non-overlapping assignments.
- Audit history is append-only and protected at database level.
- Any future real-data pilot requires the governance prerequisites in ADR-008.

## Change control

1. Open an issue describing the requirement and acceptance criteria.
2. Update the relevant contract/decision here before changing cross-repository interfaces.
3. Implement in a focused feature branch and open a PR.
4. Obtain peer review and passing CI.
5. Merge only after the contract and implementation are compatible.

## Related repositories

- [Organization governance](https://github.com/OUJAI/.github)
- [Backend](https://github.com/OUJAI/oujai-backend)
- [Web](https://github.com/OUJAI/oujai-web)
- [Mobile](https://github.com/OUJAI/oujai-mobile)
- [Data science](https://github.com/OUJAI/oujai-data-science)
- [Infrastructure](https://github.com/OUJAI/oujai-infrastructure)
- [Historical IoT simulator](https://github.com/OUJAI/oujai-iot-simulator)
