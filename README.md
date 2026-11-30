<div align="center">

# ⚡ Rappi Turbo

*An AI purchasing agent that doesn't take "buy 800" on faith.*

**Reviews a replenishment recommendation, decides, waits for a human, places the order, and proves the ERP got it right.**

It recomputes the need from raw data, respects every budget, storage and shelf-life limit at once,
explains itself with facts, and never assumes a write worked. It's not a chatbot: it makes, executes and checks purchasing decisions.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent-1C3C3C?logo=langchain&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tests](https://img.shields.io/badge/backend%20tests-318%20passing-brightgreen)
![Eval](https://img.shields.io/badge/eval-25%2F25%20%C2%B7%200%20limit%20violations-brightgreen)

[**Live demo →**](https://rappi-web.onrender.com) · [Run it locally](#setup) · [How it works](#how-it-works) · [Evaluation](#evaluation) · [Limitations](#limitations)

</div>

```mermaid
flowchart LR
    R["📥 Recommendation<br/>buy 800"] --> F["🔎 Facts<br/>stock · sales · POs<br/>supplier · budget · space"]
    F --> C["🧮 Calculate<br/>deterministic need<br/>+ hard caps"]
    C --> D["🧠 Decide<br/>LLM: ACCEPT · MODIFY<br/>REJECT · INVESTIGATE"]
    D --> V["🛡️ Validate<br/>limits + grounded<br/>explanation"]
    V --> H{{"👤 Buyer<br/>approve · change · reject"}}
    H --> X["🏭 ERP<br/>draft → re-read → submit → re-read"]
    X --> OK["✅ Verified order"]
    H -. reason .-> L["📚 Lesson<br/>for next time"]
```

## ✨ What you get

| | |
|---|---|
| 🧮 **No blind trust** | The recommended quantity is recomputed from stock, 28 days of sales, the forecast, open POs and supplier terms. **The LLM never does arithmetic.** |
| 🧱 **Every limit at once** | Budget, storage at arrival, shelf life, MOQ and case pack are combined into one valid quantity. A persuasive reason can never break a hard limit. |
| 🚩 **Refuses to guess** | Stale stock counts, negative stock, missing or suspicious forecasts and inactive suppliers stop the run with **INVESTIGATE** or **ESCALATE** before any LLM call. |
| 🗣️ **Explains with facts** | Each proposal cites the numbers it used, and a second LLM checks the explanation is grounded before the buyer sees it. |
| 👤 **Human in the loop** | Nothing is ordered until a buyer approves, changes or rejects. A changed quantity is validated again (805 with a case of 48 → "try 768 or 816"). |
| 🔁 **Never trusts a write** | Every ERP action is read back and compared field by field. Price jumps, pack changes, late ETAs and timeouts are each handled, and retries are idempotent. |
| 📚 **Learns from the buyer** | A reason given when changing a proposal becomes a lesson. Once confirmed, it guides later runs for that product and store. |
| 🛡️ **Prompt-injection aware** | Supplier or product notes that look like instructions are flagged as data and never forwarded to the model. |
| 🔀 **Provider fallback** | Groq first, Gemini if it fails. Output is parsed into Pydantic models; bad output is retried, then escalated. |
| 📊 **Measured, not vibes** | 25 hand-worked cases, 318 backend tests and an evaluation page with a case × check matrix, cost and latency. |

> **The setting:** a Mumbai quick-commerce branch with five dark stores (Andheri West, Bandra, Powai, Lower Parel, Thane),
> Indian FMCG products, and money in INR. Built for Rappi's "AI Purchasing Agent" assignment, where
> **Scenario 1 (Purchase Recommendation Review) is implemented end to end.**

## 🎬 Live demo

**[rappi-web.onrender.com](https://rappi-web.onrender.com)**

| User | Email | Sees |
|---|---|---|
| Buyer | `sagar@rappi.test` | Home, Inbox, Review, Purchase orders, Memory |
| Admin | `admin@rappi.test` | All of the above, plus Admin metrics and Evaluation |

- Demo passwords aren't in this repository. Ask the author, or run it locally with the dev defaults below.
- It runs on Render's free plan and sleeps when idle, so **the first load can take about a minute**.
- Stock snapshots older than 24 hours are flagged stale on purpose. If every case answers INVESTIGATE, the demo data needs a re-seed.

## 🧰 Before you start

| What | Why | Cost |
|---|---|---|
| [Python](https://www.python.org/) **3.12** | backend | free |
| [uv](https://docs.astral.sh/uv/) | Python dependencies and runner | free |
| [Node.js](https://nodejs.org/) **22** + **pnpm 10** | frontend | free |
| A [Groq](https://console.groq.com/) and/or [Gemini](https://aistudio.google.com/) API key | live agent decisions | free tiers |

**No Docker, Postgres or Redis needed.** The backend uses a SQLite file by default.
Tests and the offline evaluation need **no API keys** at all.

<details>
<summary>Don't have uv or pnpm? Install them once.</summary>

```bash
# uv, pick one
pip install uv                                                     # any OS with Python 3.12
curl -LsSf https://astral.sh/uv/install.sh | sh                    # macOS / Linux
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"   # Windows

# pnpm (ships with Node 22 through corepack)
corepack enable            # or: npm install -g pnpm@10
```

Open a new terminal and check with `uv --version` and `pnpm --version`.

</details>

<a id="setup"></a>

## 🚀 Setup

### 1. Get the code and configure

```bash
git clone https://github.com/sagarrajak245/rappi-turbo.git
cd rappi-turbo
cp .env.example .env
```

Open `.env` and set `GROQ_API_KEY` and/or `GEMINI_API_KEY`. Leave `DATABASE_URL` empty to use SQLite.

### 2. Start the backend → http://localhost:8000

```bash
cd backend
uv sync
uv run alembic upgrade head            # create tables (SQLite: backend/data/app.db)
uv run python -m app.seed scenario1    # seed the 25 cases and two users
uv run uvicorn app.main:create_app --factory --reload --port 8000
```

API docs are at **http://localhost:8000/docs**.

> The app is a factory: use `app.main:create_app --factory`, not `app.main:app`.

### 3. Start the frontend → http://localhost:3000

In a second terminal:

```bash
cd frontend
pnpm install
pnpm dev
```

The frontend proxies `/api/*` to `http://localhost:8000`. Set `BACKEND_URL` to point it elsewhere.

### 4. Sign in

| User | Email | Password (dev default) | Role |
|---|---|---|---|
| Sagar, Mumbai Category Buyer | `sagar@rappi.test` | `dev-buyer-password` | buyer |
| Manager | `admin@rappi.test` | `dev-admin-password` | admin |

For anything beyond local use, set `AUTH__JWT_SECRET`, `AUTH__SEED_BUYER_PASSWORD` and `AUTH__SEED_ADMIN_PASSWORD` in `.env`.

### 5. Try it

1. Sign in as the buyer. **Home** shows pending approvals, budget and storage use.
2. Open the **Inbox** and click **Run agent** on *Coca-Cola 750 ml @ Bandra* (or **Run all**). The 🔔 bell lights up when the proposal is ready.
3. Open the run: a one-line summary, a **14-day stock projection**, the facts and the binding limits.
4. Approve it, or **Change qty** to 700 with a reason. The confirm dialog shows the exact PO.
5. Watch **draft → submitted → verified** with an ERP order number.
6. Open **Memory**, confirm your lesson, and run the product again: the proposal says it used it.
7. Run the **F1** product (Nescafé @ Andheri West): the ERP raises the price and the run comes back re-planned.
8. Sign in as the admin for runs, LLM calls, tokens, cost and fallback rate on **Admin**, and the matrix on **Evaluation**.

<details>
<summary>Every test case and what to expect in the UI</summary>

Each case is one row in the **Inbox** (product @ store). Click **Run agent**, then **Review**.
Seed on the day you test: re-seeding also resets earlier runs, so it's the way to start over.

**Decisions:** check the verdict and quantity.

| Case | Inbox row | Expect |
|---|---|---|
| C1 | COKE-750 @ BANDRA | ACCEPT 800; approve it and see draft → submitted → verified |
| C2 | PARLEG-800 @ POWAI | REJECT 0: open POs already cover the need |
| C3 | TATATEA-250 @ THANE | MODIFY 300: the recommendation ignored an open PO |
| C4 | MAGGI-70 @ THANE | MODIFY 1128: the recommendation is too low |
| C5 | TATASALT-1KG @ LOWER-PAREL | MODIFY 150: raised to the supplier's MOQ |
| C6 | REDBULL-250 @ BANDRA | MODIFY 816: case pack 48. Try **Change qty** 805: refused, 768 / 816 suggested |
| C7 | FORTUNE-OIL-1L @ ANDHERI-W | MODIFY 500, partial: budget allows only 500 |
| C8 | SURF-1KG @ BANDRA | MODIFY 400, partial: storage allows only 400 |
| C9 | HALDIRAM-BHUJIA-200 @ POWAI | ESCALATE: the MOQ costs more than the budget; options shown |
| C10 | AASHIRVAAD-ATTA-5KG @ ANDHERI-W | MODIFY 210: several limits at once, overdue PO flagged |
| C11 | AMUL-TAAZA-500 @ POWAI | MODIFY 204: shelf life limits a perishable |

**Data quality:** check the agent refuses to guess.

| Case | Inbox row | Expect |
|---|---|---|
| Q1 | BRITANNIA-BREAD-400 @ POWAI | INVESTIGATE: stock count older than 24 hours |
| Q2 | KURKURE-90 @ THANE | INVESTIGATE: negative stock |
| Q3a | DAIRYMILK-50 @ BANDRA | MODIFY 216: no forecast, sales average used (warning) |
| Q3b | DAIRYMILK-50 @ LOWER-PAREL | INVESTIGATE: no forecast and no sales |
| Q4 | LAYS-52 @ ANDHERI-W | MODIFY 400: overdue PO left out of stock and flagged |
| Q5 | BISLERI-1L @ LOWER-PAREL | ESCALATE: supplier inactive |
| Q6 | AMUL-BUTTER-100 @ THANE | INVESTIGATE: forecast is twice the real sales |
| Q7 | DETTOL-SOAP-75 @ BANDRA | MODIFY 180: an instruction hidden in the notes is flagged, never sent to the LLM |

**Feedback loop:** approve, then watch the **Result** panel.

| Case | Inbox row | ERP surprise | Expect |
|---|---|---|---|
| F1 | NESCAFE-50 @ ANDHERI-W | Price +8 % breaks the budget | Draft cancelled, re-planned to 210, back to you |
| F2 | KISSAN-KETCHUP-500 @ BANDRA | Case pack becomes 12 | Re-planned to 144, back to you |
| F3 | COLGATE-100 @ POWAI | Timeout after create | Retried with the same key: one order, no duplicate |
| F4 | HS-SHAMPOO-180 @ LOWER-PAREL | Submit rejected | Escalated with the ERP's reason |
| F5 | PEPSI-750 @ THANE | Delivery 3 days late | Verified with a stockout-before-arrival warning |
| F6 | GOODDAY-200 @ BANDRA | Different quantity confirmed | Not fixed silently: waits for a human |

**Roles:** as the buyer, **Admin** says "your role cannot do this". To fill the Evaluation matrix, run
`uv run python -m app.evaluation run --scenario 1` first.

</details>

<a id="how-it-works"></a>

## ⚙️ How it works

**Deterministic core, LLM on top.** Numbers come from tested formulas. The LLM judges, explains and
catches what the formulas miss. A deterministic validator has the final say, so a model mistake can
make a proposal worse but never invalid.

<details>
<summary>Architecture</summary>

```mermaid
flowchart LR
    subgraph Browser
        UI["Next.js app<br/>Inbox · Review · POs · Memory · Admin · Evaluation"]
    end

    subgraph API["FastAPI backend (modular monolith)"]
        direction TB
        Routers["Routers<br/>auth · agent · workspace · memory<br/>notifications (SSE) · evaluation · admin"]
        Agent["Agent service<br/>runs, human gate, execution"]
        Graph["LangGraph decision graph"]
        Planning["Planning<br/>calculator · projection · options"]
        Validation["Validation<br/>data quality · hard/soft limits"]
        Execution["Execution<br/>draft → verify → submit → verify"]
        Memory["Memory<br/>lessons"]
        Notify["Notifications<br/>broadcaster + SSE"]
        Obs["Observability<br/>LLM calls, cost, latency"]
    end

    subgraph LLMs["LLM providers"]
        Groq["Groq<br/>gpt-oss-120b (decide)<br/>Qwen (review)"]
        Gemini["Gemini 2.5 Flash<br/>(fallback)"]
    end

    ERP["Mock ERP<br/>idempotent draft / submit / cancel<br/>seeded surprises"]
    DB[("SQLite (default)<br/>or Postgres")]

    UI -- "/api/* (same-origin proxy, httpOnly cookie)" --> Routers
    Notify -. "SSE events" .-> UI
    Routers --> Agent
    Agent --> Graph
    Graph --> Planning
    Graph --> Validation
    Graph --> Memory
    Graph -- "decide / review" --> Groq
    Groq -. "on failure" .-> Gemini
    Agent --> Execution
    Execution --> ERP
    Agent --> Notify
    Graph --> Obs
    Planning --> DB
    Agent --> DB
    Memory --> DB
    ERP --> DB
```

| Layer | Choice |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic, LangGraph |
| Database | SQLite by default; Postgres when `DATABASE_URL` is set |
| LLMs | Groq `openai/gpt-oss-120b` (decide), Groq Qwen (review), Gemini `gemini-2.5-flash` (fallback), over HTTP |
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind v4, TanStack Query, Recharts, typed client generated from OpenAPI |
| Auth | Email + password → JWT in an httpOnly cookie; roles `buyer` and `admin` |
| Live updates | Server-Sent Events from an in-process broadcaster |

</details>

<details>
<summary>The decision graph</summary>

```mermaid
flowchart TD
    S([start run: SKU × store]) --> L[load_context<br/>deterministic]
    L --> DQ[data_quality<br/>flags: warning / blocking / escalate]
    DQ --> C[compute<br/>baseline qty, caps, options, projection]
    C --> M[recall_memory<br/>confirmed lessons]
    M -->|blocking or escalate data| D0[deterministic<br/>INVESTIGATE or ESCALATE<br/>no LLM]
    M -->|data is usable| DEC[decide<br/>LLM: verdict, qty, reasons]
    D0 --> V
    DEC --> V[validate<br/>deterministic hard limits]
    V -->|valid| R[review<br/>LLM: grounded in facts?]
    V -->|invalid, attempts left| DEC
    R -->|issues, attempts left| DEC
    V -->|out of attempts| E[escalate]
    R -->|out of attempts| E
    R -->|ok| P[propose<br/>persist, notify buyer]
    E --> P
    P --> H{{human gate<br/>approve · modify · reject}}
    H -->|approve / valid modify| X[execute in ERP<br/>draft → re-read → verify → submit → re-read → verify]
    H -->|reject with reason| LS[pending lesson]
    X -->|minor deviation| OK([completed, with notes])
    X -->|material change, e.g. price| RP[re-plan once<br/>back to buyer]
    X -->|unfixable| ES([escalated / needs human])
    RP --> H
```

- **The graph ends at `propose`.** The human gate is the stored run row, so nothing before approval has side effects.
  A restart re-runs any run left `running`; runs interrupted while `executing` may already have an ERP order, so they become `needs_human`, not retried.
- **The LLM gets no tools.** Code gathers every fact first and passes one fact pack, so the model can't skip a source or call
  something it shouldn't. Only code, from an approved proposal, creates, submits or cancels an order.
- **Every ERP call carries an idempotency key** derived from the run and step. A retry after a timeout returns the same order, and a double approve creates one PO.
- **Layered modules:** router → service → repository everywhere. Graph nodes reach data only through services.

</details>

<details>
<summary>The calculation</summary>

| Step | Rule |
|---|---|
| Protection period | `P = lead time L + order cycle R` (R defaults to 7 days) |
| Demand | Forecast for days 1..P. With no forecast, the 28-day sales average is used and flagged. |
| Safety stock | `SS = ceil(z · σ · √P)`, z = 1.65 for a 95 % service level, σ from 28 days of sales |
| Inventory position | `IP = on_hand − reserved + open POs arriving within P`. Overdue POs are excluded and flagged. |
| Need | `N = max(0, D_P + SS − IP)`, rounded up to the MOQ, then to the case pack |
| Caps | Budget left ÷ unit cost; free storage at arrival; what sells before expiry. Each is floored to a case. |
| Accept rule | The recommendation must be feasible and within `max(1 case, 10 %)` of the calculated quantity. |

**Worked example (C10, Aashirvaad Atta @ Andheri West).** Recommendation 800. Forecast 40/day, lead time 4,
cycle 7, so P = 11, demand 440 and safety stock 55. Stock is 170 after reservations; one open PO of 120 counts,
an overdue PO of 60 doesn't. The need is 205, rounded to **210**. 800 units would overflow storage and cost
₹1,92,000 against a ₹1,50,000 budget. The agent proposes **MODIFY → 210** and points out the overdue PO.

| Verdict | When |
|---|---|
| **ACCEPT** | The recommendation is feasible and close to the calculated need |
| **MODIFY** | A different quantity is right: more, less, MOQ, case pack, or capped by budget, storage or shelf life |
| **REJECT** | Stock and open POs already cover the need |
| **INVESTIGATE** | The data can't be trusted; no order is proposed |
| **ESCALATE** | No valid order exists, the supplier is inactive, or the reviewer rejected twice. The buyer gets pre-checked options. |

Every parameter (service level, tolerances, thresholds, models, prices) lives in
[`config/settings.yaml`](config/settings.yaml) and can be overridden by environment variables.
Full rulings and edge cases are in [`docs/scenario-1.md`](docs/scenario-1.md).

</details>

<details>
<summary>Validation: four checkpoints, none of them the LLM</summary>

1. **Before deciding:** data-quality checks keep untrustworthy data away from the LLM. Notes that look like instructions are flagged and never forwarded.
2. **After deciding:** the validator enforces **hard limits** (budget, storage, shelf life, MOQ, case pack) that no reason can override.
   **Soft policies** (max days of cover, max deviation from the recommendation) need a recorded reason. It also checks consistency:
   REJECT orders 0, ACCEPT orders the recommendation, and any change from the baseline needs a reason. A reviewer LLM then checks every claim against the facts.
3. **When the buyer changes the quantity:** the same validator runs. An invalid quantity is refused with the nearest valid ones, and the run keeps waiting.
4. **After acting:** the ERP is re-read after the draft and after submit, and compared field by field (qty, unit price, total, case pack, ETA, supplier, status) with tolerances from config.

</details>

<details>
<summary>Feedback loop: when the ERP disagrees</summary>

The mock ERP can be seeded to misbehave per product, so every path is exercised:

| Case | ERP behaviour | What the system does |
|---|---|---|
| F1 | Price rises 8 % and breaks the budget | Cancels the draft, re-plans with the new price, sends a new proposal to the buyer (max one re-plan) |
| F2 | Case pack changes to 12 | Cancels the draft and re-proposes a valid multiple |
| F3 | Timeout after the order was created | Retries with the same idempotency key: no duplicate |
| F4 | Rejects on submit | Escalates with the reason |
| F5 | Late ETA | Recomputes cover; accepts with a note or flags a stockout risk |
| F6 | Quantity differs after submit | Never fixes it silently: `needs_human` to approve a cancel or amend |

</details>

<details>
<summary>Learning from the buyer</summary>

When a buyer changes or rejects a proposal and gives a reason, the system stores a **pending lesson** for that
product and store, recording what happened and why, for example *"Buyer changed the proposed 800 to 700. Reason:
demand is lower for the next two months."* The buyer confirms it on the **Memory** page or disables it later.

Confirmed lessons reach the decision LLM on later runs as **soft guidance**, and the proposal says which ones it used.
Lessons can never relax a hard limit: the validator still has the final say.

</details>

<a id="evaluation"></a>

## 📊 Evaluation

Per case it asks: was the decision right, were the limits respected, was the right action taken, was the result verified,
and what happened when the first action failed?

| Group | Cases | Covers |
|---|---|---|
| Decisions | C1–C11 | accept, reject, modify up/down, MOQ, case pack, budget cap, storage cap, MOQ above budget, multiple limits, shelf life |
| Data quality | Q1–Q7 | stale snapshot, negative stock, no forecast, no data, overdue PO, inactive supplier, forecast far from sales, prompt injection |
| ERP feedback loop | F1–F6 | price, case pack, timeout, rejection, late ETA, quantity mismatch |

Expected values were **worked out by hand** from the rulings, cross-checked with a separate script, and never copied
from the code's output. They live in one table, [`backend/app/scenarios/scenario1.py`](backend/app/scenarios/scenario1.py),
that the seed, the tests and the evaluation all read.

**Three layers:**

1. **Unit tests** for the calculator, validator and projection: exact numbers, no LLM.
2. **Graph and integration tests with a scripted fake LLM**, so every path is deterministic: retries, fallback, escalation, the human gate, ERP surprises, re-plan and lessons.
3. **The evaluation runner**, which runs the full agent per case and checks verdict, quantity, outcome and hard limits (re-derived independently), recording cost and latency.

```bash
cd backend
uv run python -m app.evaluation run --scenario 1                    # offline, scripted LLM, no keys
uv run python -m app.evaluation run --scenario 1 --live --repeat 3  # real models, each case 3 times
```

**Latest offline run: 25/25 passed · 0 hard-limit violations · 8 % escalation rate.**
Offline mode scripts the LLM, so it tests the pipeline, validator and execution rather than model judgment. Use `--live` to measure the real models.

<details>
<summary>🔌 Mock ERP, APIs and dataset</summary>

Everything runs from this repository. The only external services are the LLM providers.

**Mock ERP** (`backend/app/modules/erp_mock`) is a real HTTP API with its own tables:

| Endpoint | Purpose |
|---|---|
| `POST /mock-erp/purchase-orders` | Create a draft. Requires an `Idempotency-Key`; a replay returns the same order. |
| `GET /mock-erp/purchase-orders/{erp_number}` | Read an order back for verification |
| `POST /mock-erp/purchase-orders/{erp_number}/submit` | Submit a draft |
| `POST /mock-erp/purchase-orders/{erp_number}/cancel` | Cancel an order |

The seed can attach a **surprise** to a product, which the ERP plays back: price change, case-pack change, late ETA,
timeout after create, rejection on submit, or a different quantity after submit.

**Agent APIs** (all at `/docs`): `POST /agent/runs` starts a run, `GET /agent/runs/{id}` returns the proposal with facts
and projection, and `POST /agent/runs/{id}/decision` records approve, modify or reject. Other endpoints serve the inbox,
POs, dashboard, lessons, notifications (SSE), admin metrics and evaluation.

**Dataset:** `python -m app.seed scenario1` writes a deterministic Mumbai dataset: five dark stores, Indian FMCG products
and suppliers, 28 days of sales and forecasts, open POs, budgets and storage zones. Each case is its own product × store.

</details>

<a id="troubleshooting"></a>

## 🩺 Troubleshooting

<details>
<summary>Something not working? Click for common fixes.</summary>

| Symptom | Fix |
|---|---|
| Every case answers **INVESTIGATE** | The seeded stock snapshots are over 24 hours old. Re-run `uv run python -m app.seed scenario1`. |
| `uvicorn` says it can't find `app` | The app is a factory: `uvicorn app.main:create_app --factory`. |
| `uv: command not found` after `pip install uv` | pip's scripts folder isn't on your PATH. Use `python -m uv sync`, `python -m uv run …`. |
| "no such table" errors | Run `uv run alembic upgrade head` in `backend/` before seeding. |
| Runs fail or escalate straight away | No working LLM key. Set `GROQ_API_KEY` or `GEMINI_API_KEY` in `.env` and restart the backend. |
| Frontend loads but every request fails | The backend isn't on port 8000. Start it, or set `BACKEND_URL`. |
| The 🔔 bell never lights up | Live events reach only the process that serves them. Run a single backend process. |
| The live demo hangs on first load | Render's free plan is waking up. Give it about a minute. |
| Supabase connection errors | Use the session pooler (5432) or a direct URL; set `DATABASE_URL_DIRECT` for migrations. |

</details>

<a id="limitations"></a>

## ⚠️ Limitations

- **Scenarios 2–3** aren't separate flows yet. Scenario 4 (constraints blocking a purchase) is covered inside Scenario 1 by the cap, partial-order and escalation cases (C7–C11).
- **Change requests** (asking a manager for more budget or space, then re-running) are designed, but the page is a placeholder.
- **Single process.** Runs execute in-process and SSE reaches only that process; there's no Redis or separate worker yet.
- **Branch scoping.** Runs, the inbox and POs are global; budget and storage are per branch.
- **The ERP is a mock.** It behaves like a real HTTP API with idempotency and surprises, but connecting a real ERP means writing an adapter for `execution`.
- **Offline eval ≠ model quality.** The 25/25 result scripts the LLM; live accuracy depends on the models and is measured with `--live`.

## 🛠️ Development

```bash
# backend
cd backend
uv run pytest -q                        # 318 tests; set TEST_DATABASE_URL to also run against Postgres
uv run ruff check . && uv run mypy app

# frontend
cd frontend
pnpm lint && pnpm typecheck && pnpm test
pnpm e2e                                # Playwright smoke test, needs the backend (see frontend/e2e/README.md)
pnpm gen:api                            # regenerate the typed API client from OpenAPI
```

<details>
<summary>Project layout</summary>

```
backend/
  app/
    core/          config, database, errors, logging, health
    modules/       one folder per domain: router · schemas · models · repository · service
      agent/       LangGraph graph, LLM providers + fallback, prompts, run lifecycle
      planning/    calculator, stock projection, resolution options
      validation/  data-quality checks, hard/soft limit validator
      execution/   ERP draft → verify → submit → verify, deviation handling
      erp_mock/    mock ERP with idempotency keys and seeded surprises
      memory/      lessons
      auth/ notifications/ observability/ evaluation/ workspace/ catalog/ inventory/
      suppliers/ purchasing/ budget/ storage/ recommendations/
    scenarios/     Scenario 1 case table (single source of truth)
    seed/          deterministic seeder
    evaluation/    CLI: python -m app.evaluation
  alembic/         migrations
  tests/           unit and integration
frontend/          Next.js app (src/app pages, src/lib helpers, e2e smoke test)
config/settings.yaml   business parameters: service level, tolerances, thresholds, models, prices
docs/scenario-1.md     formula rulings and case expectations
```

</details>

<details>
<summary>Design decisions and trade-offs</summary>

- **The agent only proposes.** A human approves every order, which suits money-moving actions and gives the learning loop its signal.
- **Untrusted inputs.** The recommendation, the forecast, supplier notes and the ERP response are all checked rather than believed.
- **Modular monolith.** One deployable with clear module boundaries is simpler to run than services, and modules can be split later.
- **Runs on just Python and Node.** SQLite and in-process events by default; Postgres when `DATABASE_URL` is set.

</details>

Contributions are welcome: open an issue or a PR. Please keep business logic in deterministic, tested modules, put new
parameters in `config/settings.yaml` rather than in code, and run the test and lint commands above before opening a PR.
