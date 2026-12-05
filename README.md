# FAULTIQ

> **"Don't just monitor systems. Make them resilient."**

**FAULTIQ** is an AI-powered autonomous incident-response platform that detects failures, investigates the root cause with evidence, tests and executes safe recovery, verifies the result, and learns from every incident — all in a closed, controlled, auditable and reversible loop.

---

## Quick Start (Local Development)

### 1. Backend (FastAPI + SQLAlchemy)
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```
*(Works out of the box with local SQLite `faultiq.db` and deterministic rule-engine fallback; set `DATABASE_URL` for PostgreSQL and `ANTHROPIC_API_KEY` for live Claude tool-calling.)*

### 2. Frontend (React + Vite + Tailwind + Recharts + React Flow)
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

### 3. Docker Compose (PostgreSQL + Backend + Frontend)
```bash
docker compose up --build
```
Open `http://localhost:3000`.

---

## 7-to-10 Minute Live Demo Flow
1. **Healthy Baseline (`0–1 min`)**: Open `/dashboard` — all 10 CBSE OSM & E-Commerce microservices show **System Healthy** (~10ms latency, ~0.1% error rate).
2. **Inject Fault (`1–2 min`)**: In the **One-Click Demo Mode Control Panel**, click **Inject Fault** on **Scenario C: CBSE OSM Scan & Upload Pipeline Failure** (or Scenario A/B/D). Metrics spike and the Z-score/EWMA anomaly detector fires.
3. **Investigate (`2–3 min`)**: Click the active incident to inspect clustered error logs, trace spans, deployment config diff (`OCR_CONFIDENCE_MIN: 0.94`), ranked hypotheses, Judge/Critic verification, Digital Twin sandbox simulation, and cascading blast-radius graph.
4. **Decide & Approve (`3–4 min`)**: Open `/approvals` — inspect risk score, gate reason, dry-run K8s diff, and click **Approve & Execute**. *(Tip: check **Force post-action regression** to demonstrate automatic rollback!)*
5. **Live Execution (`4–5 min`)**: Watch `/live-log` stream events over WebSocket and inspect the SHA-256 hash-chained immutable audit log.
6. **Verify & Report (`5–7 min`)**: Verify SLO restoration (or auto-rollback), open `/reports` to export Markdown/PDF and submit human learning feedback, and visit `/metrics` to re-run the ground-truth evaluation suite (`0%` false-action rate).

---

## Documentation
- [Architecture & Cloud Design](docs/ARCHITECTURE.md)
- [Generative AI & Judge Agent](docs/AI_IMPLEMENTATION.md)
- [Cloud & Kubernetes Deployment](docs/DEPLOYMENT.md)
- [Pitch & Submission Summary](docs/PITCH_AND_SUBMISSION.md)
