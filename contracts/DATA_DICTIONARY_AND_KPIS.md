# OUJAI — Synthetic Data Dictionary & KPI Formulas

## 1. The 30-Bed Floor Inventory
| Department Code | Department Name | Bed Count | Bed IDs | 3D Zone Coordinates (X, Z meters) |
| :--- | :--- | :--- | :--- | :--- |
| `ER` | Emergency Department | 10 | `ER-01` .. `ER-10` | West Wing (`X: 0..20`, `Z: 0..15`) |
| `ICU` | Intensive Care Unit | 8 | `ICU-01` .. `ICU-08` | North Critical Core (`X: 22..40`, `Z: 0..15`) |
| `GW` | General Ward | 12 | `GW-01` .. `GW-12` | East Inpatient Wing (`X: 0..40`, `Z: 18..32`) |
| **Total** | **Floor Total** | **30** | **30 Unique IDs** | Single Floor Digital Twin |

---

## 2. Core Relational Entities (`PostgreSQL 16`)
1. **`users`**: `id (UUID)`, `username`, `password_hash`, `role (ADMIN|BED_MANAGER|NURSE|DOCTOR|VIEWER)`, `assigned_department`, `is_active`.
2. **`beds`**: `bed_id (PK, VARCHAR(10))`, `department (ER|ICU|GW)`, `room_code`, `pos_x`, `pos_y`, `pos_z`, `operational_state (AVAILABLE|OCCUPIED|RESERVED|CLEANING|MAINTENANCE)`, `last_sensor_state (OCCUPIED_SIGNAL|EMPTY_SIGNAL|SENSOR_FAULT)`, `active_episode_id (FK nullable)`, `updated_at`.
3. **`synthetic_episodes`**: `episode_id (PK, e.g. EPI-SYN-2026-0001)`, `synthetic_patient_code (e.g. PAT-SYN-0042)`, `age_bracket (e.g. 50-59)`, `acuity_level (1..5)`, `admitted_at`, `discharged_at (nullable)`, `status (ACTIVE|DISCHARGED)`. *(Zero real names, zero clinical notes, zero real diagnoses).*
4. **`bed_state_transitions`**: `id`, `bed_id`, `episode_id (nullable)`, `from_state`, `to_state`, `trigger_source (STAFF_API|MQTT_RULE|SYSTEM_SEED)`, `actor_user_id (nullable)`, `transitioned_at`.
5. **`patient_transfers`**: `id`, `episode_id`, `from_department`, `from_bed_id`, `to_department`, `to_bed_id`, `requested_at`, `completed_at`.
6. **`telemetry_events`**: `id`, `event_id`, `bed_id`, `pressure_kpa`, `occupied_signal`, `sensor_health`, `recorded_at`.
7. **`operational_alerts`**: `id`, `bed_id`, `department`, `severity (INFO|WARNING|CRITICAL)`, `alert_type`, `message`, `status (OPEN|ACKNOWLEDGED|RESOLVED)`, `created_at`, `acknowledged_by`, `acknowledged_at`.
8. **`bed_demand_forecasts`**: `id`, `forecast_run_id`, `department`, `target_timestamp_utc`, `horizon_hours`, `predicted_occupied_beds`, `lower_ci_90`, `upper_ci_90`, `baseline_occupied_beds`, `model_version`.

---

## 3. Official KPI Definitions & Mathematical Formulas (Member 4 — DS-3)

All KPI calculations implemented in `oujai-data-science` and served by `oujai-backend` must adhere to these exact formulas:

1. **Bed Occupancy Rate (BOR %):**
   $$\text{BOR}(\%) = \left( \frac{\sum \text{Occupied Bed-Hours in Period}}{\text{Available Bed Capacity} \times \text{Total Hours in Period}} \right) \times 100$$
   - Calculated per department (`ER` capacity=10, `ICU` capacity=8, `GW` capacity=12) and floor-wide (capacity=30).
   - Beds in `MAINTENANCE` are tracked both in Gross BOR (denominator = total physical beds) and Net BOR (denominator = physical beds minus maintenance bed-hours).

2. **Average Length of Stay (ALOS in Hours):**
   $$\text{ALOS} = \frac{\sum_{i=1}^{N} (\text{discharged\_at}_i - \text{admitted\_at}_i)}{N_{\text{completed episodes}}}$$

3. **Bed Turnaround Time (BTT in Minutes):**
   $$\text{BTT} = \text{Mean}\left( t_{\text{CLEANING} \to \text{AVAILABLE}} - t_{\text{OCCUPIED} \to \text{CLEANING}} \right)$$

4. **Inter-Department Transfer Wait Time (Boarding Delay in Minutes):**
   $$\text{Transfer Wait} = \text{Mean}\left( t_{\text{transfer completed}} - t_{\text{transfer requested}} \right)$$

5. **Forecast Accuracy Metrics (Member 3 — DS-2):**
   - **MAE:** $\frac{1}{n}\sum |y_t - \hat{y}_t|$
   - **RMSE:** $\sqrt{\frac{1}{n}\sum (y_t - \hat{y}_t)^2}$
   - **MAPE (%):** Report a numeric MAPE only when every actual value in the evaluation window is greater than zero. If any actual occupancy value is zero, report MAPE as `null` for that evaluation window; do not silently calculate a partial masked percentage or emit infinity. MAE and RMSE remain reportable.
