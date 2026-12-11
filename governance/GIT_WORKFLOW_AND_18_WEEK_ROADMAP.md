# OUJAI — Git Workflow and 22-Week Execution Roadmap

## 1. Working agreement

All code and documentation changes follow:

Issue → Branch → Small Commits → Pull Request → Review → CI → Merge → Integration Check

- Never push feature work directly to main.
- Use one focused PR per coherent change; link the issue and affected repositories.
- Contract changes land in oujai-docs before downstream implementations.
- The PR author must not self-approve. Require one approval from the accountable repository owner or a designated reviewer.
- Merge only after required CI checks pass and unresolved review threads are addressed.
- Prefer Squash and Merge for focused feature branches.
- The repository owner makes the merge decision; draft PRs are not merge-ready.

## 2. Branch and commit conventions

| Work type | Branch |
|---|---|
| Feature | feat/<issue>-<slug> |
| Bug fix | fix/<issue>-<slug> |
| Documentation | docs/<issue>-<slug> |
| Data science | ds/<issue>-<slug> |
| Infrastructure / CI | infra/<issue>-<slug> |
| Security | security/<issue>-<slug> |

Use Conventional Commits: feat:, fix:, docs:, test:, refactor:, chore:, ci:, security:.

## 3. Main-branch protection recommendation

Configure on each active repository where GitHub plan/permissions allow:
- Pull request required before merge.
- One approving review required; dismiss stale approvals after new commits.
- Required CI checks must pass.
- Conversation resolution required.
- Force pushes and branch deletion disabled.
- Restrict direct pushes to maintainers / designated administrators.

These are recommendations for manual GitHub settings; this documentation PR does not change organization or repository protection settings.

## 4. Contract and release gates

- **C1 — Canonical contract:** approve interface contract v1.1 before cross-repository API/schema changes.
- **C2 — CI readiness:** web/mobile/backend/data-science CI workflows build and test successfully.
- **C3 — Backend integrity:** server-derived RBAC, database concurrency protection for bed transitions, transactional append-only audit trail, and MQTT/IoT retirement.
- **C4 — Forecast validity:** GP-I 24-hour hourly department forecasts, MAE/RMSE, null-safe MAPE, and synthetic-only disclaimer.
- **C5 — Stakeholder validation:** complete five planned hospital-operations stakeholder interviews before the corresponding review gate; do not use real patient data.

## 5. 22-week roadmap

| Phase | Weeks | Deliverables | Gate |
|---|---:|---|---|
| Foundation and scope lock | 1–2 | Scope, roles, repository ownership, architecture decisions, local dev environment | C1 |
| Data and backend foundation | 3–6 | PostgreSQL schema, Alembic migrations, FastAPI REST baseline, deterministic synthetic dataset, 30-bed seed | C2 |
| MVP-1 operational workflows | 7–10 | Bed state machine, episode/admission/transfer/discharge workflows, alerts, REST polling, database-backed health | C3 |
| Digital twin and analytics | 11–14 | 3D floor visualization with 2D fallback, patient flow, KPI calculations and CSV export | C5 |
| Forecasting and integration | 15–18 | 24-hour forecast pipeline, baseline comparison, Docker Compose integration, cross-repo contract tests | C4 |
| GP-II foundations and hardening | 19–20 | WebSocket design, security hardening, audit protections, configurable alert rules | C3 |
| Validation and defense | 21–22 | End-to-end testing, load checks, documentation, demo rehearsal and thesis evidence | All gates |

The week mapping is a planning baseline. Update actual status in issues/projects rather than silently changing scope or acceptance criteria.

## 6. Definition of done

- Acceptance criteria are met and tests cover the change.
- No real patient data, secrets, or unapproved interfaces are introduced.
- README / environment examples are updated when setup changes.
- Cross-repository consumers are identified and compatibility is documented.
- CI passes; reviewers approve; the issue is linked and closed by the merged PR.
