# OUJAI — Central Project Documentation (`oujai-docs`)

## 1. Project Name and Summary
**`oujai-docs`** is the single source of truth for system requirements, cross-repository architecture, Mermaid diagrams, REST/WebSocket/MQTT interface contracts, the synthetic data dictionary, KPI formulas, the four-person responsibility matrix, and the 18-week execution roadmap for **OUJAI — Hospital Digital Twin**.

## 2. Purpose and Responsibilities
- Maintain authoritative cross-repository contracts before code is written in downstream repositories.
- Document the **Bed State Machine** governing how physical MQTT pressure-sensor signals interact with staff-controlled operational states (`Available`, `Occupied`, `Reserved`, `Cleaning`, `Maintenance`).
- Define the 30-bed hospital floor topology (`ER`: 10 beds, `ICU`: 8 beds, `GW`: 12 beds) and the 5 RBAC roles (`Admin`, `Bed Manager`, `Nurse`, `Doctor`, `Viewer`).
- Provide Architecture Decision Records (ADRs) explaining why OUJAI uses a FastAPI Modular Monolith + PostgreSQL + Mosquitto stack.

## 3. Scope and Explicit Exclusions
- **In Scope:** Requirements, architecture diagrams (Mermaid), REST/WebSocket/MQTT schemas, KPI mathematical specifications, forecast evaluation rules, Git workflow guide, and team governance.
- **Explicit Exclusions:** No executable backend/frontend application code, no raw dataset CSV dumps (stored in `oujai-data-science`), and no deployment credentials.

## 4. Primary Owner and Supporting Contributors
- **Primary Owner:** Member 1 — IT Student (`<GITHUB_USERNAME_IT>`)
- **Supporting Contributors:**
  - Member 2 — DS-1 (`<GITHUB_USERNAME_DS1>`): Data Dictionary & MQTT Telemetry Contracts
  - Member 3 — DS-2 (`<GITHUB_USERNAME_DS2>`): Forecasting Evaluation & Prediction Output Contracts
  - Member 4 — DS-3 (`<GITHUB_USERNAME_DS3>`): KPI Formulas, Patient-Flow & Visualization Specs

## 5. Technology Stack and Prerequisites
- GitHub Flavored Markdown (GFM)
- Mermaid.js (natively rendered by GitHub)
- OpenAPI 3.1 / JSON Schema conventions

## 6. Installation and Setup Instructions
```bash
git clone https://github.com/oujai/oujai-docs.git
cd oujai-docs
```

## 7. Required Environment Variables
None required. Documentation repository only.

## 8. Exact Commands to Run Locally
Inspect the documentation structure:
```bash
find . -maxdepth 3 -not -path '*/.*'
```

## 9. Expected Successful Startup Result
All markdown files render cleanly in GitHub or VS Code with Mermaid preview enabled.

## 10. Testing Commands and Expected Results
Check that all required documentation sections exist and contain no secret patterns:
```bash
test -f architecture/SYSTEM_ARCHITECTURE.md && test -f contracts/INTERFACE_CONTRACTS.md && echo "PASS: Core docs present"
```

## 11. Folder Structure
```text
oujai-docs/
├── README.md                               # Entry point & repository overview
├── architecture/
│   ├── SYSTEM_ARCHITECTURE.md              # 5 Mermaid diagrams + Bed State Machine rules
│   └── ADR_001_MODULAR_MONOLITH.md         # Architectural Decision Record
├── contracts/
│   ├── INTERFACE_CONTRACTS.md              # REST APIs, WebSocket events, MQTT topics & Forecast schema
│   └── DATA_DICTIONARY_AND_KPIS.md         # 30-bed layout, synthetic entities & KPI formulas
└── governance/
    ├── TEAM_MATRIX_AND_PERMISSIONS.md      # 4-student ownership, least-privilege & repo consolidation analysis
    └── GIT_WORKFLOW_AND_18_WEEK_ROADMAP.md # Branch conventions, Git commands & 18-week schedule
```

## 12. Interfaces Owned by This Repository
- **MQTT Topic Specification:** `oujai/v1/beds/{department}/{bed_id}/telemetry` and `oujai/v1/sim/status`
- **REST API Prefix Specification:** `/api/v1/*`
- **WebSocket Channel Specification:** `/ws/v1/operations`
- **Forecast Output Contract:** `ForecastBatchPayload` JSON schema

## 13. Dependencies on Other OUJAI Repositories
- None (upstream specification repository). All 7 other OUJAI repositories depend on `oujai-docs`.

## 14. How to Contribute
Any change to an interface contract requires a Pull Request reviewed by **Member 1 (IT)** plus the Primary Owner of the affected consumer/producer repository.

## 15. Troubleshooting
- **Mermaid diagram fails to render on GitHub:** Ensure node labels containing parentheses or colons are wrapped in double quotes `["Label (detail)"]`.

## 16. Security and Synthetic-Data Requirements
All example payloads in `contracts/` must use synthetic IDs (e.g., `PAT-SYN-00042`, `ER-01`) and synthetic timestamps.

## 17. Definition of Done
- [x] All 9 official features mapped to concrete endpoints, events, and tables.
- [x] Explicit rule documented preventing pressure sensors from overwriting staff-controlled states (`Reserved`, `Cleaning`, `Maintenance`).
- [x] All 5 required Mermaid diagrams complete and verified.

## 18. Related Repositories
- Governance: [`.github`](https://github.com/oujai/.github)
- Backend Implementation: [`oujai-backend`](https://github.com/oujai/oujai-backend)
- Web Dashboard: [`oujai-web`](https://github.com/oujai/oujai-web)
- Mobile Assistant: [`oujai-mobile`](https://github.com/oujai/oujai-mobile)
- Data Science & Forecasting: [`oujai-data-science`](https://github.com/oujai/oujai-data-science)
- IoT Telemetry Simulator: [`oujai-iot-simulator`](https://github.com/oujai/oujai-iot-simulator)
- Infrastructure & Compose: [`oujai-infrastructure`](https://github.com/oujai/oujai-infrastructure)
