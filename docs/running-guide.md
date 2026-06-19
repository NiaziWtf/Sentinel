# Running Guide

Quick start for the backend API and React dashboard. No Docker required for local dev (Docker is used for the optional ELK/Wazuh stack — see [`../infra/elk-wazuh/README.md`](../infra/elk-wazuh/README.md)).

## Prerequisites

- Python 3.9+
- Node.js 18+ with npm

## 1. Backend API

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API docs: `http://localhost:8000/docs`

The SQLite database (`backend/alds.db`) is created automatically on first run with seed data.

## 2. Frontend Dashboard

```bash
cd frontend
npm install
echo "VITE_API_BASE_URL=http://localhost:8000" > .env.local
npm run dev
```

Dashboard: `http://localhost:5173`

## API Reference

| Area | Endpoint |
|---|---|
| KPIs | `GET /analytics/kpi` |
| Risky users | `GET /analytics/risky-users?limit=10` |
| Threat heatmap | `GET /analytics/threat-heatmap` |
| Events | `GET /events?limit=50` |
| Enriched events | `GET /events/enriched?limit=50` |
| Triage update | `POST /events/{id}/triage` |
| Cases | `GET /cases`, `POST /cases`, `PATCH /cases/{id}` |
| Containment tickets | `GET /sprint4/containment-tickets?limit=50` |
| Investigation graph | `GET /investigation/graph?limit=50` |
| Ingestion health | `GET /ingestion/health` |

Full route list: `backend/app/main.py`, `backend/app/extended_api.py`.

## Simulating Security Events

```bash
curl -X POST http://localhost:8000/simulate/uc_012 -H "Content-Type: application/json" -d '{"user_id": "user123"}'
curl -X POST http://localhost:8000/simulate/uc_013 -H "Content-Type: application/json" -d '{"user_id": "user123", "ip": "192.168.1.50"}'
curl -X POST http://localhost:8000/simulate/uc_014 -H "Content-Type: application/json" -d '{"user_id": "user123"}'
```

The dashboard updates live as new events land.

## UC Mitigation Automation Engine

The standalone use-case automation engine (`automation/uc_automation.py`) drives auto-containment workflows independent of the API:

```bash
cd automation
python uc_automation.py --uc-id UC-016 --payload-json '{"user_id":"u-7","api_key_id":"key-9","compromised":true}'
python -m unittest -v test_uc_automation.py
```

## Resetting the Database

```bash
cd backend
rm alds.db
python -c "from app.database import engine; from app.models import Base; Base.metadata.create_all(bind=engine)"
```
