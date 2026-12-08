# ADR 0001: Preserve Current React + Vite and FastAPI + MongoDB Stack During Phase 1 Foundation

- **Status**: Accepted
- **Date**: 2026-12-08
- **Milestone**: Phase 1 — Milestone 1 (Project Foundation)

---

## 1. Context

RealityLoop AI is an active multi-tenant manufacturing digital-twin SaaS codebase with substantial working functionality already implemented and verified across multiple layers:

- **Frontend**: Unified React 19 + TypeScript + Vite SPA serving the public landing experience (`/`), no-login conveyor presentation twin (`/app/demo`), and authenticated workspace (`/app/*`) featuring React Flow 2D line modeling, Three.js 3D snapshot review, and Apache ECharts telemetry dashboards.
- **Backend**: Python 3.12+ FastAPI service (`/api/v1`) with Argon2 password hashing, server-side `HttpOnly` cookie sessions, CSRF protection, rate limiting, structured JSON logging, request-ID tracing, and Celery background tasks.
- **Data & Persistence**: MongoDB accessed via PyMongo, governed by 12 explicit, idempotent schema/index migrations (`v0001`–`v0009`, `v0012`–`v0014`), MongoDB JSON Schema collection validators, transaction-aware multi-document operations, Redis broker/rate-limit integration (with `MONGO_ONLY_INFRA` fallback), and private S3-compatible object storage.
- **Deployment**: Split cloud deployment with static frontend hosting on Vercel (`vercel.json`) and Python web/worker hosting on Render (`render.yaml`).

Long-term architectural discussions for future phases of RealityLoop AI have considered a potential target stack involving **Next.js** on the frontend and **PostgreSQL** (with SQLAlchemy and Alembic) for relational persistence alongside specialized time-series storage.

Mixing Next.js or PostgreSQL/SQLAlchemy/Alembic constructs prematurely into the current React + Vite + PyMongo repository would create dual routing frameworks, split persistence models, unverified cross-store transactions, and regressions across the 70 existing backend tests and working frontend workflows.

---

## 2. Decision

For **Phase 1 — Milestone 1 (Project Foundation)** and until an explicit, dedicated migration milestone is approved:

1. **Preserve React + Vite** as the sole frontend framework and build pipeline (`frontend/`). Do **not** introduce Next.js, App Router/Pages Router directories, or SSR runtime dependencies.
2. **Preserve FastAPI + Pydantic v2** as the sole backend HTTP framework (`backend/app/`).
3. **Preserve MongoDB + PyMongo** and the existing explicit migration runner (`backend/app/db/migrations/runner.py`) as the authoritative persistence and schema-evolution mechanism. Do **not** introduce PostgreSQL, SQLAlchemy, or Alembic.
4. **Preserve Redis + Celery + S3-compatible object storage** (along with the supported `MONGO_ONLY_INFRA` operating mode) for queuing, rate limiting, and file retention.
5. **Preserve Vercel (`vercel.json`) and Render (`render.yaml`)** deployment definitions without breaking existing deployment regression tests (`backend/tests/test_deployment_fixes.py`).

---

## 3. Comparison: Current Stack vs. Proposed Future Stack

| Layer | Current Implemented Stack (Preserved) | Proposed Long-Term Stack (Future Consideration) |
| :--- | :--- | :--- |
| **Frontend Framework** | React 19 + TypeScript + Vite 6 SPA (`/` and `/app/*`) | Next.js (React Server/Client Components, file-system routing) |
| **2D / 3D / Charts** | `@xyflow/react` 12, `three` 0.180, `echarts` 5.6, Tailwind CSS 3.4 | Retained (`@xyflow/react`, `three`, `echarts`, Tailwind CSS) |
| **Backend API** | FastAPI + Uvicorn (`/api/v1`) | FastAPI modular domain services (`/api/v1`) |
| **Primary Operational DB** | MongoDB (`pymongo`, `$jsonSchema` validators, replica-set transactions) | PostgreSQL (relational constraints, foreign keys, row-level security) |
| **Telemetry Time-Series** | MongoDB `sensor_readings` with `(organization_id, event_key)` unique index | PostgreSQL / TimescaleDB hypertables or dedicated time-series store |
| **ORM / Data Access** | Explicit PyMongo collection operations + `documents.py` contracts | SQLAlchemy 2.x async/sync ORM + repository boundary |
| **Schema Migrations** | Explicit Python runner (`app.db.migrations.runner`, `schema_migrations`) | Alembic versioned SQL migrations |
| **Async Jobs & Broker** | Celery 5.5 + Redis 5 (`rediss://` TLS in production) | Celery / task workers + Redis |
| **Hosting** | Vercel (static SPA + `/api/v1` proxy rewrite) + Render (Python API/worker) | Cloud frontend hosting + managed container/PaaS API, workers, and managed DB |

---

## 4. Migration Considerations for Future Phases

If and when leadership approves a migration to Next.js or PostgreSQL in a dedicated future milestone, the transition must follow strict strangler and data-contract principles rather than an in-place rewrite:

### 4.1 Database Migration Considerations (MongoDB -> PostgreSQL)
1. **Tenant Isolation & Identifiers**: Current domain records and API payloads use 24-character hex MongoDB `ObjectId`s scoped by `organization_id` on every query. Moving to PostgreSQL requires deciding whether external API identifiers transition to UUIDv7/UUIDv4 or preserve string ID compatibility, and enforcing PostgreSQL foreign keys plus Row-Level Security (RLS) by `organization_id`.
2. **Immutable Snapshots & Graph Payloads**: `production_line_versions`, `simulation_runs`, `scenarios`, and `twin_validations` store deeply nested, immutable JSON snapshots (nodes, edges, recipes, assumptions, hashes). In PostgreSQL, relational metadata columns (`id`, `organization_id`, `line_id`, `version_number`, `snapshot_hash`, `created_at`) should pair with validated `JSONB` columns for immutable graph payloads rather than over-normalizing frozen historical snapshots.
3. **Telemetry Idempotency (`NormalizedReadingV1`)**: `sensor_readings` currently relies on a deterministic SHA-256 `event_key` unique per `organization_id`. Any relational/TimescaleDB target must preserve the exact `(organization_id, event_key)` uniqueness guarantee and UTC `event_time_utc` semantics so CSV retries, MQTT QoS-1 redeliveries, and edge-buffer flushes remain idempotent.
4. **Repository Abstraction First**: Before introducing SQLAlchemy or Alembic, route handlers that currently call PyMongo collections directly (`database.factories`, `database.sensor_readings`, etc.) should first be isolated behind storage-agnostic Python repository interfaces so dual-read/dual-write or cutover testing can be verified cleanly.

### 4.2 Frontend Migration Considerations (Vite SPA -> Next.js)
1. **Browser-Heavy Interactive Canvases**: Three.js (`Line3DReview`, `PresentationTwin`, landing `factory.js`), React Flow (`LineModelEditor`), and Apache ECharts (`DashboardCharts`) depend on browser DOM/WebGL APIs (`window`, `WebGLRenderingContext`, `ResizeObserver`). Under Next.js, these modules would still execute strictly as client-only (`"use client"`, `ssr: false`) components.
2. **Unified Routing & Auth Cookies**: The current Vite build serves `/` and `/app/*` as a zero-compute static bundle on Vercel with `/api/v1/*` proxied to FastAPI, keeping `HttpOnly` session cookies (`rl_session`) and CSRF cookies (`rl_csrf`) reliable. Moving to Next.js introduces Node/Edge server runtimes on Vercel and requires careful cookie-forwarding rules across Server Components, Route Handlers, and browser fetches.
3. **Cost-Benefit Gate**: Because the public landing page is already static and the authenticated `/app` workspace is a stateful engineering canvas, a Next.js migration should only be scheduled if server-rendered marketing/SEO pages, BFF edge middleware, or SSR data prefetching provide clear product value that outweighs static SPA simplicity.

---

## 5. Consequences

- **Positive**: Zero regression risk to existing features; builds and all automated tests (`npm test`, `npm run test:backend`) continue passing immediately; developer onboarding has one unambiguous stack to configure and run.
- **Negative / Trade-off**: Route handlers remain coupled to PyMongo collection semantics for now, and developers must consult this ADR so future relational or Next.js concepts are not mixed into MongoDB/Vite modules prematurely.
