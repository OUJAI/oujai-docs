# OUJAI — Four-Person Responsibility Matrix, Least-Privilege Access & Repository Strategy

## 1. Repository Consolidation Evaluation (8 Repositories vs. Consolidated Options)

Before finalizing the 8-repository structure for our 4-person team, we evaluated whether any repositories should be consolidated:

| Option | Advantages | Disadvantages | Decision |
| :--- | :--- | :--- | :--- |
| **Keep all 8 Required Repositories Separate** (`.github`, `oujai-docs`, `oujai-backend`, `oujai-web`, `oujai-mobile`, `oujai-data-science`, `oujai-iot-simulator`, `oujai-infrastructure`) | • Clean CI/CD pipelines per tech stack (Python vs. Node/TS vs. Flutter/Dart)<br>• Zero merge conflicts between IoT simulation (Member 2), Forecasting (Member 3), and UI (Member 4)<br>• Matches strict least-privilege repository ownership (2 repos max per DS student) | • Requires disciplined cross-repo contract management via `oujai-docs`<br>• Local full-stack testing requires `oujai-infrastructure` compose orchestration | **ADOPTED:** We keep all 8 repositories as the official architecture, using `oujai-docs` for contracts and `oujai-infrastructure` to unify local execution. |
| **Alternative Considered:** Merge `oujai-iot-simulator` into `oujai-data-science` | • Fewer repos for Member 2 and Member 3 to clone | • Mixes continuously running Docker MQTT daemon dependencies (`paho-mqtt`) with heavy notebook/training environments (`Prophet`/`scikit-learn`), bloating container images | **Rejected** |
| **Alternative Considered:** Merge `oujai-infrastructure` into `oujai-backend` | • Backend developer edits `docker-compose.yml` in the same repo | • Couples full-stack orchestration (Mosquitto, Web, Simulator) to the backend repo and blurs repository boundaries | **Rejected** |

---

## 2. Four-Person Responsibility and Least-Privilege Access Matrix

> **Username Policy:** Placeholders (`<GITHUB_USERNAME_*>`) are used intentionally until verified student GitHub handles are provided. Never invent usernames.
> **Least-Privilege Policy:** Only **Member 1 (IT Student)** holds Organization **Owner** permissions to manage organization settings, secrets, and branch protection rules. Members 2, 3, and 4 are Organization **Members** with **Maintain/Write** access strictly on their owned/contributed repositories and **Read** access across the remaining organization repositories.

| Member | GitHub Username | Repositories & Access Level | Primary Responsibilities | Key Deliverables |
| :--- | :--- | :--- | :--- | :--- |
| **Member 1 — IT Student** | `<GITHUB_USERNAME_IT>` | • **Org Role:** `Owner`<br>• **Primary (`Admin/Maintain`):** `.github`, `oujai-docs`, `oujai-backend`, `oujai-infrastructure`<br>• **Supporting (`Write`):** `oujai-web`, `oujai-mobile`, `oujai-data-science`, `oujai-iot-simulator` | • Backend foundation & modular monolith architecture<br>• PostgreSQL 16 schema & Alembic migrations<br>• JWT Authentication & 5-role RBAC<br>• REST APIs, WebSocket hub & MQTT consumer integration<br>• Docker Compose, Mosquitto setup & GitHub Actions CI/CD<br>• System integration, API contracts & architecture docs | • Running FastAPI modular monolith (`oujai-backend`)<br>• Multi-container `docker-compose.yml` (`oujai-infrastructure`)<br>• OpenAPI/AsyncAPI/MQTT contracts (`oujai-docs`)<br>• Organization governance & CI workflows (`.github`) |
| **Member 2 — DS-1: Data Engineering & IoT Simulation** | `<GITHUB_USERNAME_DS1>` | • **Org Role:** `Member`<br>• **Primary (`Maintain`):** `oujai-iot-simulator`<br>• **Supporting (`Write`):** `oujai-data-science`, `oujai-docs`<br>• **Read-Only (`Read`):** `.github`, `oujai-backend`, `oujai-web`, `oujai-mobile`, `oujai-infrastructure` | • Synthetic operational datasets & 30-bed floor seed data<br>• Data schemas and automated data-quality validation<br>• Synthetic patient episodes, admissions, discharges & transfers<br>• Python MQTT telemetry simulator & event schemas<br>• Simulator unit & MQTT integration tests | • Python MQTT simulator (`oujai-iot-simulator`)<br>• Validated synthetic historical & live-seed datasets (`oujai-data-science/data`)<br>• Data quality & schema validation test suite |
| **Member 3 — DS-2: AI & Forecasting** | `<GITHUB_USERNAME_DS2>` | • **Org Role:** `Member`<br>• **Primary (`Maintain`):** `oujai-data-science`<br>• **Supporting (`Write`):** `oujai-docs`, `oujai-backend` *(forecast module only)*<br>• **Read-Only (`Read`):** `.github`, `oujai-web`, `oujai-mobile`, `oujai-iot-simulator`, `oujai-infrastructure` | • 24–72 hour bed-demand forecasting per department<br>• One ML/time-series forecasting model + one seasonal-naive baseline<br>• Strict chronological dataset splits & leakage prevention<br>• MAE, RMSE, and masked MAPE evaluation<br>• Reproducible training pipeline & prediction output schema | • Reproducible training & evaluation scripts (`oujai-data-science/src/forecasting`)<br>• Serialized model artifact & evaluation report (`oujai-data-science/models` & `reports`)<br>• Forecast output JSON contract |
| **Member 4 — DS-3: Analytics & Visualization** | `<GITHUB_USERNAME_DS3>` | • **Org Role:** `Member`<br>• **Primary (`Maintain`):** `oujai-web`, `oujai-mobile`<br>• **Supporting (`Write`):** `oujai-data-science` *(KPI module)*, `oujai-docs`<br>• **Read-Only (`Read`):** `.github`, `oujai-backend`, `oujai-iot-simulator`, `oujai-infrastructure` | • KPI definitions and mathematical formulas (BOR, ALOS, BTT)<br>• Historical analytics, patient-flow metrics & bottleneck analysis<br>• Validated chart-ready datasets<br>• React web dashboard (3D/2D map, Recharts KPI & forecast visuals)<br>• Flutter mobile operational assistant UI & KPI calculation tests | • React + Three.js + Recharts dashboard (`oujai-web`)<br>• Flutter operational assistant app (`oujai-mobile`)<br>• KPI engine & unit tests (`oujai-data-science/src/analytics`) |

---

## 3. Single Accountable Owner per Repository

Every repository has exactly **one Primary Owner** accountable for reviewing Pull Requests, keeping `README.md` accurate, and maintaining green CI checks:

| Repository | Accountable Primary Owner | Designated Supporting Reviewer(s) |
| :--- | :--- | :--- |
| `.github` | **Member 1 — IT** | Member 2 (DS-1), Member 3 (DS-2), Member 4 (DS-3) |
| `oujai-docs` | **Member 1 — IT** | Member 2 (DS-1), Member 3 (DS-2), Member 4 (DS-3) |
| `oujai-backend` | **Member 1 — IT** | Member 3 (DS-2 for forecast endpoint), Member 2 (DS-1 for MQTT consumer) |
| `oujai-infrastructure` | **Member 1 — IT** | Member 2 (DS-1 for Mosquitto/Simulator container) |
| `oujai-iot-simulator` | **Member 2 — DS-1** | Member 1 (IT) |
| `oujai-data-science` | **Member 3 — DS-2** | Member 2 (DS-1 for synthetic data), Member 4 (DS-3 for KPI module) |
| `oujai-web` | **Member 4 — DS-3** | Member 1 (IT for API/WebSocket client wiring) |
| `oujai-mobile` | **Member 4 — DS-3** | Member 1 (IT for Auth/REST integration) |
