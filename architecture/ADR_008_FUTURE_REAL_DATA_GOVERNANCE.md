# ADR-008: Governance Prerequisites for Any Future Real-Data Pilot

- **Status:** Accepted
- **Scope:** Any proposed future use of real hospital operational or patient-linked data
- **Decision owners:** OUJAI project team, subject to institutional and legal approval

## Context

The current OUJAI project is synthetic-data-only. Any future pilot involving real hospital data would introduce privacy, security, legal, ethical, and institutional risks outside the current academic prototype scope.

## Decision

No real-data pilot may begin until all applicable prerequisites are documented and approved, including:

1. Institutional / IRB or equivalent ethics approval.
2. Legal and data-protection review.
3. A data processing agreement (DPA) or equivalent written data-sharing basis where applicable.
4. TLS for data in transit and hardened secret management.
5. Access control, least privilege, auditability, retention limits, and incident response procedures.
6. A documented data minimization and de-identification approach reviewed by the institution.

The existence of this ADR is not approval to collect, import, or process real data.

## Consequences

- All current repositories, tests, and demonstrations remain synthetic-only.
- No real patient data may be added while prerequisites are pending.
- Any pilot proposal requires a separate scope review and formal authorization.
