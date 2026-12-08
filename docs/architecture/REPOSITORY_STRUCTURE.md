# RealityLoop AI — Repository Structure

This document maps the repository layout and clarifies module boundaries. Frontend, backend, hardware examples, scripts, and deployment definitions remain strictly separated.

---

## Top-Level Directory Map

```text
RealityLoop-AI/
├── .env.example                 # Placeholder environment template for local development
├── .gitignore                   # Git exclusions (secrets, venvs, node_modules, build artifacts, local DBs)
├── .vercelignore                # Excludes backend/venvs/tests/raw CSVs from Vercel uploads
├── DEMO.md                      # MetroPT-3 compressor historical replay walkthrough
├── README.md                    # Project overview, local host-service setup, and deployment notes
├── START-HERE.md                # Quick-start commands for frontend-only local preview
├── package.json                 # Root npm scripts delegating frontend build/test and backend pytest
├── realityloop-free.patch       # Archived reference patch for MONGO_ONLY_INFRA single-service mode
├── render.yaml                  # Render Blueprint for the FastAPI web service
├── vercel.json                  # Vercel static build settings, SPA rewrites, and /api/v1 proxy rewrite
│
├── frontend/                    # Unified React 19 + TypeScript + Vite frontend (/ and /app)
│   ├── index.html               # Single HTML document entry point
│   ├── package.json             # Frontend dependencies and build/test/smoke scripts
│   ├── package-lock.json        # Locked npm dependency tree
│   ├── vite.config.ts           # Vite dev/preview configuration (/api/v1 -> http://127.0.0.1:8001)
│   ├── vitest.config.ts         # Vitest unit-test configuration (excludes e2e/)
│   ├── playwright.smoke.config.ts # Playwright config for local host-service integration smoke test
│   ├── tailwind.config.js       # Tailwind CSS theme and content paths
│   ├── postcss.config.js        # PostCSS / Autoprefixer configuration
│   ├── tsconfig.json            # Strict TypeScript compiler configuration
│   ├── e2e/
│   │   └── local-smoke.spec.ts  # End-to-end multi-tenant browser smoke journey
│   ├── scripts/
│   │   └── validate-vercel-env.mjs # Build-time validator for VITE_API_BASE_URL
│   └── src/
│       ├── main.tsx             # React root mount with ErrorBoundary
│       ├── router.tsx           # Client-side router splitting / and /app/*
│       ├── api.ts               # Fetch wrapper with credentials, CSRF token handling, and structured errors
│       ├── App.tsx              # Auth flows, workspace shell, and dashboard composition
│       ├── AssetRegistry.tsx    # Factory -> line -> machine -> component -> sensor management
│       ├── DeviceCredentials.tsx# Organization-scoped sensor credential issuance/rotation/revocation
│       ├── LineModelEditor.tsx  # React Flow 2D production-line editor and view switcher
│       ├── Line3DReview.tsx     # Saved-snapshot 3D viewer and WebGL-disabled SVG fallback
│       ├── line3d-renderer.ts   # Three.js equipment template geometry builder
│       ├── PresentationTwin.tsx # Visual conveyor digital-twin presentation view
│       ├── SensorImports.tsx    # Historical sensor CSV preview, mapping, and import tracking
│       ├── DashboardCharts.tsx  # Apache ECharts sensor visualization, bucketing, and layouts
│       ├── MetroReplay.tsx      # MetroPT-3 synchronized historical replay and Gemini evidence UI
│       ├── Esp32AnomalyDashboard.tsx # Live SSE / ESP32 CSV pattern comparison and Gemini analysis
│       ├── SimulationRuns.tsx   # SimPy run execution and stored-event replay controls
│       ├── ScenarioWorkspace.tsx# Baseline-vs-candidate scenario forks and chaos comparisons
│       ├── PhotoLineStarter.tsx # Consented line-photo upload and draft confirmation UI
│       ├── styles.css           # Tailwind layers and application styling
│       ├── components/
│       │   └── ErrorBoundary.tsx# Top-level React error boundary
│       ├── live/
│       │   └── useLiveReadings.ts # Authenticated SSE hook for bounded live sensor readings
│       └── landing/             # Public landing page (/), Three.js scene, and browser-local demo
│
├── backend/                     # Python 3.12+ FastAPI + PyMongo + Celery backend
│   ├── .python-version          # Target Python runtime version (3.12.8)
│   ├── pyproject.toml           # Project metadata, runtime dependencies, and pytest settings
│   ├── requirements.txt         # Direct production dependencies
│   ├── requirements.lock        # Pinned pip-compile production lockfile
│   ├── requirements-dev.txt     # Direct test/dev dependencies (pytest, httpx, mongomock)
│   ├── requirements-dev.lock    # Pinned pip-compile development lockfile
│   ├── app/
│   │   ├── main.py              # FastAPI app factory, lifespan, CORS, request IDs, error handlers
│   │   ├── api/routes/          # /api/v1 HTTP endpoints
│   │   │   ├── health.py        # GET /health/live and GET /health/ready
│   │   │   ├── auth.py          # Registration, email verification, recovery, sessions, CSRF
│   │   │   ├── assets.py        # Organization-isolated factory/line/machine/component/sensor CRUD
│   │   │   ├── line_models.py   # Production-line graph validation and immutable snapshots
│   │   │   ├── sensor_imports.py# CSV preview/upload, status polling, signed rejection downloads, Gemini evidence
│   │   │   ├── device_credentials.py # Scoped device bearer-key lifecycle
│   │   │   ├── telemetry.py     # Authenticated REST batch ingestion and sensor freshness endpoints
│   │   │   ├── live.py          # SSE live stream and periodic live Gemini analysis endpoints
│   │   │   ├── dashboards.py    # Raw/bucketed sensor queries, CSV export, layouts, alerts, overlays
│   │   │   ├── simulation_runs.py # SimPy run creation, cancellation, metrics, and replay events
│   │   │   ├── scenarios.py     # Scenario forks, chaos profiles, and paired comparisons
│   │   │   ├── photo_line_analysis.py # Consented multipart photo upload and draft confirmation
│   │   │   └── twin_validations.py # Conveyor exit-count twin validation endpoints
│   │   ├── core/
│   │   │   ├── config.py        # Pydantic BaseSettings and production security validators
│   │   │   ├── logging.py       # Structured UTC JSON log formatter
│   │   │   ├── security.py      # Argon2 password hashing and SHA-256 token hashing
│   │   │   ├── rate_limit.py    # Redis sliding-window and MongoDB TTL fallback rate limiters
│   │   │   └── mailer.py        # SMTP email delivery helper
│   │   ├── db/
│   │   │   ├── client.py        # Cached MongoClient and Redis client lifecycle
│   │   │   └── migrations/      # Explicit idempotent migration runner and versions (v0001..v0014)
│   │   ├── models/
│   │   │   └── documents.py     # Canonical document helpers and schemas
│   │   ├── simulation/
│   │   │   └── engine.py        # Deterministic SimPy discrete-event simulation engine
│   │   ├── telemetry/           # NormalizedReadingV1, CSV parser, S3 storage, MQTT, OPC UA, SQLite edge buffer
│   │   └── worker/              # Celery app and background task modules
│   └── tests/                   # Backend pytest unit/persistence/migration suite and fixtures
│
├── docs/                        # Product, domain, and architecture documentation
│   ├── BUILD_PROGRESS.md        # Chronological layer implementation and verification log
│   ├── DASHBOARD.md             # Dashboard query, aggregation, and overlay rules
│   ├── LIVE_SENSOR_INGESTION.md # Device credential and REST/MQTT/OPC UA specifications
│   ├── SENSOR_IMPORTS.md        # CSV import and NormalizedReadingV1 contract
│   ├── SIMULATION.md            # SimPy simulation pinning and determinism contract
│   ├── MILESTONE_1_REPORT.md    # Phase 1 Milestone 1 foundation audit and verification report
│   └── architecture/            # System architecture, setup guide, and ADRs
│       ├── SYSTEM_OVERVIEW.md
│       ├── REPOSITORY_STRUCTURE.md
│       ├── DEVELOPMENT_SETUP.md
│       └── decisions/
│           └── 0001-current-stack-and-migration.md
│
├── examples/
│   └── esp32-conveyor/          # PlatformIO ESP32 firmware example for conveyor telemetry
├── infra/
│   └── mongodb-init.js          # Local MongoDB initialization reference script
├── scripts/
│   └── local-smoke.mjs          # Host-based (no-container) local end-to-end smoke test runner
└── tests/
    ├── model.test.mjs           # Node assertions for landing bottleneck/capacity/CSV model
    └── run-backend-tests.mjs    # Cross-platform pytest launcher resolving backend/.venv-dev*
```

---

## Key Architectural Boundaries

1. **No Generated Build Edits**: `frontend/dist/` is generated solely by `npm run build:frontend` and excluded from Git.
2. **Frontend vs. Backend Separation**: `frontend/` contains zero database drivers, provider credentials, or secret keys. All privileged operations execute in `backend/app/`.
3. **Explicit Migrations Only**: `backend/app/db/migrations/runner.py` is invoked explicitly during local setup or release pipelines—never implicitly on web server import or boot.
4. **Test Isolation**: Unit tests under `backend/tests/` use `mongomock` and in-memory storage/queue doubles so `npm run test:backend` runs deterministically offline without touching external services. Live loopback integration testing is isolated in `scripts/local-smoke.mjs`, which rejects any non-loopback host.
