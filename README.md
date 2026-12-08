# LOGIPULSE — Self-Optimizing Logistics Digital Twin

A full-stack, AI-driven supply chain digital twin, disruption simulation, and autonomous recovery platform built with **FastAPI**, **SQLAlchemy 2.0**, **Alembic**, **NetworkX**, **Google OR-Tools**, **Multi-Agent AI**, **PostgreSQL**, **Redis**, and **React 19 + TypeScript**.

---

## Problem Statement

Modern logistics networks face cascading disruptions—warehouse bottlenecks, route closures, fleet delays, and sudden demand spikes. Traditional operations dashboards report incidents passively after SLAs are already breached, offering no unified way to simulate disruption cascades, reason across fleet/warehouse/order constraints, and generate validated optimization recovery plans.

**LOGIPULSE** solves this by uniting a graph-based logistics digital twin, discrete-event simulation engine, specialized multi-agent AI reasoning layer, and OR-Tools mathematical optimization engine behind a real-time operations command center.

---

## Key Features

### Backend Platform (`backend/` — 12-Stage Modular Monolith)
- **Authentication & RBAC**: Argon2 password hashing (`argon2-cffi`), JWT access and refresh token lifecycle management, and role-scoped API access control.
- **Logistics Network & Graph Intelligence**: Models hubs, warehouses, routes, and road segments with **NetworkX** shortest-path and topology analysis.
- **Warehouse, Inventory, Fleet & Order Management**: Full CRUD and operational tracking across warehouses, inventory stock levels, fleet vehicles, customers, and delivery orders.
- **Digital Twin Simulation Engine (`app/services/simulation/`)**: Configurable simulation clock, discrete event engine, live vehicle movement simulation, and background simulation worker backed by Redis Pub/Sub.
- **Disruption Management & Impact Analysis (`app/services/disruptions/`)**: Injects network/fleet/warehouse disruptions, scores severity, and traces cascading order and route impact.
- **Multi-Agent AI Intelligence (`app/services/agents/`)**: Coordinated multi-agent architecture with dedicated agents:
  - `CoordinatorAgent` & `AgentOrchestrator`
  - `DisruptionAnalysisAgent`
  - `RoutingIntelligenceAgent`
  - `FleetIntelligenceAgent`
  - `WarehouseIntelligenceAgent`
  - `OrderPriorityAgent`
- **Intelligent Optimization & Recovery Engine (`app/services/recovery/`)**: Computes constrained recovery plans with **Google OR-Tools**, validates feasibility, and executes approved recovery actions.
- **Analytics, Observability & PDF Reporting (`app/services/analytics/`, `app/services/reports/`)**: Cross-domain KPIs, trend comparisons, Prometheus-compatible metrics middleware, rate limiting, and **ReportLab** executive PDF report generation.

### Frontend Command Center (`frontend/`)
- **11 Dedicated Operational Views**: Welcome 3D scene (`Three.js`), Command Centre, Network Overview (interactive **Leaflet** map), Warehouse Intelligence, Fleet Monitoring, Order Management, Simulation Studio, AI Agent Control, Optimization & Recovery, Reports & Insights, and Admin Settings.
- **Typed State & Caching**: React 19, TypeScript, Vite, TanStack React Query, Axios interceptors with token refresh, and Recharts visualizations.

---

## System Architecture

```mermaid
flowchart TD
    UI["React 19 + TypeScript + Vite Frontend<br/>(Leaflet Map · Three.js · Recharts · TanStack Query)"] -->|REST / JWT Bearer| API["FastAPI Modular Monolith (backend/app/main.py)<br/>Rate Limiter · Metrics · Request-ID Logging"]

    subgraph Core["Domain & Intelligence Services"]
        NET["Network Graph (NetworkX)"]
        SIM["Digital Twin Simulation Engine & Worker"]
        DIS["Disruption & Cascading Impact Engine"]
        AGT["Multi-Agent AI Orchestrator<br/>(Coordinator · Disruption · Routing · Fleet · Warehouse · Order)"]
        OPT["OR-Tools Optimization & Recovery Validator"]
        RPT["Analytics & ReportLab PDF Generator"]
    end

    API --> NET
    API --> SIM
    API --> DIS
    API --> AGT
    API --> OPT
    API --> RPT

    Core --> DB[("SQLAlchemy 2.0 + Alembic<br/>SQLite (Dev) / PostgreSQL (Prod)")]
    SIM <--> REDIS[("Redis Pub/Sub Broker")]
```

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, `pydantic-settings` |
| **Database & Migrations** | SQLAlchemy 2.0, Alembic (13 versioned migrations), SQLite / PostgreSQL |
| **Graph, Optimization & AI** | NetworkX, Google OR-Tools, Custom Multi-Agent Orchestration |
| **Async Messaging & Reporting** | Redis Pub/Sub, ReportLab PDF generation |
| **Security & Observability** | `argon2-cffi`, `PyJWT`, Rate Limiting & Metrics Middleware |
| **Frontend** | React 19, TypeScript, Vite, TanStack Query, React Router v7, Axios, Leaflet, Three.js, Recharts, Lucide React |
| **Infrastructure & Testing** | Docker, Docker Compose, Pytest, `httpx` |

---

## Installation & Execution

### Option 1: Local Development (SQLite)

#### 1. Backend Setup
```bash
git clone https://github.com/usha1101/Logistics.git
cd Logistics/backend

python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env

# Run all 13 database migrations
alembic upgrade head

# Seed demo users, network topology, warehouses, fleet, orders, and disruptions
python -m app.scripts.seed_demo_users
python -m app.scripts.seed_demo_network
python -m app.scripts.seed_demo_warehouse
python -m app.scripts.seed_demo_fleet
python -m app.scripts.seed_demo_orders
python -m app.scripts.seed_demo_disruptions

# Start FastAPI server
uvicorn app.main:app --reload --port 8000
```

- **Swagger UI:** `http://localhost:8000/docs`
- **Health Endpoints:** `http://localhost:8000/health/live` and `/health/ready`

#### 2. Frontend Setup (in a second terminal)
```bash
cd Logistics/frontend
cp .env.example .env
npm install
npm run dev
```

- **Frontend App:** `http://localhost:5173`

### Option 2: Docker Compose (PostgreSQL + Redis + Backend + Simulation Worker)
```bash
docker compose up --build
```

---

## Environment Variables

Safe configuration templates are provided in [`backend/.env.example`](backend/.env.example) and [`frontend/.env.example`](frontend/.env.example):

| Variable | File | Purpose |
| :--- | :--- | :--- |
| `DATABASE_URL` | `backend/.env` | `sqlite:///./logipulse.db` (local) or PostgreSQL connection URI |
| `ALLOWED_ORIGINS` | `backend/.env` | Comma-separated CORS origins |
| `JWT_SECRET_KEY` / `JWT_ALGORITHM` | `backend/.env` | Token signing key (replace in production) and `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` / `REFRESH_TOKEN_EXPIRE_DAYS` | `backend/.env` | Auth token TTLs |
| `RATE_LIMIT_ENABLED` & per-route limits | `backend/.env` | Default, login, AI, and PDF report rate limits |
| `SIMULATION_SEED` / `METRICS_ENABLED` | `backend/.env` | Deterministic simulation seed and metrics toggle |
| `VITE_API_BASE_URL` | `frontend/.env` | Backend API base URL (`http://localhost:8000/api/v1`) |

---

## Project Structure

```text
Logistics/
├── docker-compose.yml               # PostgreSQL, Redis, FastAPI backend, and simulation worker stack
├── README.md
├── docs/                            # Architecture notes, gap reports, and backend/frontend handoff guides
├── backend/
│   ├── .env.example
│   ├── Dockerfile
│   ├── alembic.ini & alembic/       # 13 database schema migrations + PG partitioning SQL
│   ├── requirements.txt
│   ├── app/
│   │   ├── main.py                  # FastAPI app factory, lifespan, middleware, exception handlers
│   │   ├── api/                     # 16 domain routers (auth, network, warehouses, inventory, fleet, orders, simulations, disruptions, agents, recovery, analytics, reports, dashboard, customers, admin, health)
│   │   ├── core/                    # config, security, rate_limiter, metrics, broker, tasks, logging
│   │   ├── database/                # SQLAlchemy session & declarative base
│   │   ├── models/                  # ORM entities (User, Token, Network, Warehouse, Vehicle, Order, Simulation, Disruption, Agent, Recovery, Report)
│   │   ├── schemas/                 # Pydantic v2 request/response contracts
│   │   ├── scripts/                 # Demo seed scripts for all operational domains
│   │   └── services/
│   │       ├── network_graph_service.py
│   │       ├── agents/              # 6 specialized AI agents + orchestrator + LLM provider
│   │       ├── simulation/          # Clock, events, movement, manager, background worker
│   │       ├── disruptions/         # Impact analyzer, severity engine
│   │       ├── recovery/            # OR-Tools optimizer, validator, executor, orchestrator
│   │       ├── analytics/           # Fleet, warehouse, order, disruption, agent & trend analytics
│   │       └── reports/             # ReportLab PDF builder & report generator
│   └── tests/
│       ├── unit/                    # Model, engine, error, and service unit tests
│       └── integration/             # Full API, RBAC, simulation, disruption, and recovery suites
└── frontend/
    ├── .env.example
    ├── package.json
    └── src/
        ├── components/              # Leaflet BengaluruNetworkMap, Three.js WelcomeScene, UI kit
        ├── pages/                   # 11 operational dashboard pages
        ├── services/                # Typed API client services
        └── lib/                     # Axios client, token storage, query client
```

---

## Testing & Verified Results

Run the automated backend unit and integration test suite:

```bash
cd backend
pytest -q
```

**Verified Backend Test Output:**
```text
441 passed, 24 warnings in 214.79s (0:03:34)
```

Frontend type-checking and build validation:
```bash
cd frontend
npm run typecheck
npm run build
```

---

## Author

**Ushashree M** — Computer Science & Engineering, REVA University  
GitHub: [@usha1101](https://github.com/usha1101)
