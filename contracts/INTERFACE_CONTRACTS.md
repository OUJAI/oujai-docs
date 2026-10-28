# OUJAI — Authoritative Cross-Repository Interface Contracts

> **Status:** Canonical v1.0 Contract Specification. Any modification requires a PR to `oujai-docs` before modifying producer or consumer repositories.

---

## 1. MQTT Topic & Payload Contracts (`oujai-iot-simulator` → `oujai-backend`)

### 1.1 Bed Pressure Telemetry Topic
- **Topic Pattern:** `oujai/v1/beds/{department}/{bed_id}/telemetry`
  - `{department}`: `ER` | `ICU` | `GW`
  - `{bed_id}`: `ER-01`..`ER-10`, `ICU-01`..`ICU-08`, `GW-01`..`GW-12`
- **QoS:** `1` (At least once)
- **Retain:** `false`
- **JSON Payload Schema:**
```json
{
  "schema_version": "1.0",
  "event_id": "evt-syn-90812341",
  "timestamp_utc": "2026-10-28T11:30:00Z",
  "department": "ICU",
  "bed_id": "ICU-03",
  "pressure_kpa": 4.82,
  "occupied_signal": true,
  "sensor_health": "OK",
  "battery_pct": 94,
  "is_synthetic": true
}
```

### 1.2 Simulator Heartbeat Topic
- **Topic Pattern:** `oujai/v1/sim/status`
- **JSON Payload Schema:**
```json
{
  "schema_version": "1.0",
  "timestamp_utc": "2026-10-28T11:30:00Z",
  "active_beds": 30,
  "simulation_speed_multiplier": 1.0,
  "seed": 2026
}
```

---

## 2. REST API Contracts (`oujai-backend` ↔ `oujai-web`, `oujai-mobile`)

Base URL: `/api/v1`  
Authentication: `Authorization: Bearer <JWT_ACCESS_TOKEN>`

| Method | Endpoint | Allowed Roles | Feature | Description |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/login` | Public | F9 | Exchange credentials for JWT access token & role claims |
| `GET` | `/api/v1/auth/me` | All 5 roles | F9 | Inspect current user profile and RBAC permissions |
| `GET` | `/api/v1/departments/summary` | All 5 roles | F1 | Real-time occupancy counts & alerts for ER (10), ICU (8), GW (12) |
| `GET` | `/api/v1/beds` | All 5 roles | F2, F3 | List all 30 beds with `operational_state`, `sensor_state`, 3D coordinates |
| `PATCH` | `/api/v1/beds/{bed_id}/state` | `Admin`, `Bed Manager`, `Nurse` | F2, F8 | Transition operational state (`AVAILABLE`, `OCCUPIED`, `RESERVED`, `CLEANING`, `MAINTENANCE`) |
| `POST` | `/api/v1/episodes/admit` | `Admin`, `Bed Manager`, `Doctor` | F2, F4 | Create synthetic patient admission and assign to an `AVAILABLE` or `RESERVED` bed |
| `POST` | `/api/v1/episodes/{episode_id}/transfer` | `Admin`, `Bed Manager`, `Doctor` | F4 | Record inter-department transfer (e.g., `ER-04` → `ICU-02`), setting source bed to `CLEANING` |
| `POST` | `/api/v1/episodes/{episode_id}/discharge` | `Admin`, `Bed Manager`, `Doctor`, `Nurse` | F2, F4 | Discharge synthetic episode and transition bed to `CLEANING` |
| `GET` | `/api/v1/patient-flow` | All 5 roles | F4 | Retrieve Sankey/chord transition matrix and transfer wait times |
| `GET` | `/api/v1/alerts` | All 5 roles | F5 | List active and historical operational alerts |
| `POST` | `/api/v1/alerts/{alert_id}/acknowledge` | `Admin`, `Bed Manager`, `Nurse`, `Doctor` | F5, F8 | Acknowledge an operational or sensor-discrepancy alert |
| `GET` | `/api/v1/analytics/kpis` | All 5 roles | F6 | Retrieve BOR, ALOS, BTT, and Bottleneck metrics for selected date range |
| `GET` | `/api/v1/forecasts/demand` | All 5 roles | F7 | Retrieve 24h, 48h, and 72h hourly/daily bed-demand forecasts + baseline comparison |
| `POST` | `/api/v1/admin/users` | `Admin` | F9 | Create or update role assignments for staff accounts |

---

## 3. WebSocket Event Contracts (`/ws/v1/operations`)

Clients connect to `ws://<host>:8000/ws/v1/operations?token=<JWT>`. All messages follow a standard envelope:

```json
{
  "event_type": "bed.state_changed",
  "timestamp_utc": "2026-10-28T11:31:10Z",
  "payload": {
    "bed_id": "ER-04",
    "department": "ER",
    "previous_operational_state": "OCCUPIED",
    "new_operational_state": "CLEANING",
    "sensor_state": "EMPTY_SIGNAL",
    "changed_by_role": "Nurse",
    "episode_id": "EPI-SYN-2026-0104"
  }
}
```

Supported `event_type` values:
- `bed.state_changed` — Authoritative operational state changed.
- `bed.telemetry_updated` — Sensor signal changed without altering locked operational state.
- `patient_flow.transfer_recorded` — Admission, transfer, or discharge completed.
- `alert.created` — New emergency or discrepancy notification triggered.
- `alert.acknowledged` — Alert acknowledged by authorized staff.
- `forecast.updated` — New 24–72h demand forecast batch published.

---

## 4. Forecast Output Schema (`oujai-data-science` → `oujai-backend` → Clients)

```json
{
  "forecast_run_id": "fc-20261028-1200",
  "generated_at_utc": "2026-10-28T12:00:00Z",
  "horizon_hours": 72,
  "is_synthetic_evaluation": true,
  "disclaimer": "Generated from synthetic hospital operational data. Not validated for clinical decision-making in real hospitals.",
  "model_comparison": {
    "primary_model_name": "HistGradientBoostingRegressor_LagFeatures",
    "baseline_model_name": "SeasonalNaive_168h",
    "validation_metrics": {
      "primary": { "mae": 0.68, "rmse": 0.89, "mape_pct": 8.4 },
      "baseline": { "mae": 1.12, "rmse": 1.45, "mape_pct": 13.9 }
    }
  },
  "predictions": [
    {
      "target_timestamp_utc": "2026-10-28T13:00:00Z",
      "department": "ICU",
      "capacity": 8,
      "predicted_occupied_beds": 6.4,
      "lower_ci_90": 5.2,
      "upper_ci_90": 7.6,
      "baseline_occupied_beds": 6.0
    }
  ]
}
```
