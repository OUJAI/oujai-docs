# OUJAI — Team Responsibilities and Repository Ownership

> This document records workstream ownership, not GitHub usernames or organization roles. Do not replace placeholders with assumed identities. Verify account handles and repository permissions before applying access changes.

## 1. Team structure

Current project planning identifies these workstreams:

| Workstream | Primary responsibilities | Accountable repositories | Supporting work |
|---|---|---|---|
| **Backend, Infrastructure & DevOps (IT)** | FastAPI, PostgreSQL integration, Alembic, REST APIs, authentication/RBAC, Docker Compose, CI/CD, integration and security | .github, oujai-docs, oujai-backend, oujai-infrastructure | Cross-repository integration and API contract reviews |
| **Data Engineering** | Synthetic data generation, data quality, relational data preparation, reproducible seeds | oujai-data-science | Backend seed and data-contract review |
| **Web & Operational Analytics** | React dashboard, patient-flow visualization, KPI views, CSV export, 2D fallback | oujai-web | Data-science KPI validation |
| **AI, Forecasting & UI/UX** | Forecast experiments and evaluation, Figma design, 3D visualization support, forecast presentation | oujai-data-science, oujai-web | Forecast API and visualization integration |
| **Additional team member** | To be confirmed by the team; no name, GitHub handle, or repository ownership is assumed | TBD | TBD |

Planning notes indicate a five-person team, while older repository documentation describes four members. This draft preserves the known workstreams and flags the fifth person's assignment for confirmation rather than inventing a name or role.

## 2. Repository ownership proposal

| Repository | Accountable workstream | Required reviewers |
|---|---|---|
| .github | Backend, Infrastructure & DevOps | One additional team reviewer |
| oujai-docs | Backend, Infrastructure & DevOps | Owners of every affected producer/consumer |
| oujai-backend | Backend, Infrastructure & DevOps | Data Engineering / Forecasting when their interfaces are affected |
| oujai-infrastructure | Backend, Infrastructure & DevOps | Affected service owner |
| oujai-web | Web & Operational Analytics | Backend owner for API/auth changes; AI/UIUX for map/forecast changes |
| oujai-mobile | Mobile operational assistant owner to be confirmed | Backend owner for API/auth changes |
| oujai-data-science | Data Engineering and AI/Forecasting by subdirectory | Web/analytics owner for KPI interfaces |
| oujai-iot-simulator | Historical / deprecated workstream | No new feature ownership until scope is explicitly reopened |

## 3. Access model

- Use least privilege. Organization Owner is an administrative permission, not a synonym for project lead or repository owner.
- Grant repository Write/Maintain only where needed for assigned work.
- Do not assign permissions to placeholder usernames.
- Verify each person's GitHub handle and membership before applying CODEOWNERS or branch protection.
- Protect main; changes go through PR review and passing CI.
- A repository owner is accountable for review and maintenance, but cannot self-approve their own PR.

## 4. Current scope boundaries

- MVP-1 uses a 30-bed baseline: ER 10, ICU 8, General Ward 12.
- A 60-bed/two-floor expansion is pending a separate decision.
- Physical IoT/MQTT is retired from active scope; the simulator repository is historical pending archive/retention approval.
- REST polling is the MVP-1 communication method; WebSockets are deferred to GP II.
- All data remains synthetic and non-clinical.
