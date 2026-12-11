# ASQI — Adaptive Swarm-Queue Intelligence

**AI-Powered Autonomous Hospital Queue & Patient Flow Optimization**

*From Reactive Queues to Predictive Hospital Flow.*

**Prototype / Simulation Mode.** All hospital data is synthetic. ASQI is an operational coordination prototype — it does **not** diagnose, prescribe, or replace clinicians.

## Problem

OPD congestion is driven by arrivals, doctor presence (not just the roster), consult duration, rooms, and emergencies. Token displays show Patient → Queue → Doctor. They do not reason about capacity, second-order wait impact, or operational alternatives.

## Solution

ASQI is a hospital **operations digital twin** with a multi-agent loop:

**Observe → Understand → Predict → Decide → Act → Learn**

| Agent | Role |
| --- | --- |
| Patient Flow Agent | Arrivals, priority, surge, congestion signals |
| OPD Queue Agent | Queue, service rate, wait, congestion bands |
| Doctor Availability Agent | SCHEDULED ≠ PRESENT ≠ ACTIVE; grace-period absence |
| Resource Agent | Rooms, nurses, labs; underused capacity |
| Prediction Agent | Hybrid rules + Ridge model for 15/30/60 min horizons |
| Alert Agent | Operational alerts (including emergency *priority*, not diagnosis) |
| Global Coordinator | Causal recommendations with what / why / will / action |

## Key innovation

Doctor **schedule is not availability**. After shift start + grace with no check-in, the doctor is **ABSENT**, effective capacity drops, wait and congestion are recomputed, resources are scanned, and patients see an updated operational wait message.

```
Doctor availability → capacity → queue → wait → congestion → resource analysis → prediction → recommendation → patient update
```

## Architecture

```mermaid
flowchart TD
  UI[React command center / doctor / patient]
  API[FastAPI + WebSocket]
  ORCH[ASQI orchestrator]
  AG[Agent modules]
  PRED[Hybrid prediction engine]
  DB[(SQLite / PostgreSQL-ready)]

  UI --> API --> ORCH --> AG
  AG --> PRED
  ORCH --> DB
  API --> DB
```

## Technology stack

- Frontend: React, TypeScript, Tailwind CSS, Recharts
- Backend: Python, FastAPI, SQLAlchemy
- AI/ML: NumPy, scikit-learn Ridge on synthetic operational features, blended with a queueing formula
- Database: SQLite (`data/asqi.db`); models are portable to PostgreSQL
- Real-time: WebSocket plus 8s polling fallback

Wait estimates are **not random**. Formula wait uses queue, effective doctors, mean consult time, arrival vs service rate, rooms, and emergency-priority count. A Ridge model trained at startup on synthetic ops samples is blended (~62% formula / ~38% model). The UI labels **Prototype confidence estimate**.

## Safety boundaries

Allowed: queue optimization, wait prediction, capacity monitoring, operational routing recommendations, wait-time notifications.

Not allowed: diagnosis, medicines, treatment, replacing doctors, claiming clinical AI.

## Demo workflow

1. Open the landing page → **Enter ASQI Command Center**.
2. **Run hackathon demo**: Dr. Kumar fails to check in → Cardiology capacity 3→2 → wait/congestion rise → Room 102 + Dr. Priya identified → coordinator recommendation.
3. **Simulate action**: labeled simulation; eligible waiting patients called; patient view shows wait update.
4. **Surge +25 GM**: arrival shock → prediction and operational recommendation.
5. Doctor dashboard: **Temporarily unavailable / Resume** recalculates capacity.

Roles: `admin` / `asqi-admin`, `ravi` (or `kumar`, `priya`) / `demo`, token `C-001` / `demo`.

## Installation

Python 3.11+ and Node 18+ recommended.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt

cd frontend
npm install
```

## Run

From the repository root:

```bash
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

In another terminal:

```bash
cd frontend
npm run dev
```

Open [http://127.0.0.1:5173](http://127.0.0.1:5173). Vite proxies `/api` and `/ws` to FastAPI.

## Future scope

HIS/EHR, attendance, IoT occupancy, digital tokens, SMS/WhatsApp, live hospital APIs. The prototype uses simulated signals only.

## License

Hackathon prototype. Not for clinical use.
