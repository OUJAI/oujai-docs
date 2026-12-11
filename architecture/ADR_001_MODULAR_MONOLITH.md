> **Historical note:** This ADR records the initial architecture decision. Its MQTT and WebSocket runtime assumptions are partially superseded by ADR-003 and ADR-006. The modular-monolith and PostgreSQL decisions remain in effect.

# ADR-001: Adoption of FastAPI Modular Monolith and Explicit Technology Boundaries

- **Status:** Accepted
- **Date:** 2026-10-28
- **Deciders:** OUJAI Four-Student Engineering Team

## Context
OUJAI is an 18-week graduation project built by four students (1 IT student, 3 Data Science students). The system requires real-time MQTT telemetry ingestion for 30 beds, relational state management, RBAC for 5 roles, WebSocket live updates, historical KPI analytics, and 24–72 hour bed-demand forecasting across web (3D/2D) and Flutter mobile clients.

## Decision
1. **Modular Monolith Backend:** All backend capabilities reside in `oujai-backend` as cleanly separated internal Python packages (`app/api`, `app/models`, `app/schemas`, `app/services`, `app/core`) sharing a single PostgreSQL 16 database.
2. **In-Process WebSocket Broadcast & MQTT Worker:** For a 30-bed floor (~1 message every few seconds per bed), FastAPI's async event loop + PostgreSQL + Mosquitto handles the load with sub-50ms latency without requiring Redis pub/sub or distributed message queues.
3. **Browser-Native 3D with 2D Fallback:** `oujai-web` uses Three.js / `@react-three/fiber` for the 3D ward view and a clean SVG 2D floorplan fallback, avoiding heavy game engines like Unity.

## Explicit Exclusions
- **No Microservices:** Prevents distributed transaction overhead and deployment sprawl for a 4-person team.
- **No Firebase Realtime Database:** Keeps relational integrity and RBAC centralized in PostgreSQL.
- **No Redis / No Kubernetes / No Unity:** Eliminates unnecessary infrastructure complexity.
