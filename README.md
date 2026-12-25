# Amber Computer

**Built to Think. Designed to Act. Engineered to Deliver.**

A unified agentic AI platform for intelligent construction execution — combining dynamic planning, multi-agent MCP coordination, deterministic ground-truth verification, contextual memory, human-in-the-loop approvals, and persistent PostgreSQL workflow execution inside one conversational workspace.

---

## Live Application & Demo Access

- **Live Application:** *Pending fresh Vercel production URL (updated immediately after deployment)*
- **Demo Username:** `ProjectManager` *(or email `coordinator@carebridge.com`)*
- **Demo Password:** `CoordinatorPass123!`

---

## Problem Statement

Construction projects do not suffer from a shortage of data — they suffer from **disconnected execution**:

- **Fragmented Information:** Schedules, BOMs, technical specifications, submittals, purchase orders, budgets, and supplier emails live across siloed documents and tools.
- **Reactive Risk Management:** Material delays and overdue shop-drawing submittals cascade along the critical path before teams see their downstream cost and schedule impact.
- **Complex Procurement Decisions:** Evaluating alternative suppliers requires simultaneously checking mandatory technical specifications, landed cost (including GST), delivery feasibility, and historical on-time reliability.
- **Manual Multi-Day Coordination:** Procurement and project managers spend hours chasing vendors, reconciling replies, validating budgets, and compiling executive status reports across days or weeks.

Amber Computer connects project intelligence directly to verified, approval-controlled execution through a single conversational interface.

---

## Core Capabilities

- **Dynamic Objective Planning:** Parses natural-language construction objectives via hybrid intent routing, retrieves relevant project context and 41-field persistent conversation memory, and dynamically generates execution plans that adapt when constraints or data change.
- **Coordinated Multi-Agent Intelligence:** Orchestrates **six specialized MCP servers** across risk assessment, schedule risk scoring, specification compliance, document intelligence, bid leveling, and vendor communication drafting — consolidating findings and explicitly surfacing inter-specialist disagreements.
- **Intelligent Procurement & Decision Engine:** Separates mandatory technical gates (voltage, amperage, fault rating, material specs) from weighted commercial/delivery/reliability scoring to rank compliant vendors, exclude non-compliant bids with reasons, and enforce budget constraints.
- **Ground-Truth Verification & Human Governance:** Programmatically checks cited files, PDF pages, CSV rows, vendor IDs, and budget limits before emitting answers, and gates irreversible external actions (RFQs, vendor follow-ups, purchase orders) behind explicit human approval.
- **Persistent Multi-Day Execution:** Stores workflow jobs, completed steps, multi-vendor RFQ waiting barriers, event logs, and LangGraph checkpoints in Supabase PostgreSQL 17 with idempotency locking (`IdempotencyGuard` + PostgreSQL advisory lock) so work survives restarts without duplicate actions.
- **Automated Executive Reporting:** Generates cited, downloadable PDF and DOCX project intelligence reports directly from reconciled project state.

---

## Unified Agentic Execution Lifecycle

```
Understand ──▶ Plan ──▶ Coordinate ──▶ Verify ──▶ Execute ──▶ Persist ──▶ Adapt
```

1. **Understand:** Hybrid intent classification and contextual memory resolve the user's objective, target materials, vendors, deadlines, and budget constraints.
2. **Plan:** The LangGraph planner constructs a task DAG or selects a fast direct path for focused operational queries.
3. **Coordinate:** Parallel and sequential routing invokes the relevant MCP specialist servers (`≤4` concurrent branches).
4. **Verify:** Deterministic business rules and `GroundTruthVerifier` validate citations, technical specs, confidence scores, and specialist conflicts — triggering bounded adaptive replanning (`plan_version < 3`) or human review when needed.
5. **Execute:** Irreversible actions pause at the approval gate (`interrupt()`) and execute through idempotent side-effect handlers once approved.
6. **Persist & Adapt:** Workflow state and checkpoints persist in PostgreSQL (`PostgresSaver`) so incoming vendor updates, revised quotations, or schedule slips resume cleanly without repeating completed work.

---

## Technical Architecture

```mermaid
flowchart TD
    USER["Project Manager / Procurement Lead"] --> FE["Experience Layer\nNext.js 15 · React 19 · TypeScript · 3D Elevation"]
    FE -->|"/amber-api/* same-origin proxy"| GW["Communication Layer\nStarlette ASGI + Unified FastMCP /mcp Gateway"]

    GW --> INT["Intelligence Layer\nHybrid Intent Router · 41-Field Memory · Groq / Gemini"]
    INT --> LG["Orchestration Layer\n11-Node Conditional LangGraph StateGraph\nDynamic Planning · Parallel Exec · Replan (<3)"]

    LG <-->|"FastMCP Tool Calls"| SPEC["6 Specialized MCP Servers\n• Risk Assessment\n• Risk Scoring\n• Compliance\n• Document Intelligence\n• Bid Leveling\n• Communication Drafting"]

    LG --> VER["Verification & Governance Layer\nGround-Truth Verifier · Deterministic Rules · Human Approval Gate"]
    VER -->|"Verification failure / conflict"| LG
    VER -->|"Approved actions"| SE["Idempotent Side-Effect & Report Engine\nVendor Mail / Optional SMTP · PDF & DOCX Reports"]

    LG <--> DB["Persistence Layer\nSupabase PostgreSQL 17 (65 Tables)\nLangGraph PostgresSaver Checkpoints · Advisory Lock"]
    SE <--> DB
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS, Framer Motion, Recharts, Lucide Icons, `docx` |
| **Backend & API** | Python 3.11+, Starlette ASGI, Uvicorn, Pydantic v2, FastMCP (`mcp` SDK) |
| **Agent Orchestration** | LangGraph `StateGraph`, `langgraph-checkpoint-postgres` (`PostgresSaver`), `langchain-mcp-adapters` |
| **Language Intelligence** | Groq (`openai/gpt-oss-120b`) and Google Gemini (`google-genai`, `gemini-3.5-flash-lite` fallback) |
| **Database & Persistence** | Supabase PostgreSQL 17 (`psycopg` v3 + `psycopg-pool`), idempotency keys & advisory locking |
| **Documents & Reporting** | `pdfplumber`, `reportlab`, `python-docx`, `matplotlib`, `openpyxl`, `pandas`, `jinja2` |
| **Deployment** | Vercel Services (unified Next.js frontend + Python Starlette/FastMCP serverless backend) |

---

## Project Structure

```text
├── frontend/                   # Next.js 15 conversational workspace & 3D project dashboard
│   ├── app/                    # App Router pages (/chatbot, /report, /sourcing, /)
│   ├── components/             # Interactive workspace, 3D building view, vendor cards, approval UI
│   ├── lib/                    # Typed API clients, auth headers, report download helpers
│   └── public/                 # Runtime UI imagery & hero/blueprint media assets
├── src/
│   ├── api/                    # Pure Starlette ASGI app, routes, Vercel entrypoint (vercel_app.py)
│   ├── orchestrator/           # 11-node LangGraph workflow, planner, verifier, memory, scheduler
│   ├── specialists/            # 6 specialized MCP agent servers
│   ├── storage/                # Supabase PostgreSQL state store, idempotency & audit logs
│   ├── llm/                    # Provider-agnostic Groq / Gemini client with retries & caching
│   ├── reports/                # Cited PDF & DOCX report generation engine
│   ├── tools/                  # Ground-truth verifier, vendor mail, procurement engine, side effects
│   └── mcp_gateway.py          # Unified FastMCP server entrypoint
├── manifests/                  # Plug-and-play JSON contracts for all 6 MCP specialists
├── data/                       # Synthetic Project Alpha demonstration dataset (specs, bids, BOM, schedule)
├── scripts/                    # Dataset generation, migration & benchmark helpers
├── tests/                      # Automated verification & idempotency test suite
├── vercel.json                 # Unified Vercel Services configuration (frontend + backend)
├── requirements.txt            # Python backend dependencies
└── .env.example                # Safe placeholder environment template
```

---

## Environment Variables

Copy `.env.example` to `.env` locally (or configure in **Vercel Project Settings → Environment Variables**). Never commit real credentials.

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | Supabase PostgreSQL 17 connection URI (`sslmode=require`) |
| `LLM_PROVIDER` | Yes | Active LLM provider (`groq` or `google`) |
| `LLM_STRONG_MODEL` | Yes | Primary reasoning/planning model (e.g. `openai/gpt-oss-120b`) |
| `LLM_CHEAP_MODEL` | Yes | Fast extraction/classification model |
| `LLM_FALLBACK_MODEL` | Recommended | Fallback model when primary hits rate limits (e.g. `gemini-3.5-flash-lite`) |
| `GROQ_API_KEY` | If using Groq | Groq API key |
| `GEMINI_API_KEY` / `GOOGLE_API_KEY` | If using Gemini | Google Gemini API key |
| `NEXT_PUBLIC_AMBER_API_URL` | Yes | `/amber-api` on Vercel Services; `http://127.0.0.1:8100` for local dev |
| `VERCEL_SUPPORT_LARGE_FUNCTIONS` | Yes (Vercel) | Set to `1` to enable 5 GB Python function bundles on Vercel |
| `MCP_TRANSPORT` | Yes | `http` on Vercel/Docker; `stdio` for local CLI tests |
| `MCP_STATELESS_HTTP` | Yes (Vercel) | `true` for serverless Streamable HTTP MCP transport |
| `LLM_VALIDATE_MODELS_ON_STARTUP` | Recommended | `false` on serverless cold starts for fast boot |
| `LLM_CACHE_DIR` / `ACTION_LOG_JSONL_PATH` | Vercel | `/tmp/amber/llm_cache` and `/tmp/amber/logs/actions.jsonl` |
| `CORS_ORIGINS` | Recommended | Allowed frontend origins (e.g. your production Vercel URL) |
| `DISABLE_SCHEDULER` | Recommended | `1` on serverless deployments (auto-disabled when `VERCEL=1`) |
| `ENABLE_REAL_EMAIL_SEND` | Optional | `false` by default (uses safe Supabase Vendor Mail); set `true` only to enable live SMTP |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM_EMAIL` | Optional | Required only when `ENABLE_REAL_EMAIL_SEND=true` |

---

## Supabase Configuration

Amber Computer persists conversations, 41-field contextual memory, uploaded document records, vendor mail threads, RFQ waiting barriers, approvals, action logs, and LangGraph checkpoints in **Supabase PostgreSQL 17**:

1. Create or connect a Supabase PostgreSQL project and obtain the **Transaction or Session Pooler** connection string (`sslmode=require`).
2. Set `DATABASE_URL` in `.env` (local) or Vercel Project Environment Variables (production).
3. Schema tables and LangGraph `PostgresSaver` checkpoint tables initialize automatically on first boot.
4. Keep `DISABLE_SCHEDULER=1` (automatic when `VERCEL=1`) and `ENABLE_REAL_EMAIL_SEND=false` when multiple deployments point to the same database to avoid competing background workers or duplicate external side effects.

---

## Email & Gmail SMTP Integration Setup

Amber Computer separates **approval-gated Vendor Mail** from optional external SMTP dispatch:

- **Default Safe Mode (`ENABLE_REAL_EMAIL_SEND=false`):** Approved RFQs and vendor follow-ups persist cleanly inside Supabase Vendor Mail tables (`vendor_mail_messages`, multi-vendor RFQ waiting barriers) without dispatching external emails. Incoming vendor replies are ingested through the Vendor Mail UI/API, MCP reply tools, or day-advance simulation triggers.
- **Optional Live Gmail SMTP Dispatch:** To transmit approved outgoing messages through Gmail SMTP:
  1. Enable 2-Step Verification on your Gmail account and generate a dedicated **Gmail App Password**.
  2. Configure `ENABLE_REAL_EMAIL_SEND=true`, `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`, `SMTP_USER=<your-email>`, `SMTP_PASSWORD=<app-password>`, and `SMTP_FROM_EMAIL=<sender-address>` as secret environment variables.
  3. Note: Every outgoing email still requires explicit human approval through the approval gate before dispatch. Automated inbound Gmail OAuth2 / Cloud Pub/Sub inbox polling is not enabled by default.

---

## Local Setup & Execution

### 1. Backend Setup (Python 3.11+)

```bash
# Clone the repository
git clone https://github.com/HariharanSridhar2004/AmberComputer.git
cd AmberComputer

# Create virtual environment and install dependencies
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt

# Configure local environment variables
cp .env.example .env
# Edit .env with your DATABASE_URL and LLM API keys

# Start Starlette API + Unified FastMCP Gateway on port 8100
uvicorn src.api.app:app --host 0.0.0.0 --port 8100 --reload
```

### 2. Frontend Setup (Node.js 20+)

```bash
cd frontend
cp .env.example .env.local
# Confirm NEXT_PUBLIC_AMBER_API_URL=http://127.0.0.1:8100

npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

### 3. Docker Compose (Optional)

```bash
cp .env.example .env
docker compose up --build
```

### 4. Verification Tests

```bash
pytest -v
```

---

## Vercel Deployment Instructions

Amber Computer is configured for **unified single-project deployment using Vercel Services** (`vercel.json`), shipping the Next.js frontend (`frontend/`) and the Python Starlette/FastMCP backend (`src.api.vercel_app:app`) together with same-origin routing:

1. Import `HariharanSridhar2004/AmberComputer` in Vercel (**Root Directory:** repository root `.`).
2. Vercel automatically detects `vercel.json` (`services` architecture):
   - `/amber-api/*`, `/api/*`, `/health`, `/mcp*` route to the Python backend service (`src.api.vercel_app:app`).
   - All remaining paths route to the Next.js frontend service (`frontend/`).
3. Add all required Production environment variables (including `VERCEL_SUPPORT_LARGE_FUNCTIONS=1`, `NEXT_PUBLIC_AMBER_API_URL=/amber-api`, `MCP_TRANSPORT=http`, `MCP_STATELESS_HTTP=true`, `DATABASE_URL`, and your LLM API keys).
4. Configure serverless function timeout (recommended: `300s` with Fluid Compute enabled) to accommodate multi-agent orchestration and PDF report generation.
5. Deploy to Production (`vercel --prod --force` or push to `main`).

---

## Demonstration Dataset Notice

The included `data/` directory contains the synthetic **Project Alpha (24MW Tier III Data Center)** demonstration dataset (see `data/DATA_GENERATION.md`) with simulated BOMs, vendor catalogs, submittals, CPM schedules, and bid documents for reproducible testing and evaluation.
