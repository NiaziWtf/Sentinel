# Sentinel

Anomalous login detection and automated response platform. Combines a Wazuh/ELK detection pipeline, a machine-learning anomaly classifier, a FastAPI orchestration backend, and a React/TypeScript SOC dashboard to detect, triage, and auto-contain suspicious authentication activity.

![Sentinel dashboard](docs/dashboard-preview.png)

## Architecture

![Architecture](docs/architecture.png)

- **Detection** — Wazuh agents/manager generate security alerts; Logstash enriches them (GeoIP simulation, dataset tagging) and ships to Elasticsearch; Kibana/Wazuh Dashboard for visualization.
- **ML classifier** — a RandomForest-based model (`ml/anomaly_detection_model.ipynb`) scores login events as normal/anomalous from behavioral features.
- **Backend API** (`backend/`) — FastAPI service exposing login events, KPIs, detection rules, case management, containment tickets, access restrictions, and an investigation graph, backed by SQLite/SQLAlchemy.
- **Automation engine** (`automation/`) — standalone use-case engine that executes auto-containment actions (revoke API keys, block admin console logins, open containment tickets, etc.) and logs evidence.
- **Active response** (`infra/wazuh/active-response/`) — Python scripts triggered directly by the Wazuh manager to lock accounts, block IPs, kill sessions, and step up MFA in response to alerts.
- **Frontend** (`frontend/`) — React + TypeScript dashboard: detection center, alert triage, investigation graph, containment, mitigations, reporting.

## Use Cases Implemented

| UC | Capability |
|---|---|
| UC-012 | Account lock on suspicious login |
| UC-013 | IP block on brute-force source |
| UC-014 | Session kill on policy violation |
| UC-015 | MFA step-up challenge |
| UC-016 | Auto-revoke compromised API keys |
| UC-017 | Auto-disable VPN access on suspected compromise |
| UC-018 | Auto-block administrative console logins |
| UC-019 | Automated containment ticket creation |
| UC-020 | Active-response rollback on false positives |
| UC-023 | Password spray detection + temporary access restriction |
| UC-024 | Login attempts from blocked geographic regions |

## Project Structure

```
backend/        FastAPI orchestration API (events, KPIs, cases, containment, investigation graph)
automation/     UC mitigation automation engine + tests
frontend/       React + TypeScript SOC dashboard
ml/             Anomaly detection model notebook
infra/
  elk-wazuh/    Docker Compose ELK + Wazuh stack, Logstash pipeline, JDBC bridge
  wazuh/        Detection rules + active-response scripts
  k8s/          Kubernetes manifests
tests/          Backend integration tests + smoke/gate verification scripts
docs/           Architecture diagram, dashboard preview, running guide
```

## Getting Started

See [`docs/running-guide.md`](docs/running-guide.md) for full setup (backend, frontend, database reset, simulating events) and [`infra/elk-wazuh/README.md`](infra/elk-wazuh/README.md) for the detection stack.

```bash
# backend
cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload

# frontend
cd frontend && npm install && npm run dev
```

## Testing

```bash
# backend integration tests
pytest tests/

# automation engine unit tests
cd automation && python -m unittest -v test_uc_automation.py

# frontend
cd frontend && npm test
```

## CI/CD

GitHub Actions (`.github/workflows/ci-cd.yml`) runs backend syntax checks + unit tests with coverage, SonarCloud scan, frontend lint/build, and a Docker build validation for the API image. Kubernetes manifests for deployment are in `infra/k8s/`.

## Tech Stack

FastAPI · SQLAlchemy/SQLite · React 19 · TypeScript · Vite · Wazuh · ELK (Elasticsearch, Logstash, Kibana) · scikit-learn · Docker · Kubernetes

## License

MIT — see [LICENSE](LICENSE).
