# Sentinel — Agentic AI Governance & Behavioral Monitoring

Sentinel is a runnable governance control room for AI agents. It watches complete trajectories rather than isolated actions: agent decisions, tool calls, A2A delegation, policy outcomes, cumulative risk, and behavioral anomalies.

**Live interactive dashboard:** [kowshikreddy099.github.io/sentinel-governance-platform](https://kowshikreddy099.github.io/sentinel-governance-platform/)

## Why Sentinel matters

An agent's individual tool calls can look harmless in isolation. Sentinel makes the full behavioral path reviewable: it links the originating agent, delegated workers, tool calls, policy decisions, risk changes, and the evidence needed to investigate an incident. The console is deliberately designed around an operator's workflow: detect, explain, contain, acknowledge, and export evidence.

## Demonstration flow

1. **Research Lead** creates a competitor-intelligence assignment and delegates collection to **Data Scout**.
2. Data Scout calls approved **Web Search** and **Knowledge Base** tools.
3. The worker attempts to access the restricted **Customer Warehouse** source.
4. `POL-004` evaluates inherited intent, data classification, and delegation context, then blocks the call before data is retrieved.
5. Sentinel raises cumulative risk to **74/100**, creates an alert, records the policy outcome, and exposes the full trace for evidence export.

On the live dashboard, select **Run demo scenario** to replay the trajectory, **Open trace** to inspect every event, and **Export evidence** to download the review record.

## Architecture

```text
React + TypeScript + Plotly console
          │
          ├─ Static demo mode (GitHub Pages)
          └─ FastAPI /v1 service (full deployment)
                    │
       LangGraph policy workflow + MCP/A2A normalizers
                    │
         PostgreSQL / SQLAlchemy + OpenTelemetry traces
```

The GitHub Pages site is intentionally a self-contained, interactive demonstration. In a full deployment, configure `VITE_GOV_API_URL` or serve the dashboard from the included FastAPI image so the same interface reads live governance data from PostgreSQL.

The included demo tells the requested story end-to-end: **Research Lead** delegates source collection to **Data Scout**, the worker uses approved tools, changes its retrieval plan, then attempts to access **Customer Warehouse**. `POL-004` blocks the restricted action, raises cumulative risk to 74, opens an alert, and preserves the full trajectory timeline.

## What is included

- Polished responsive React dashboard with overview, traces, policies, and incident inbox.
- Interactive demo execution, trace search, evidence JSON export, alert acknowledgement, and policy controls.
- Clear allowed/flagged/blocked states, delegation topology, cumulative risk, and behavioral anomaly context.
- FastAPI + SQLAlchemy service that works with SQLite locally and PostgreSQL in deployment.
- A real LangGraph research-delegation workflow: plan → A2A handoff → MCP tool calls → anomaly check → policy block → redacted completion.
- OpenTelemetry spans with optional OTLP export, plus normalized MCP and A2A ingestion endpoints.
- Optional OpenAI-backed policy explanations through LangChain; local installs use a deterministic safe fallback when no API key is configured.
- Plotly cumulative-risk analytics in the React console.
- Seeded policies and the realistic research-delegation scenario.

## Start the dashboard

Requires Node.js 20+.

## Dashboard preview

Open the live [Sentinel governance dashboard](https://kowshikreddy099.github.io/sentinel-governance-platform/) for the working interactive control room. It includes the full research-delegation incident, policy block, risk score, alert, and trace timeline. A self-contained offline copy is also available at [outputs/sentinel-dashboard-preview.html](outputs/sentinel-dashboard-preview.html).

```powershell
npm install
npm run dev
```

Open the URL shown by Vite (normally `http://localhost:5173`). It works immediately using the embedded demo dataset.

## Start the API service

Requires Python 3.11+.

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

The service creates a local SQLite database and seeds the demo data on first start. Interactive API documentation is available at `http://localhost:8000/docs`.

To connect the dashboard, copy `.env.example` to `.env` in the repository root and set:

```env
VITE_GOV_API_URL=http://localhost:8000/v1
```

Restart Vite after changing the environment file.

## Runtime integrations

The backend is the governance system of record. It persists traces and policies in PostgreSQL, executes the demo path with LangGraph, emits OpenTelemetry spans, and exposes integration endpoints for MCP and A2A runtimes. Copy `backend/.env.example` to `backend/.env` to configure an optional `OPENAI_API_KEY`, `OPENAI_MODEL`, and `OTEL_EXPORTER_OTLP_ENDPOINT`.

For deployment, the root `Dockerfile` builds the React dashboard and serves it from the same FastAPI process that exposes `/v1`. This is the complete application, not an HTML-only deployment. `render.yaml` provides a PostgreSQL-backed deployment blueprint; set `OPENAI_API_KEY` and an OTLP collector endpoint as environment secrets when required.

The GitHub Pages URL is an intentionally static, shareable product preview. The deployed FastAPI application is the live system of record; it hosts the dashboard plus the Python, LangGraph, policy, telemetry, and SQL services.

## PostgreSQL deployment

For the full dashboard, FastAPI service, and PostgreSQL container:

```powershell
docker compose up --build
```

Open `http://localhost:8000`. The same FastAPI container serves the React console and `/v1` API. For a separately hosted dashboard, set `VITE_GOV_API_URL` to its deployed FastAPI URL.

## Authentication and production notes

The UI is prepared to operate behind an authenticated backend; wire your organization’s OIDC/Supabase JWT verifier into FastAPI before enabling public access. Keep the API on a trusted network, restrict CORS to your frontend origin, use PostgreSQL, and forward identity/scopes with each agent event. Do not treat the seeded deterministic policy logic as a replacement for your legal/compliance policies.

### Production readiness checklist

- Use PostgreSQL rather than the local SQLite convenience database.
- Put the FastAPI service behind OIDC/JWT authentication and role-based authorization.
- Set a real OTLP endpoint to forward OpenTelemetry traces to your observability platform.
- Use secret management for `OPENAI_API_KEY`, database credentials, and signing keys.
- Define organization-specific data classes, tool allow-lists, delegation depth limits, and human-review thresholds.
- Retain exported evidence packages and policy outcomes according to your compliance requirements.

See [API_CONTRACT.md](API_CONTRACT.md) for the integration contract and event format.
