# HealthMetrics Pro

Clinical quality intelligence dashboard for HEDIS-style compliance tracking.

Tracks per-measure compliance rates across a patient population and
surfaces which quality measures are lagging — the kind of roll-up a
clinical quality team otherwise builds by hand in a spreadsheet every
reporting cycle.

## How it works

- **Patients & Measures** — patient records and HEDIS-style quality measures
  (`HedisMeasure`) are tracked independently; a `QualitySummary` aggregates
  compliance rate + population size per measure.
- **Dashboard endpoint** (`/api/metrics/dashboard`) — computes overall
  compliance as the mean across all tracked measures, and surfaces the
  best- and worst-performing measure by name, so the dashboard can lead
  with "what needs attention" rather than a flat list of numbers.
- **Export** — quality summaries are exportable for reporting outside the
  tool (e.g. into a board deck or a compliance filing).

## Architecture

Two-service split, deployed independently (see `render.yaml`):

- **Backend** — FastAPI + SQLAlchemy, routers for `metrics`, `patients`, `export`.
- **Frontend** — React + TypeScript + Vite, talks to the API over `axios`.

## Tech stack

Python, FastAPI, SQLAlchemy · React, TypeScript, Vite

## Running locally

```bash
# backend
cd backend
pip install -r requirements.txt
cp ../.env.example .env   # DATABASE_URL, CORS_ORIGINS
uvicorn app.main:app --reload

# frontend
cd frontend
npm install
npm run dev
```

`render.yaml` defines a two-service Render deployment (API + static frontend)
if you want to host it; it isn't currently deployed anywhere public. This is
a demonstration data model, not a certified HEDIS reporting tool.
