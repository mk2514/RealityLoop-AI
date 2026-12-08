# RealityLoop AI — System Overview

## 1. Purpose and Product Scope

RealityLoop AI is a multi-tenant manufacturing digital-twin and operational intelligence SaaS platform. Organizations register isolated workspaces to model factories and production lines, ingest historical and live industrial telemetry, inspect 2D/3D line snapshots, execute deterministic discrete-event simulations, compare operational scenarios, validate digital-twin accuracy against independent observations, and run bounded Gemini evidence analyses.

The platform enforces a strict boundary between:
- **Public / Browser-Local Surfaces (`/` and `/app/demo`)**: Interactive marketing landing page, Three.js factory demonstration, browser-local CSV capacity sample, and no-login conveyor presentation twin. None of this browser-local state is imported into authenticated workspaces.
- **Authenticated Multi-Tenant Workspaces (`/app` and `/api/v1`)**: Server-side session-authenticated, CSRF-protected, organization-scoped factory models, telemetry pipelines, simulations, scenarios, and validations persisted in MongoDB.

---

## 2. Current Runtime Architecture

```
+-----------------------------------------------------------------------------------+
|                              Browser / Client Layer                               |
|                                                                                   |
|  Unified Vite + React 19 + TypeScript SPA                                         |
|  - /           : Public landing page + Three.js factory demo (browser-local)      |
|  - /app/demo   : No-login conveyor presentation twin                              |
|  - /app/*      : Authenticated workspace (React Flow 2D, Three.js 3D, ECharts)    |
+-----------------------------------------+-----------------------------------------+
                                          |
                     HTTPS / Same-Origin Proxy (/api/v1)
        Local: Vite dev/preview proxy -> http://127.0.0.1:8001/api/v1
        Cloud: Vercel rewrite (/api/v1/*) or explicit VITE_API_BASE_URL + CORS
                                          |
                                          v
+-----------------------------------------------------------------------------------+
|                           FastAPI Application Service                             |
|                           (backend/app/main.py — /api/v1)                         |
|                                                                                   |
|  Cross-Cutting Middleware & Core:                                                 |
|  - Request Context (UUID X-Request-ID generation/propagation)                     |
|  - Credentialed CORS (explicit FRONTEND_ORIGINS)                                  |
|  - Structured JSON Logging (JsonFormatter) & Safe Error Envelope                  |
|  - Argon2 Password Hashing, HttpOnly Sessions, Double-Submit CSRF, Rate Limits    |
|                                                                                   |
|  Domain Routers:                                                                  |
|  - /health (/live, /ready)            - /telemetry & /device-credentials          |
|  - /auth                              - /live (SSE live reading fanout)           |
|  - /factories, /lines, /machines...   - /simulation-runs & /scenarios             |
|  - /line-models (immutable snapshots) - /dashboards                               |
|  - /sensor-imports                    - /photo-line-analysis & /twin-validations  |
+--------+--------------------+---------------------+--------------------+----------+
         |                    |                     |                    |
         v                    v                     v                    v
+----------------+   +-----------------+   +-----------------+   +------------------+
|    MongoDB     |   |      Redis      |   |  S3-Compatible  |   |   SMTP & Gemini  |
|   (PyMongo)    |   | (Broker/Limits) |   | Object Storage  |   |External Providers|
|                |   |                 |   |                 |   |                  |
| - Tenant docs  |   | - Celery broker |   | - Private CSV   |   | - Verification & |
| - Line versions|   | - Result store  |   |   uploads       |   |   reset emails   |
| - Normalized   |   | - Auth rate     |   | - Signed row-   |   | - Bounded Gemini |
|   readings     |   |   windows*      |   |   error reports |   |   evidence/photo |
| - Explicit     |   |                 |   |                 |   |   analysis       |
|   migrations   |   +--------+--------+   +--------+--------+   +------------------+
+--------+-------+            |                     ^
         ^                    v                     |
         |           +-----------------+            |
         +-----------+  Celery Worker  +------------+
                     | (app.worker.*)  |
                     |                 |
                     | - CSV imports   |
                     | - SimPy runs    |
                     | - Photo drafts  |
                     | - Validations   |
                     | - Optional MQTT |
                     +-----------------+

* When MONGO_ONLY_INFRA=true, auth rate limiting falls back to MongoDB TTL collection
  `auth_rate_windows` and `/api/v1/health/ready` checks MongoDB + SMTP only.
```

---

## 3. Core Subsystems

### 3.1 Frontend Application (`frontend/`)
- **Single Entry Point**: `frontend/index.html` mounts `frontend/src/main.tsx` and the custom History API router (`frontend/src/router.tsx`).
- **Landing Experience (`frontend/src/landing/`)**: Scoped styles, Three.js scene (`factory.js`), deterministic bottleneck/capacity model (`model.js`), and interactive demo (`demo.js`) with reduced-motion support.
- **Workspace Modules (`frontend/src/`)**:
  - `App.tsx`: Account registration, email verification, recovery, login, onboarding checklist, and top-level workspace shell.
  - `AssetRegistry.tsx` & `DeviceCredentials.tsx`: CRUD and lifecycle management for `factory -> line -> machine -> component -> sensor`, plus scoped device API keys.
  - `LineModelEditor.tsx`: React Flow (`@xyflow/react`) 2D graph editor with port/routing/rework validation, undo/redo, revision-checked saves, and immutable snapshots.
  - `Line3DReview.tsx` & `line3d-renderer.ts`: Three.js orthographic/isometric review of saved line snapshots with an accessible SVG schematic fallback when WebGL is unavailable.
  - `PresentationTwin.tsx`: Visual conveyor twin accessible inside the editor view switch and publicly at `/app/demo`.
  - `SensorImports.tsx`, `MetroReplay.tsx`, `Esp32AnomalyDashboard.tsx`, `DashboardCharts.tsx`: Apache ECharts telemetry dashboards, historical CSV import workflows, MetroPT-3 compressor replay, live SSE reading window, and bounded Gemini anomaly/evidence analysis.
  - `SimulationRuns.tsx` & `ScenarioWorkspace.tsx`: SimPy discrete-event simulation execution, stored-event replay, chaos profiles, and paired baseline-vs-candidate scenario comparisons.
  - `PhotoLineStarter.tsx`: Consented line-photo upload and schema-validated draft confirmation workflow.

### 3.2 Backend API and Worker (`backend/app/`)
- **API Framework**: FastAPI `0.115.14` with Pydantic v2 / `pydantic-settings` configuration (`backend/app/core/config.py`).
- **Authentication & Tenant Isolation**:
  - Passwords hashed with Argon2 via `pwdlib[argon2]`; session and verification/reset tokens stored as SHA-256 digests (`backend/app/core/security.py`).
  - Server-side sessions delivered via `HttpOnly` cookies (`rl_session`) paired with a CSRF token (`rl_csrf` / `X-CSRF-Token`) on state-changing requests.
  - All domain queries scope reads and writes by `organization_id`; cross-organization ID probes return denial (`404`) without leaking existence.
- **Database & Explicit Migrations (`backend/app/db/`)**:
  - PyMongo `4.13.2` connects to MongoDB (`RealityLoop` database by default).
  - Schema validators and indexes are managed through 12 explicit, versioned, idempotent Python migrations recorded in `schema_migrations` (`v0001`–`v0009`, `v0012`–`v0014`). Migrations never auto-execute on API startup.
- **Telemetry & Industrial Edge (`backend/app/telemetry/`)**:
  - Canonical `NormalizedReadingV1` contract with deterministic SHA-256 `event_key` deduplication (see [`docs/SENSOR_IMPORTS.md`](../SENSOR_IMPORTS.md) and [`docs/LIVE_SENSOR_INGESTION.md`](../LIVE_SENSOR_INGESTION.md)).
  - Supports bounded UTF-8 CSV imports, bearer-authenticated REST batches, QoS-1 TLS MQTT subscription (`paho-mqtt`), read-only OPC UA polling (`asyncua`), SQLite edge outbox buffering (`edge_buffer.py`), and in-process SSE live streaming (`live_fanout.py`).
- **Simulation & Twin Validation (`backend/app/simulation/`, `backend/app/worker/`)**:
  - Deterministic SimPy `4.1.1` engine operating strictly on immutable `production_line_versions` snapshots (see [`docs/SIMULATION.md`](../SIMULATION.md)).
  - Twin validation compares pinned simulated completions against independent observed counter readings (`v0014_twin_validations`).

---

## 4. Deployment Topology

- **Frontend (`vercel.json`)**: Deployed as a static Vite build (`frontend/dist`) on Vercel. Rewrites `/app` and `/app/*` to `/index.html`, proxies `/api/v1/*` to `https://realityloop-api.onrender.com/api/v1/$1` (with `no-cache` / `X-Accel-Buffering: no` headers on `/api/v1/live/stream`), and leaves static assets untouched.
- **Backend (`render.yaml`)**: Deployed on Render from `backend/` using `pip install -r requirements.lock` and `uvicorn app.main:app`, probed via `healthCheckPath: /api/v1/health/live`. Supports `MONGO_ONLY_INFRA=true` for single-service operation before Redis, S3, and a separate Celery worker are provisioned, as well as full Redis + Celery + S3 multi-service operation.

---

## 5. Related Domain Documentation

- [`docs/BUILD_PROGRESS.md`](../BUILD_PROGRESS.md) — Delivered feature layers, verification history, and known functional boundaries.
- [`docs/SENSOR_IMPORTS.md`](../SENSOR_IMPORTS.md) — `NormalizedReadingV1` schema, SHA-256 event keys, and CSV import lifecycle.
- [`docs/LIVE_SENSOR_INGESTION.md`](../LIVE_SENSOR_INGESTION.md) — Device credentials, REST/MQTT/OPC UA ingestion, and edge outbox buffering.
- [`docs/SIMULATION.md`](../SIMULATION.md) — SimPy determinism, snapshot pinning, and stored-event replay.
- [`docs/DASHBOARD.md`](../DASHBOARD.md) — Canonical UTC aggregation, gap-safe bucketing, layouts, alerts, and simulation overlays.
