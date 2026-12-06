# Cross-Regional Alert System

<p align="center">
  <img src="docs/img/cover.jpg" alt="Cross-Regional Alert System cover" width="560">
</p>

A full-stack IoT alert triage system. A **FastAPI** backend ingests the raw device messages in `data/sensor_messages.json`, validates, de-dupes and flags them, and serves a timezone-aware, multi-tenant REST API. A **Next.js 14** frontend lets a building manager acknowledge, assign, resolve, dismiss and audit alerts.

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="Cross-Regional Alert System architecture" width="820">
</p>

On first start the API seeds users and devices and ingests every message. Each alert moves `new → acknowledged → resolved`, and every query is scoped to the caller's company.

```
api/    FastAPI + SQLAlchemy 2.0 + SQLite
web/    Next.js 14 App Router + MUI v5 + Redux Toolkit / RTK Query
data/   devices.json + sensor_messages.json
```

Design decisions, trade-offs and the AI-tool disclosure are in [SOLUTION.md](./SOLUTION.md).

## Run it

Needs Python 3.11+ and Node.js 18.18+. SQLite is file-based, so there is no database to install.

```bash
# backend: http://localhost:8000 (Swagger at /docs)
cd api
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000

# frontend: http://localhost:3000
cd web
npm install
cp .env.example .env.local
npm run dev
```

Or run both with `docker compose up --build`. To force a clean re-ingest, delete `api/knaq.db` and restart.

## Auth

Every request needs `Authorization: Bearer <token>`. The seeded tokens are listed in `api/app/seed.py`; swap `NEXT_PUBLIC_API_TOKEN` to see multi-tenancy at work.

```bash
curl -H "Authorization: Bearer $TOKEN" localhost:8000/alerts
curl -X POST -H "Authorization: Bearer $TOKEN" localhost:8000/alerts/2/acknowledge
```

## Tests

```bash
cd api && pip install -r requirements-dev.txt && pytest -q
cd web && npm install && npm run test
```
