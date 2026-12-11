# OUJAI — Team Responsibilities and Repository Ownership

> OUJAI has **four project team members**. The supervising engineer is the project's academic reviewer, not a fifth team member. Her GitHub account may participate in review where access is granted, but must not be counted as a project workstream or assigned implementation ownership.

## 1. Team structure and workstreams

| Team member / workstream | Primary responsibilities | Accountable repositories | Supporting work |
|---|---|---|---|
| **IT / Backend, Infrastructure & DevOps** | FastAPI backend, REST APIs, PostgreSQL integration, Alembic integration support, Docker Compose, CI/CD, integration, security and deployment | .github, oujai-docs, oujai-backend, oujai-infrastructure | Cross-repository API and infrastructure integration |
| **Beshoy — Team Lead / Data Engineering** | Synthetic data generation, data quality, PostgreSQL schema and Alembic foundation, bed-state foundation; Flutter mobile work in GP II | oujai-data-science; oujai-mobile (GP-II workstream) | Backend seed and data-contract review |
| **Aisha — Data Analysis / Web** | React web frontend, patient-flow visualization, 2D SVG/Canvas map fallback, operational analytics and CSV export | oujai-web | KPI validation with data science |
| **Rola — AI / UI-UX** | AI and forecasting workstream, Figma UI/UX, Three.js 3D map, GP-II forecasting | oujai-data-science; oujai-web (3D/UX workstream) | Forecast API and visualization integration |

## 2. Academic supervision and review

- The supervising engineer is an **academic project reviewer**, not a fifth project team member.
- Her GitHub username is the fifth account associated with project oversight/review; it does not represent a fifth implementation workstream.
- Add her as a PR reviewer or grant repository access only after verifying the exact GitHub handle and the required permission level.
- Do not assign implementation ownership, CODEOWNERS paths, or routine engineering tasks to the supervising engineer unless she explicitly requests them.

## 3. Repository ownership proposal

| Repository | Accountable workstream | Required reviewers |
|---|---|---|
| .github | IT / Backend, Infrastructure & DevOps | One of the other project team members; supervising engineer may review governance changes |
| oujai-docs | IT / Backend, Infrastructure & DevOps | Owners of every affected producer/consumer; supervising engineer may review academic scope |
| oujai-backend | IT / Backend, Infrastructure & DevOps | Beshoy for data/schema changes; Rola for forecast interfaces |
| oujai-infrastructure | IT / Backend, Infrastructure & DevOps | Affected service owner |
| oujai-web | Aisha (React, patient flow, analytics) | IT for API/auth; Rola for 3D/UX/forecast visuals |
| oujai-mobile | Beshoy (GP-II Flutter workstream) | IT for API/auth and security |
| oujai-data-science | Beshoy (synthetic data) and Rola (forecasting) by workstream | Aisha for KPI interfaces |
| oujai-iot-simulator | Historical / deprecated workstream | No new feature ownership until scope is explicitly reopened |

## 4. Access model

- Organization Owner is an administrative permission, not a synonym for project lead, academic supervisor, or repository owner.
- Grant repository Write/Maintain only where needed for assigned work.
- Use read/review access for the supervising engineer unless she explicitly needs broader permissions.
- Verify GitHub handles and membership before applying CODEOWNERS or branch protection.
- Protect main; changes go through PR review and passing CI.
- A PR author must not approve their own PR.

## 5. Current scope boundaries

- MVP-1 uses a 30-bed baseline: ER 10, ICU 8, General Ward 12.
- A 60-bed/two-floor expansion is pending a separate decision.
- Physical IoT/MQTT is retired from active scope; the simulator repository is historical pending archive/retention approval.
- REST polling is the MVP-1 communication method; WebSockets are deferred to GP II.
- All data remains synthetic and non-clinical.
