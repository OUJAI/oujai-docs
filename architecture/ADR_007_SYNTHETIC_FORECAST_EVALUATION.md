# ADR-007: Synthetic Forecast Evaluation and Zero-Safe MAPE

- **Status:** Accepted
- **Scope:** GP-I / MVP-1 forecasting
- **Decision owners:** OUJAI project team

## Context

OUJAI forecasting is developed and evaluated using synthetic hospital operational data. Metrics on synthetic patterns are useful for validating the data pipeline, training workflow, and evaluation mechanics, but they cannot establish predictive validity in a real hospital.

## Decision

1. GP-I forecast horizon is the next 24 hours at hourly resolution, by department.
2. Compare Ridge_Lag24_48_168_Cyclical with the SeasonalNaive_168h baseline.
3. Report MAE and RMSE.
4. MAPE is null when the actual occupancy series includes zero values under the agreed zero-denominator rule; do not emit infinity or a misleading percentage.
5. All forecast outputs and presentations must carry an explicit synthetic-data / non-clinical-validity disclaimer.
6. GP-II may extend the forecast horizon to 24–72 hours after the model, evaluation protocol, and output schema are approved.

## Consequences

- GP-I results validate pipeline mechanics only.
- Claims about clinical accuracy or real-world hospital performance are prohibited.
- Forecast output schemas must identify model version, generation time, target time, department, and synthetic-data status.
