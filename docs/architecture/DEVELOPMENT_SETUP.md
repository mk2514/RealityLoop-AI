# RealityLoop AI — Windows 11 / PowerShell Development Setup

This guide documents the verified host-based Windows 11 PowerShell workflow for RealityLoop AI. No Docker containers are required.

---

## 1. Prerequisites

| Tool | Required / Verified Version | Purpose |
| :--- | :--- | :--- |
| **Windows PowerShell** | Windows PowerShell 5.1+ (Windows 11) | Local shell for setup, servers, and verification |
| **Git** | 2.40+ | Source control (`phase1/m1-foundation` / feature branches) |
| **Node.js & npm** | Node.js 20 LTS+ (verified on `v24.18.1` / npm `11.16.0`) | Unified Vite frontend, Vitest, and test orchestration scripts |
| **Python** | Python 3.12 (`3.12.8` pinned in `backend/.python-version`; `>=3.12` in `backend/pyproject.toml`, verified wheel compatibility on Python 3.12 & 3.13) | FastAPI backend, Celery worker, migrations, and pytest suite |

### Optional Local Host Services (Only Needed for Full End-to-End Workspace Actions & `npm run smoke:local`)
Frontend development, the public landing demo (`/`), the presentation twin (`/app/demo`), frontend tests (`npm test`), and offline backend unit tests (`npm run test:backend`) **do not** require these services:
- **MongoDB** (`mongod` + `mongosh`) running locally on `127.0.0.1:27017` initialized as single-node replica set `rs0` (required for multi-document transactions).
- **Redis-compatible server** on `127.0.0.1:6379` (e.g., via WSL `redis-server` or native Windows Redis-compatible service).
- **Mailpit** standalone binary (`--listen 127.0.0.1:8025 --smtp 127.0.0.1:1025`) for local verification/reset emails.
- **MinIO** standalone binary (`127.0.0.1:9000`) + `mc` client with private bucket `realityloop-local` for CSV imports and photo analysis.

---

## 2. Node.js and Frontend Setup

From the repository root (`D:\Reality Loop`):

```powershell
# Verify Node.js and npm
node -v
npm -v

# Install locked frontend dependencies cleanly from frontend/package-lock.json
npm --prefix frontend ci
```

---

## 3. Python and Backend Virtual Environment Setup

`tests/run-backend-tests.mjs` automatically discovers `backend\.venv-dev\Scripts\python.exe` (and `.gitignore` excludes `backend/.venv*/`). Create the virtual environment there and install the pinned development lockfile:

```powershell
# Check installed Python versions via the Windows Python Launcher
py --list

# Create backend/.venv-dev using Python 3.12 (preferred) or Python 3.12+ (`py -3`)
py -3.12 -m venv backend\.venv-dev
# Fallback if Python 3.13+ is the active 3.12+ interpreter on the workstation:
# py -3 -m venv backend\.venv-dev

# Install pinned backend + test dependencies from the lockfile (never install globally)
.\backend\.venv-dev\Scripts\python.exe -m pip install -r backend\requirements-dev.lock

# Verify dependency consistency
.\backend\.venv-dev\Scripts\python.exe -m pip check
```

> **Important**: Do not run global `pip install`, and do not overwrite `backend\requirements.lock` or `backend\requirements-dev.lock` unless an explicit dependency upgrade is approved.

---

## 4. Environment Configuration (`.env`)

1. Copy `.env.example` to `.env` in the repository root when running the backend locally:
   ```powershell
   if (-not (Test-Path .env)) { Copy-Item .env.example .env }
   ```
2. Keep local-only loopback URLs (`127.0.0.1` / `localhost`) in `.env`. Never place production database URIs, Render secrets, or third-party credentials in `.env.example` or commit `.env` to Git.
3. Key local settings in `.env`:
   - `ENVIRONMENT=development`
   - `MONGO_URI=mongodb://127.0.0.1:27017/RealityLoop?replicaSet=rs0`
   - `REDIS_URL=redis://localhost:6379/0`
   - `FRONTEND_ORIGINS=http://localhost:5173`
   - `PUBLIC_APP_URL=http://127.0.0.1:5173`
   - `VITE_API_BASE_URL=/api/v1`
   - `S3_ENDPOINT_URL=http://127.0.0.1:9000` and `S3_BUCKET=realityloop-local`
   - `SMTP_HOST=localhost` and `SMTP_PORT=1025`
   - `MONGO_ONLY_INFRA=false` (or set `MONGO_ONLY_INFRA=true` when testing API + MongoDB + SMTP without Redis/MinIO)

---

## 5. Starting the Services Locally

Run each process in its own PowerShell terminal from the repository root (`D:\Reality Loop`).

### 5.1 Start the Frontend (`http://localhost:5173`)

```powershell
npm run dev:frontend
```

- `/` serves the public landing page and browser-local sample demo.
- `/app/demo` opens the no-login conveyor presentation twin.
- `/app` opens the React workspace application.
- Vite proxies `/api/v1` requests to `http://127.0.0.1:8001`. If FastAPI is not running, public and presentation routes still work and workspace actions display a clean service-unavailable notice.

### 5.2 Run MongoDB Migrations (When Local MongoDB `rs0` Is Running)

Migrations do **not** run automatically on FastAPI startup. Run them explicitly once against your local MongoDB instance:

```powershell
$env:PYTHONPATH = (Resolve-Path .\backend).Path
.\backend\.venv-dev\Scripts\python.exe -m app.db.migrations.runner
```

Running the migration command a second time is safe and idempotent (`MongoDB schema is up to date.`).

### 5.3 Start the FastAPI Backend (`http://127.0.0.1:8001`)

```powershell
$env:PYTHONPATH = (Resolve-Path .\backend).Path
.\backend\.venv-dev\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

Verify health checks in another PowerShell terminal:

```powershell
# Process liveness (always 200 OK when Uvicorn is running, even without external services)
Invoke-RestMethod -Uri "http://127.0.0.1:8001/api/v1/health/live"

# Dependency readiness (200 OK when configured services are reachable; 503 Not Ready otherwise)
Invoke-WebRequest -Uri "http://127.0.0.1:8001/api/v1/health/ready" -SkipHttpErrorCheck
```

*(Note: In Windows PowerShell 5.1, omit `-SkipHttpErrorCheck` and wrap `Invoke-WebRequest` in `try/catch` to inspect HTTP `503` responses.)*

### 5.4 Start the Celery Worker (When Local Redis, MongoDB, and MinIO Are Running)

Windows requires Celery's `--pool=solo` execution pool:

```powershell
$env:PYTHONPATH = (Resolve-Path .\backend).Path
.\backend\.venv-dev\Scripts\python.exe -m celery -A app.worker.celery_app:celery_app worker --loglevel=INFO --pool=solo
```

For full native host-service commands to launch `mongod` (`--replSet rs0`), WSL `redis-server`, `mailpit`, and `minio.exe`, see the **Local integration smoke test (no containers)** section in [`README.md`](../../README.md).

---

## 6. Test and Verification Commands

Run these from the repository root (`D:\Reality Loop`):

| Command | What It Verifies | External Services Required? |
| :--- | :--- | :--- |
| `npm run build:frontend` | Validates `VITE_API_BASE_URL`, runs `tsc --noEmit`, and builds production bundle into `frontend/dist/` | No |
| `npm test` | Runs production build, Vitest (`jsdom` component/router/replay tests), and `tests/model.test.mjs` | No |
| `npm run test:backend` | Runs 70 backend pytest tests (`backend/tests`) via `backend\.venv-dev` using `mongomock` and in-memory doubles | No |
| `npm run smoke:local` | Runs idempotent migrations, boots FastAPI + Celery + Vite, checks `/health/ready`, and runs Playwright multi-tenant journey | **Yes** (Loopback MongoDB `rs0`, Redis, Mailpit, MinIO, Playwright Chromium) |

> **Safety Rule**: Never point `.env` or `npm run smoke:local` at remote, staging, or production databases. `scripts/local-smoke.mjs` enforces loopback-only hostnames (`127.0.0.1` / `localhost` / `::1`).

---

## 7. Troubleshooting (Windows PowerShell)

1. **`&&` syntax error in Windows PowerShell 5.1**:
   - Windows PowerShell 5.1 does not support `&&` chaining. Run commands on separate lines or guard with `; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`.
2. **`npm run test:backend` reports `Python was not found` or missing `3.12`**:
   - Ensure the virtual environment is created at `backend\.venv-dev` (`tests/run-backend-tests.mjs` checks `backend\.venv-dev-check` and `backend\.venv-dev` before falling back to `py -3.12`).
3. **`ModuleNotFoundError: No module named 'app'` when running `uvicorn`, `celery`, or `migrations.runner` manually**:
   - Set `$env:PYTHONPATH = (Resolve-Path .\backend).Path` in the current PowerShell session (or pass `--app-dir backend` to `uvicorn`).
4. **Celery crashes or hangs on Windows with prefork errors**:
   - Always include `--pool=solo` when starting Celery on Windows.
5. **`GET /api/v1/health/ready` takes ~10 seconds and returns `503`**:
   - Expected when local MongoDB (`127.0.0.1:27017`) is not running; PyMongo waits for `serverSelectionTimeoutMS=10000` before reporting `"mongodb": "unavailable"`. Process liveness (`GET /api/v1/health/live`) remains immediate (`200 OK`).
6. **Port `8001` vs `8000` mismatch**:
   - `frontend/vite.config.ts` proxies `/api/v1` to `http://127.0.0.1:8001`. Always start local `uvicorn` on port `8001` unless you explicitly override `VITE_API_BASE_URL`.
