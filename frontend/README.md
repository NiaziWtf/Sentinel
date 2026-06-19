# Sentinel Frontend

React + TypeScript + Vite dashboard for the Sentinel anomalous-login detection platform: detection center, alert triage, investigation graph, containment, mitigations, and reporting.

## Setup

```bash
npm install
```

Create `.env.local`:

```
VITE_API_BASE_URL=http://localhost:8000
```

## Scripts

```bash
npm run dev       # start dev server (http://localhost:5173)
npm run build     # type-check + production build
npm run lint      # eslint
npm test          # vitest
```

See [`../docs/running-guide.md`](../docs/running-guide.md) for running the full stack (backend + frontend).
