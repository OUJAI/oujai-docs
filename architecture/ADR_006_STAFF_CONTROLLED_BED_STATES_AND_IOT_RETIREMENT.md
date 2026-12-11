# ADR-006: Staff-Controlled Operational Bed States and IoT/MQTT Retirement

- **Status:** Accepted
- **Scope:** Operational bed-state authority and current project scope
- **Decision owners:** OUJAI project team

## Context

The project previously explored physical pressure sensors and MQTT telemetry. Sensor signals are not sufficient evidence to admit, discharge, reserve, or mark a bed ready. Operational readiness is a staff workflow and must remain authoritative.

## Decision

1. The backend database is the source of truth for operational bed states.
2. Operational states are AVAILABLE, RESERVED, OCCUPIED, CLEANING, and MAINTENANCE.
3. State changes are initiated by authorized staff workflows and validated by backend business rules.
4. Sensor signals, where encountered in historical artifacts, must never silently overwrite a staff-controlled operational state.
5. Physical IoT sensors, MQTT ingestion, Mosquitto, and the MQTT simulator are retired from the active OUJAI scope.
6. The historical simulator repository and code are retained until a separate archive/retention decision. This ADR does not authorize deletion or archival.

## Consequences

- MVP-1 must start and operate without an MQTT broker.
- Active Docker Compose services must not require Mosquitto or the simulator.
- Legacy MQTT code and documentation must be clearly marked as historical until safely removed in separately reviewed changes.
- Bed state changes require server-side authorization, database concurrency protection, and an auditable transaction.
