# OUJAI — Git Workflow, Branch Rules & 18-Week Execution Roadmap

## 1. Lightweight Git Workflow for Four Students

```text
Issue → Feature Branch → Commit → Pull Request → Review → CI Checks → Merge → Integration Test
```

### Example Git Commands (Standard Developer Lifecycle)
```bash
# 1. Sync main branch
git checkout main
git pull origin main

# 2. Create a feature branch linked to an issue number
git checkout -b feat/14-bed-cleaning-guardrail

# 3. Verify changes and run tests locally before committing
pytest -q

# 4. Stage and commit using Conventional Commits
git add app/services/bed_state_machine.py tests/test_bed_state_machine.py
git commit -m "feat(beds): prevent MQTT telemetry from overwriting CLEANING or MAINTENANCE states (#14)"

# 5. Push branch and open a Pull Request via GitHub CLI or Web UI
git push -u origin feat/14-bed-cleaning-guardrail
gh pr create --fill --base main
```

### Branch Naming Conventions
- `feat/<issue#>-<slug>` — New feature or endpoint implementation
- `fix/<issue#>-<slug>` — Bug fix or regression repair
- `docs/<issue#>-<slug>` — Architecture, contract, or README updates
- `ds/<issue#>-<slug>` — Synthetic data generation, KPI script, or forecasting experiment
- `infra/<issue#>-<slug>` — Docker Compose, Mosquitto, or GitHub Actions CI changes

### Recommended GitHub Branch Protection Rules (`main`)
- Require a pull request before merging (**1 approval required**).
- Dismiss stale pull request approvals when new commits are pushed.
- Require status checks to pass before merging (`ci / test`).
- Block force pushes and branch deletion on `main`.

### Standard Issue Labels Across All 8 Repositories
- `feature` (`#0E8A16`) — Implementation tied to one of the 9 official OUJAI features
- `bug` (`#D73A4A`) — Reproducible defect or schema mismatch
- `documentation` (`#0075CA`) — Contract, diagram, or README update
- `testing` (`#FBCA04`) — Unit, integration, data-quality, or E2E test work
- `security-synthetic-data` (`#B60205`) — RBAC, secret protection, or synthetic-data compliance

---

## 2. 18-Week Graduation Project Roadmap (Academic Year 2026–2027)

| Phase | Weeks | Key Milestones & Cross-Repo Deliverables | Lead(s) |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundation & Contracts** | Weeks 1–3 | Organization setup, `oujai-docs` contracts locked, PostgreSQL 30-bed schema & Alembic initial migration, deterministic synthetic episode generator v1. | All 4 Members |
| **Phase 2: Core Telemetry & Bed Board** | Weeks 4–6 | `oujai-iot-simulator` publishing 30-bed MQTT events to Mosquitto; `oujai-backend` MQTT consumer, Bed State Machine, JWT RBAC (F9), and REST/WS Bed Board (F1, F2). | M1 (IT), M2 (DS-1) |
| **Phase 3: Spatial Map, Flow & Alerts** | Weeks 7–9 | `oujai-web` 3D Three.js floor map + 2D SVG fallback (F3), Patient-Flow Sankey/transfer tracker (F4), and Emergency Notifications engine (F5). | M4 (DS-3), M1 (IT) |
| **Phase 4: KPI Analytics & AI Forecasting** | Weeks 10–13 | Validated KPI calculation module (F6: BOR, ALOS, BTT), chronological train/val/test split, Seasonal-Naive baseline + ML forecaster for 24–72h demand (F7). | M3 (DS-2), M4 (DS-3) |
| **Phase 5: Mobile Assistant & Integration** | Weeks 14–16 | `oujai-mobile` Flutter app for bedside state changes & alert ack (F8); full Docker Compose integration across all services (`oujai-infrastructure`). | M4 (DS-3), M1 (IT), M2 (DS-1) |
| **Phase 6: QA, Rehearsal & Thesis Defense** | Weeks 17–18 | End-to-end system testing, load verification on 30 beds, final thesis report, and live graduation defense demonstration. | All 4 Members |
