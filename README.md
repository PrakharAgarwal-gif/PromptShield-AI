# CloudOps Sentinel

A full-stack DevOps monitoring, deployment tracking, incident triage, and simulated self-healing dashboard built with **FastAPI**, **PostgreSQL / SQLAlchemy**, **Docker Compose**, and **Next.js**.

> **Repository Note:** This project is currently hosted in the `PromptShield-AI` repository.  
> **Implementation Transparency:** Authentication, CRUD APIs, database persistence, and automated API tests are genuinely implemented. Infrastructure telemetry, cluster node maps, anomaly spikes, and recovery playbooks use a **backend simulation engine** (no live AWS CloudWatch or Prometheus integration is wired in this version).

---

## Overview

**CloudOps Sentinel** provides a centralized web interface for tracking registered applications across environments (`Dev`, `Staging`, `Production`), monitoring simulated CPU/memory/latency telemetry, triaging incidents, and triggering simulated recovery playbooks backed by a relational database.

---

## Problem Statement

Learning and demonstrating DevOps observability and incident-response workflows often requires expensive live cloud clusters and external alerting tools. CloudOps Sentinel solves this by combining a real FastAPI + PostgreSQL/SQLite backend and Next.js dashboard with deterministic telemetry and anomaly simulation so developers can inspect full-stack DevOps workflows locally.

---

## Features

### Implemented Features
- **JWT Authentication & User Accounts:** Password hashing (`passlib` + `bcrypt`) and JWT bearer tokens (`python-jose`) via `/api/auth/login`, `/api/auth/register`, and `/api/auth/me` (with an optional auto-demo session fallback in the frontend `AuthContext`).
- **Application Registry CRUD:** Create, read, update, and delete registered microservices with environment, region, replica count, and resource limit metadata.
- **Deployment Pipeline Tracking:** List deployments and trigger new simulated deployment runs (`RUNNING` / `SUCCESS`) with execution logs.
- **Simulated Telemetry & Anomaly Injection:** Time-series CPU, memory, latency, and log endpoints (`/api/monitoring/telemetry`, `/api/monitoring/logs`, `/api/monitoring/simulate-spike`) rendered with Recharts gauges and area charts.
- **Incident Triage & Simulated Recovery Playbooks:** View/update incidents and execute simulated playbooks (`Auto-Restart Unhealthy Pods`, `Horizontal Pod Autoscaler (HPA +2)`, `Instant Canary Rollback`, `Flush Eviction Buffer & Cache`) with audit history stored in the database.
- **Containerized Setup:** Multi-service `docker-compose.yml` running PostgreSQL 15, FastAPI backend, and Next.js frontend.

### Simulated / Not Yet Live-Integrated
- **Cluster Node Mesh & Metrics:** The 12 cluster nodes and time-series metrics are generated in backend code rather than scraped from Prometheus or AWS CloudWatch.
- **Recovery Execution:** Playbooks record recovery actions and update database records rather than calling a live Kubernetes cluster or AWS API.
- **Alembic Migrations:** `alembic/` configuration (`env.py`, `script.py.mako`) is scaffolded, while table creation currently runs via `Base.metadata.create_all()` at startup (`alembic/versions/` does not yet contain migration scripts).

---

## Technology Stack

- **Backend:** Python 3.11, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.x, Alembic (scaffolded), `python-jose`, `passlib[bcrypt]`, `psycopg`
- **Database:** PostgreSQL 15 (via Docker Compose) / SQLite (local fallback `cloudops_sentinel.db`)
- **Frontend:** Next.js 14, React, JavaScript, Tailwind CSS, Recharts, Lucide Icons
- **Containerization & Testing:** Docker, Docker Compose, `pytest`, `httpx`

---

## Architecture

```text
Next.js 14 Dashboard (Port 3000)
   │  HTTP / JSON + Bearer JWT (/api/*)
   ▼
FastAPI Backend (Port 8000)
   ├── /api/auth          (JWT Login, Register, Current User)
   ├── /api/dashboard     (Aggregated KPIs & Simulated Cluster Nodes)
   ├── /api/applications  (Service Registry CRUD)
   ├── /api/deployments   (Deployment History & Triggers)
   ├── /api/monitoring    (Telemetry, Logs, Spike Simulation)
   ├── /api/incidents     (Incident Listing & Triage Updates)
   └── /api/recovery      (Playbooks & Recovery Action Audit Trail)
   │
   ▼
SQLAlchemy 2.x ORM ──► PostgreSQL 15 (Docker) or SQLite (Local)
```

---

## Project Structure

```text
PromptShield-AI/ (CloudOps Sentinel)
├── .env.example                  # Environment variable template
├── docker-compose.yml            # PostgreSQL, Backend, and Frontend containers
├── run.ps1                       # Windows PowerShell local launcher
├── test_all_features.py          # End-to-end HTTP smoke test script
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── alembic.ini & alembic/    # Alembic configuration scaffold
│   ├── tests/                    # Pytest API test suite (test_api.py)
│   └── app/
│       ├── main.py               # FastAPI app setup & startup DB seeding
│       ├── config.py             # Pydantic settings loader
│       ├── database.py           # SQLAlchemy engine & session dependency
│       ├── models.py             # User, Application, Deployment, MetricLog, Incident, RecoveryAction
│       ├── schemas.py            # Request/response schemas
│       ├── auth.py               # Password hashing & JWT helpers
│       ├── seed.py               # Startup sample data seeder
│       └── routers/              # 7 modular API routers
└── frontend/
    ├── Dockerfile
    ├── package.json
    └── src/
        ├── context/AuthContext.js
        ├── lib/api.js
        ├── components/           # Sidebar, Topbar, RadialGauge, GlowingAreaChart, ClusterHexGrid
        └── app/                  # Dashboard, applications, deployments, monitoring, incidents, recovery, settings, login
```

---

## Database Structure

Defined in `backend/app/models.py`:
- `users`: Operator accounts, hashed passwords, roles
- `applications`: Registered services, environment (`Dev`/`Staging`/`Production`), region, replica count, resource limits
- `deployments`: Deployment version, branch, commit hash, status, logs
- `metric_logs`: CPU, memory, latency, error rate, active connections, log level
- `incidents`: Incident severity, status, linked application
- `recovery_actions`: Audit trail of executed self-healing playbooks

---

## Prerequisites

- **Option 1 (Docker):** Docker Desktop
- **Option 2 (Local):** Python 3.11+, Node.js 18+, npm

---

## Installation

```bash
git clone https://github.com/PrakharAgarwal-gif/PromptShield-AI.git
cd PromptShield-AI
```

For local development without Docker:

```bash
# Backend
cd backend
python -m pip install -r requirements.txt

# Frontend
cd ../frontend
npm install
```

---

## Configuration

Copy `.env.example` to `.env` and replace placeholder secrets before deploying outside local development:

```env
ENVIRONMENT=development
DEBUG=true
HOST=127.0.0.1
PORT=8000

# Replace with a strong random secret in any shared/deployed environment
JWT_SECRET=change-this-to-a-strong-random-secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440

# SQLite default for local development, or PostgreSQL for Docker/production
DATABASE_URL=sqlite:///./cloudops_sentinel.db
CORS_ORIGINS=["http://localhost:3000","http://127.0.0.1:3000"]
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

---

## Running the Project

### Option A: Docker Compose (PostgreSQL + Backend + Frontend)
```bash
docker-compose up --build
```
- Frontend: `http://localhost:3000`
- Swagger API Docs: `http://localhost:8000/docs`

### Option B: Windows PowerShell Local Development
You can use the included `run.ps1` script or run the two services manually:

```powershell
# Terminal 1 — Backend
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# Terminal 2 — Frontend
cd frontend
npm run dev
```

- Health check: `http://127.0.0.1:8000/api/health`
- Demo operator credentials (seeded for local evaluation): `admin@cloudops.io` / `admin123`

---

## API Endpoints

- `GET /api/health` — Service health probe
- `POST /api/auth/login`, `POST /api/auth/register`, `GET /api/auth/me` — Authentication
- `GET /api/dashboard/kpis` — Overview KPIs and cluster node statuses
- `GET/POST /api/applications`, `GET/PATCH/DELETE /api/applications/{app_id}` — Application registry
- `GET/POST /api/deployments`, `GET /api/deployments/{dep_id}` — Deployment tracking
- `GET /api/monitoring/telemetry`, `GET /api/monitoring/logs`, `POST /api/monitoring/simulate-spike` — Telemetry & anomaly simulation
- `GET/PATCH /api/incidents/{incident_id}` — Incident triage
- `GET /api/recovery/playbooks`, `GET /api/recovery/history`, `POST /api/recovery/execute` — Recovery playbooks

---

## Screenshots

*(Screenshots of the dashboard overview, telemetry charts, and incident triage views can be added to `docs/screenshots/`.)*

---

## Testing

Run the automated backend `pytest` suite (`backend/tests/test_api.py`):

```bash
cd backend
python -m pytest tests/ -v
```

With both backend and frontend running locally, you can also run the end-to-end feature check:

```bash
python test_all_features.py
```

---

## Future Improvements

- Generate initial **Alembic** migration scripts (`alembic revision --autogenerate`) instead of relying only on `create_all()`
- Integrate real metrics collectors (such as **Prometheus** or **AWS CloudWatch**) behind an adapter interface
- Add webhook alerting (Slack / email) for critical incidents
- Remove default fallback `JWT_SECRET` in `config.py` so production requires explicit environment configuration
- Rename repository from `PromptShield-AI` to `CloudOps-Sentinel` for clarity

---

## Author

**Prakhar Agarwal**  
B.Tech Computer Science Engineering (DevOps Specialisation) — Bennett University

---

## Connect

- **GitHub:** [github.com/PrakharAgarwal-gif](https://github.com/PrakharAgarwal-gif)
- **LinkedIn:** [linkedin.com/in/prakhar-agarwal-86b130203](https://www.linkedin.com/in/prakhar-agarwal-86b130203/)
