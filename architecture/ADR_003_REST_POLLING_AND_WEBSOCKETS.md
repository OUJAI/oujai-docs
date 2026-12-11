# ADR-003: REST Polling for MVP-1 and Deferred WebSockets

- **Status:** Accepted
- **Scope:** GP-I / MVP-1 communication architecture
- **Decision owners:** OUJAI project team

## Context

The MVP must remain implementable, testable, and demonstrable on a local single-host deployment without introducing unnecessary real-time infrastructure complexity. Web and mobile clients need current operational bed and alert information, but MVP-1 does not require server-push delivery.

## Decision

1. MVP-1 uses authenticated REST/JSON APIs.
2. Web and mobile clients use polling or explicit refresh for operational updates.
3. WebSockets are deferred to GP II and require a separately approved event contract, authentication model, reconnect behavior, and integration tests.
4. Clients must not rely on WebSocket events for MVP-1 correctness.
5. MQTT is not part of the active MVP-1 transport path.

## Consequences

- MVP-1 backend and clients can be integrated using the published REST contract.
- WebSocket code and event schemas must not be treated as MVP-1 requirements.
- GP-II WebSocket adoption is a planned extension, not a current runtime dependency.
