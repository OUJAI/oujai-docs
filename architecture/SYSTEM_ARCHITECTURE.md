> **Historical note:** This architecture reflects the earlier v1.0 design and contains legacy MQTT / WebSocket assumptions. Review the scope-aligned [SYSTEM_ARCHITECTURE_v1.1_DRAFT.md](SYSTEM_ARCHITECTURE_v1.1_DRAFT.md) and ADR-003 / ADR-006 before using this file for new implementation work.

# OUJAI — Cross-Repository System Architecture & Data Flow

## 1. Architectural Principles & Constraints
1. **Modular Monolith Backend (`oujai-backend`):** Built with Python 3.11+ and FastAPI. All domain modules (`auth`, `beds`, `episodes`, `telemetry`, `alerts`, `analytics`, `forecast`) run inside a single deployable backend process backed by **PostgreSQL 16**.
2. **Strict Technology Exclusions:** OUJAI explicitly excludes microservices, Firebase Realtime Database, Redis, Kubernetes, and Unity.
3. **30-Bed Floor Topology:**
   - **Emergency Department (`ER`):** 10 beds (`ER-01` .. `ER-10`)
   - **Intensive Care Unit (`ICU`):** 8 beds (`ICU-01` .. `ICU-08`)
   - **General Ward (`GW`):** 12 beds (`GW-01` .. `GW-12`)

---

## 2. Authoritative Distinction: Sensor Occupancy Signal vs. Operational Bed State

A core clinical-operational requirement of OUJAI is separating **physical pressure-sensor telemetry** from **authoritative operational bed state**:

- **Physical Pressure Sensor Signal (`sensor_state`):** Derived from MQTT telemetry (`OCCUPIED_SIGNAL` | `EMPTY_SIGNAL` | `SENSOR_FAULT`). It reflects only whether physical weight (`pressure_kpa >= 1.8`) is detected on the mattress for longer than the debounce window (15 seconds).
- **Operational Bed State (`operational_state`):** Stored in PostgreSQL and managed by backend business rules and authorized staff workflows:
  - `AVAILABLE`: Clean, equipped, and ready for immediate patient assignment.
  - `OCCUPIED`: Assigned to an active synthetic patient episode (`episode_id` present).
  - `RESERVED`: Held for an incoming admission or inter-department transfer (`ER → ICU`).
  - `CLEANING`: Patient discharged or transferred out; housekeeping turnaround in progress.
  - `MAINTENANCE`: Bed or biomedical equipment out of service.

### Mandatory State Protection Rule
> **Sensor events NEVER automatically overwrite legitimate staff-controlled states (`RESERVED`, `CLEANING`, `MAINTENANCE`) without an explicit rule.**

| Current `operational_state` | Incoming `sensor_state` | Backend Rule Action | Operational State Outcome | Alert Generated? |
| :--- | :--- | :--- | :--- | :--- |
| `AVAILABLE` | `OCCUPIED_SIGNAL` | Do **not** auto-admit; record `last_sensor_state = OCCUPIED_SIGNAL` | Remains `AVAILABLE` (flagged `UNASSIGNED_PRESSURE`) | **Yes:** `WARNING` — Unassigned physical occupancy detected on available bed |
| `OCCUPIED` | `OCCUPIED_SIGNAL` | Confirm presence; update `last_telemetry_at` | Remains `OCCUPIED` | No |
| `OCCUPIED` | `EMPTY_SIGNAL` (>15 min) | Keep `OCCUPIED` (patient may be in imaging/ambulating); notify Nurse | Remains `OCCUPIED` | **Yes:** `INFO/WARNING` — Prolonged bed exit for active episode |
| `RESERVED` | `OCCUPIED_SIGNAL` | Do **not** overwrite reservation automatically; prompt Nurse/Bed Manager to confirm arrival | Remains `RESERVED` until staff confirms check-in (or auto-transitions only if `auto_checkin_reserved=true` rule is explicitly triggered by Nurse) | **Yes:** `INFO` — Reserved bed detects arrival; awaiting check-in confirmation |
| `CLEANING` | `OCCUPIED_SIGNAL` | **Block overwrite** (housekeeping weight or premature placement) | Remains `CLEANING` | **Yes:** `CRITICAL` — Occupancy signal detected before cleaning completion |
| `MAINTENANCE` | `OCCUPIED_SIGNAL` | **Block overwrite** (technician testing load cell or unsafe placement) | Remains `MAINTENANCE` | **Yes:** `CRITICAL` — Occupancy signal on out-of-service maintenance bed |

---

## 3. Required Mermaid Architecture Diagrams

### 3.1 System Architecture Diagram

```mermaid
flowchart TB
    subgraph IoT_Layer["IoT & Simulation Layer (oujai-iot-simulator)"]
        SIM["Python Telemetry Simulator<br/>(30 Beds: ER=10, ICU=8, GW=12)"]
        ESP["Optional ESP32 Node<br/>(Bed Pressure Sensor)"]
    end

    subgraph Infra_Layer["Infrastructure Layer (oujai-infrastructure)"]
        MQTT["Eclipse Mosquitto 2.x<br/>MQTT Broker (:1883)"]
        PG[("PostgreSQL 16<br/>Authoritative Operational DB")]
    end

    subgraph Backend_Layer["FastAPI Modular Monolith (oujai-backend)"]
        INGEST["MQTT Consumer &<br/>Schema Validator"]
        RULES["Bed State Machine &<br/>Alert Engine"]
        AUTH["JWT Auth & 5-Role RBAC<br/>(Admin, BedMgr, Nurse, Doctor, Viewer)"]
        REST["REST API Router<br/>(/api/v1/*)"]
        WS["WebSocket Broadcast Hub<br/>(/ws/v1/operations)"]
    end

    subgraph DS_Layer["Data Science & AI Layer (oujai-data-science)"]
        SYNTH["Synthetic Episode &<br/>Telemetry Generator"]
        FC["24-72h Demand Forecaster<br/>(ML Model + Seasonal Naive)"]
    end

    subgraph Client_Layer["Presentation Layer"]
        WEB["React + TypeScript Dashboard<br/>3D/2D Map & Recharts (oujai-web)"]
        MOB["Flutter Mobile Assistant<br/>Bedside Workflows (oujai-mobile)"]
    end

    SIM -->|Publishes JSON Telemetry| MQTT
    ESP -.->|Optional Hardware Telemetry| MQTT
    MQTT -->|Subscribes oujai/v1/beds/+/+/telemetry| INGEST
    INGEST --> RULES
    RULES <--> PG
    SYNTH -->|Seeds Historical & Demo Data| PG
    PG -->|Historical Occupancy Series| FC
    FC -->|Writes 24-72h Predictions| PG
    REST <--> PG
    AUTH --> REST
    AUTH --> WS
    RULES -->|Pushes Validated Events| WS
    REST <-->|HTTPS JSON| WEB
    REST <-->|HTTPS JSON| MOB
    WS -->|Real-Time Broadcast| WEB
    WS -->|Real-Time Broadcast| MOB
```

### 3.2 Repository Dependency Relationships

```mermaid
graph LR
    GH[".github<br/>(Org Profile & Templates)"]
    DOCS["oujai-docs<br/>(Contracts, Schemas & ADRs)"]
    DS["oujai-data-science<br/>(Synthetic Data, KPIs & Forecast)"]
    SIM["oujai-iot-simulator<br/>(MQTT Pressure Simulator)"]
    BE["oujai-backend<br/>(FastAPI Modular Monolith)"]
    WEB["oujai-web<br/>(React + Three.js + Recharts)"]
    MOB["oujai-mobile<br/>(Flutter Mobile App)"]
    INFRA["oujai-infrastructure<br/>(Docker Compose & CI)"]

    GH -.->|Governance| DOCS
    DOCS -->|MQTT Schema| SIM
    DOCS -->|DB, REST & WS Contracts| BE
    DOCS -->|KPI & Forecast Specs| DS
    DOCS -->|UI & API Contracts| WEB
    DOCS -->|Mobile API Contracts| MOB
    DS -->|Model Artifact & Seed CSV/SQL| BE
    SIM -->|MQTT Telemetry Stream| BE
    BE -->|REST + WebSockets| WEB
    BE -->|REST + WebSockets| MOB
    INFRA -->|Orchestrates Containers| BE
    INFRA -->|Orchestrates Containers| SIM
    INFRA -->|Orchestrates Containers| WEB
```

### 3.3 Simulator-to-MQTT-to-Backend-to-Dashboard Data Flow

```mermaid
sequenceDiagram
    autonumber
    participant Sim as oujai-iot-simulator
    participant Broker as Mosquitto Broker
    participant Backend as oujai-backend (FastAPI)
    participant DB as PostgreSQL 16
    participant Clients as oujai-web & oujai-mobile

    Sim->>Broker: PUBLISH oujai/v1/beds/ICU/ICU-03/telemetry (pressure_kpa=4.6, occupied_signal=true)
    Broker->>Backend: Deliver MQTT message to paho-mqtt worker
    Backend->>Backend: Validate payload via Pydantic TelemetryEventSchema
    Backend->>DB: SELECT operational_state, active_episode_id FROM beds WHERE bed_id='ICU-03'
    alt operational_state is CLEANING or MAINTENANCE
        Backend->>DB: INSERT telemetry_log & INSERT alert (CRITICAL: Sensor signal during CLEANING/MAINTENANCE)
        Backend-->>Clients: WS Broadcast: {"event": "alert.created", "bed_id": "ICU-03", "operational_state": "CLEANING"}
    else operational_state is OCCUPIED
        Backend->>DB: UPDATE beds SET last_sensor_state='OCCUPIED_SIGNAL', updated_at=NOW()
        Backend-->>Clients: WS Broadcast: {"event": "bed.telemetry_updated", "bed_id": "ICU-03", "sensor_state": "OCCUPIED_SIGNAL"}
    end
```

### 3.4 Forecast Training and Inference Flow (24–72 Hours)

```mermaid
flowchart LR
    subgraph Offline_Training["oujai-data-science (Training & Evaluation)"]
        HIST["Synthetic Historical Episodes<br/>(180 Days, ER/ICU/GW)"] --> SPLIT["Chronological Split<br/>(70% Train / 15% Val / 15% Test)<br/>Zero Future Leakage"]
        SPLIT --> BASE["Seasonal-Naive Baseline<br/>(y_hat[t] = y[t - 168h])"]
        SPLIT --> ML["Primary Forecaster<br/>(Ridge / HistGradientBoosting / Prophet)"]
        BASE --> EVAL["Evaluation Suite<br/>(MAE, RMSE, Masked MAPE)"]
        ML --> EVAL
        EVAL --> EXPORT["Joblib Artifact + Metadata<br/>(forecast_model_v1.joblib)"]
    end

    subgraph Runtime_Inference["oujai-backend (Scheduled / On-Demand Inference)"]
        EXPORT -->|Loaded at Startup or Batch Job| SVC["ForecastService"]
        PG_HIST[("PostgreSQL<br/>Recent 14d Occupancy")] --> SVC
        SVC -->|Generates 24h, 48h, 72h Horizon| PG_PRED[("PostgreSQL<br/>bed_demand_forecasts table")]
        PG_PRED -->|GET /api/v1/forecasts?horizon_hours=72| UI["oujai-web & oujai-mobile<br/>Confidence Band Charts"]
    end
```

### 3.5 Team Ownership and Integration Workflow

```mermaid
flowchart TD
    M1["Member 1 (IT)<br/>Primary: .github, oujai-docs,<br/>oujai-backend, oujai-infrastructure"]
    M2["Member 2 (DS-1)<br/>Primary: oujai-iot-simulator<br/>Support: oujai-data-science (Data Eng)"]
    M3["Member 3 (DS-2)<br/>Primary: oujai-data-science<br/>(Forecasting & Evaluation)"]
    M4["Member 4 (DS-3)<br/>Primary: oujai-web, oujai-mobile<br/>Support: oujai-data-science (KPIs)"]

    M1 -->|1. Publishes OpenAPI/MQTT/DB Contracts| CONTRACT["oujai-docs (main)"]
    M2 -->|2a. Implements Telemetry & Seed Schemas| CONTRACT
    M3 -->|2b. Implements Forecast Output Schema| CONTRACT
    M4 -->|2c. Implements KPI & Chart Specs| CONTRACT
    CONTRACT -->|3. Feature Branch PRs + CI Checks| INT["oujai-infrastructure<br/>(docker compose up --build)"]
    INT -->|4. Weekly Integration Verification| DEMO["Verified 30-Bed Digital Twin Release"]
```
