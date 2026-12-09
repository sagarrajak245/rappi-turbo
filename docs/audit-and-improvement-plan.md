# Rappi Turbo → Commercial Purchasing Agent: Audit & Improvement Plan

Nov 29, 2026 · @sagar here

## Summary

The repo is a strong prototype with the right design, but not a product yet. It runs on synthetic seed data, decides one product × store at a time on a button click, and serves one company. It also carries another company's brand name.

**Verdict:** keep the core design (plain code does the maths, the LLM only judges and explains, a human approves, the ERP is re-read and verified). Rebuild what is around it: real data in, a real forecasting model, batch scale, multiple customers, and deployment.

**Top 5 priorities:**

1. Rename and remove all "Rappi" branding and the assignment PDF. Rappi Turbo is Rappi's own trademark.
2. Fix 4 correctness bugs that would cause double orders and budget overspend in real use (section "What we found").
3. Replace the seed with data connectors and an ERP adapter interface.
4. Add a trained forecasting model with backtested accuracy.
5. Move to Postgres, a job queue and a nightly batch, so buyers only see exceptions.

Repo reviewed: [sagarrajak245/rappi-turbo](https://github.com/sagarrajak245/rappi-turbo), latest commit cdfbca0 (merge of PR #35).

## What is present today

Scenario 1 of the assignment (review a recommendation to buy 800 units) is built end to end: backend, agent, mock ERP, feedback loop, learning, UI and evaluation. The setting is a Mumbai quick-commerce branch with 5 dark stores, money in INR.

### How one run works

1. **Collect facts with code:** stock on hand and reserved, 28 days of sales, forecast, open POs, supplier terms (lead time, MOQ, case pack, price), budget left, storage space left.
2. **Check the data:** a stale snapshot, negative stock, missing demand or a forecast far from sales stops the run with INVESTIGATE. An inactive supplier escalates.
3. **Calculate:** protection period = lead time + 7-day cycle, safety stock = ceil(z · σ · √P) at 95% service, need = demand + safety stock − inventory position. Then round to MOQ and case pack, and cap by budget, storage and shelf life.
4. **Decide:** an LLM (Groq gpt-oss-120b, Gemini 2.5 Flash as backup) picks ACCEPT, MODIFY, REJECT or INVESTIGATE and gives reasons citing facts. It never does arithmetic and has no tools.
5. **Validate:** a rule checker enforces hard limits; a second LLM (Qwen) checks the reasons match the facts. Two failures and the run escalates.
6. **Human approves** or changes the quantity (re-validated) or rejects with a reason.
7. **Execute and verify:** draft PO in the ERP, read back and compare, submit, read back again. Every call has an idempotency key.
8. **Learn:** the buyer's reason becomes a lesson they confirm; confirmed lessons are shown to the agent on later runs.

### Components

| Area | What exists | Where |
| --- | --- | --- |
| Planning core | Data loader, calculator, 14-day stock projection, pre-checked options | `backend/app/modules/planning/` |
| Validation | Data-quality flags, hard limits, soft policies, prompt-injection check on supplier notes | `backend/app/modules/validation/` |
| Agent | LangGraph decision graph, decide and review prompts, LLM provider fallback | `backend/app/modules/agent/` |
| Execution | Draft → verify → submit → verify, one re-plan on material ERP change | `backend/app/modules/execution/` |
| Mock ERP | HTTP API with idempotent draft, submit, cancel; seeded "surprises" F1–F6 | `backend/app/modules/erp_mock/` |
| Memory | Pending and confirmed lessons per product × store | `backend/app/modules/memory/` |
| Notifications | In-process broadcaster plus Server-Sent Events to the UI | `backend/app/modules/notifications/` |
| Observability | LLM calls, tokens, cost, latency, fallback rate | `backend/app/modules/observability/` |
| Evaluation | 25 hand-checked cases (C1–C11, Q1–Q7, F1–F6), CLI and admin page | `backend/app/modules/evaluation/`, `backend/app/scenarios/scenario1.py` |
| Auth | Email + password (scrypt), JWT in httpOnly cookie, roles buyer and admin | `backend/app/modules/auth/` |
| Frontend | Next.js 15: Home, Inbox, Run review with chart, POs, Memory, Admin, Evaluation; typed API client | `frontend/src/` |
| Data | Seed script for 5 stores, Indian FMCG products, 28 days of sales and forecasts | `backend/app/seed/scenario1.py` |

### Stack and quality

- Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2 async, Alembic (5 migrations), LangGraph.
- SQLite by default, Postgres when `DATABASE_URL` is set.
- About 6,900 lines of backend app code; 308 backend tests, Vitest unit tests, one Playwright smoke test. Ruff and mypy configured.
- Settings in `config/settings.yaml` overridable by env vars.
- Demo hosted on Render's free plan.

### What is not there

- No real data: everything comes from the seed. Forecasts are seeded numbers, not a model.
- No Dockerfile, no CI (`.github/` does not exist), no infrastructure code.
- Scenarios 2 (supplier short-ships) and 3 (demand spike) are not built; the change-requests page is a placeholder.
- Runs are global: no company or branch scoping.
- One backend process only: background runs and live events live in memory.

## What we found

Four bugs would cause double orders or budget overspend the first time a real company uses it. The demo hides them because every case runs once on fresh seed data.

### Correctness bugs

| # | Problem | Evidence | Impact | Fix |
| --- | --- | --- | --- | --- |
| B1 | Placed orders are not counted as incoming stock | Agent orders are written only to `erp_purchase_orders` (`erp_mock/service.py:70`). The planner reads open POs from `purchase_orders` (`planning/repository.py:112`), which only the seed writes (`seed/scenario1.py:149`). | Re-running the same product orders again: **double orders** | After a verified submit, write a `PurchaseOrder` + `PoLine` (or read inbound from the ERP adapter) |
| B2 | Budget is never used up | `budgets.committed_inr` is set only in the seed (`seed/scenario1.py:208`); the loader reads it (`planning/loader.py:96`) but nothing updates it | 10 approvals in one category and store each see the full budget: **overspend** | Reserve budget on approval, commit on submit, release on cancel, in one transaction |
| B3 | No lock per product × store | `start_run` (`agent/service.py:140`) always inserts a new run | Two buyers, or "Run all" twice, create two proposals for the same need | Unique partial index on (sku, node) for open statuses, or return the existing open run |
| B4 | Each product is decided alone | One graph run per product × store; budget and storage are checked per run | 500 products share one budget and one storage zone; first-come wins, not most important | A portfolio step that allocates budget and space across all products by stockout risk or margin |

### Design limits for production

| Area | Today | Why it matters |
| --- | --- | --- |
| Data | Seed only; snapshots older than 24 h flagged stale, so the demo needs a re-seed every day | Customers need data flowing in automatically |
| Forecast | Seeded numbers in `demand_forecasts` | Decisions are only as good as the forecast; this is the first thing a buyer will question |
| Background work | `asyncio.create_task` in the web process (`agent/service.py:173`, `evaluation/jobs.py:72`) | Work is lost or duplicated with more than one process; no retries, no scheduling |
| Live events | `InMemoryBroadcaster` (`main.py`) | Breaks with more than one backend instance |
| Database | SQLite default | Not safe for concurrent writes at scale |
| Trigger | Buyer clicks "Run agent" per row | No nightly batch; the buyer still looks at every product |
| Tenancy | No `tenant_id`; `user.branch` only filters the home page | Cannot serve two customers or keep branches apart |
| ERP | Agent calls the mock module directly (`execution/service.py` imports `erp_mock.service`) | No way to plug in a real ERP without editing execution code |
| Approval rules | Every order needs a human | Fine for a pilot; does not show savings at scale |
| Ops | No Docker, no CI, no error tracking, demo on a sleeping free host | Fails a customer's basic security review |
| Calendar | `today` from server clock; no festival, promo or holiday awareness | Indian quick commerce demand swings hard around Diwali, Holi, IPL, salary days |

### Branding and repo hygiene

- "Rappi" appears in the repo name, `config/settings.yaml` (`app.name: rappi-turbo`), the FastAPI title in `main.py`, demo emails `@rappi.test`, README and the Render URL.
- `AI Buyer Agent — Assignment.pdf` is committed at the repo root.
- README says both "Live demo" and "No hosted deployment" (in "What is not built yet").

## Rename and clean-up

The product needs a new name before any pitch, because Rappi Turbo is Rappi's own quick-commerce brand. The repo is "rappi-turbo", not "rapid turbo". "Rapid Turbo" also sounds very close to it, so avoid that too.

### Name options

Pick a name that tells an operations buyer what it does. Check trademark (India IP office, plus your target markets), domain and GitHub org before you commit; none of these are checked yet.

| Name | Idea |
| --- | --- |
| Replenix | Replenishment, short and brandable |
| StockSense | Plain meaning: sensible stock decisions |
| BuyPilot | An autopilot for buyers, with a human in charge |
| Procura | From procurement; works in Indian and LatAm markets |
| OrderMind | Agent that thinks before it orders |
| DarkStore OS | Clear niche positioning for quick commerce |

### Rename checklist

- [ ] Pick a name and a short code name (for packages and env vars)
- [ ] Rename the GitHub repo (GitHub redirects the old URL)
- [ ] `config/settings.yaml`: `app.name`
- [ ] `backend/app/core/config.py`: `AppSection.name` default
- [ ] `backend/app/main.py`: FastAPI `title`
- [ ] `backend/pyproject.toml` and `frontend/package.json`: package names
- [ ] Frontend app title, logo and login page
- [ ] Demo users: replace `@rappi.test` with `@demo.<newname>.test` in the seed and README
- [ ] README: rewrite the intro as a product, not an assignment submission; move the assignment checklist to `docs/history.md` or drop it
- [ ] Delete `AI Buyer Agent — Assignment.pdf`; consider removing it from git history too
- [ ] New deploy URL (not `rappi-web.onrender.com`)
- [ ] Decide on a licence (proprietary if you plan to sell; the repo is public today)

## Production-grade plan

Keep the agent's core and change what feeds it and what runs it: real data in, a trained forecast, a job system, and customer-safe infrastructure.

### 1. Real data in (replace the seed)

- **Ingestion layer** `backend/app/modules/ingestion/`: one connector interface with plug-ins.
  - CSV/Excel upload and SFTP drop (fastest for pilots).
  - Database or warehouse pull: Postgres, MySQL, BigQuery, Snowflake.
  - Webhooks or REST for live stock and PO events.
- **Data contracts:** a Pydantic schema per feed (inventory, sales, POs, supplier terms, budgets, storage). Bad rows go to a quarantine table with a reason.
- **Freshness monitor:** reuse the stale-snapshot rule as a scheduled check that alerts per feed, not only per run.
- Keep the seed as `demo` mode for sales demos and tests.

### 2. ERP adapter interface

- Define `ErpAdapter` (create draft, read, submit, cancel, list open POs) in `backend/app/modules/erp/`.
- Move today's mock behind it as `MockErpAdapter`; execution code calls only the interface.
- Adapters to add by customer demand: SAP S/4HANA, Oracle NetSuite, Odoo, Zoho Inventory, Unicommerce, Microsoft Dynamics, or a customer's own REST API.
- Read open POs from the adapter, which also fixes bug B1 for real ERPs.

### 3. Forecasting model (the "live production model")

- **Model:** one global model across all products × stores (LightGBM, or Nixtla StatsForecast/MLForecast). A global model works for new and slow items because it learns from similar ones.
- **Features:** lags and rolling sales, day of week, month-end and salary days, festivals (Diwali, Holi, Eid, Christmas), IPL and cricket days, weather, promotions, price changes, store and category.
- **Censored demand:** mark days where stock hit zero, so lost sales are not learned as low demand.
- **Uncertainty:** predict P50 and P90 (quantile loss). Use the spread for safety stock instead of the fixed z · σ · √P.
- **Pipeline:** nightly retrain or weekly, versioned in MLflow, forecasts written to `demand_forecasts` with a `model_version` column.
- **Backtesting:** rolling-origin backtest per category; report WAPE and bias on the Admin page. Ship a new model only if it beats the current one.
- **Rule stays:** the LLM never touches forecast numbers; it only sees the result and its confidence.

### 4. Scale and runtime

- **Postgres only** in every non-test environment; drop the SQLite default.
- **Job queue:** move runs off `asyncio.create_task` to Arq or Celery with Redis, or Temporal for long approval flows. Retries, timeouts and dead-letter queue.
- **Redis pub/sub** broadcaster for live events, so several backend instances work.
- **Nightly batch:** scheduler runs every product × store after data lands; obvious cases resolve, exceptions go to the inbox.
- **Cost control:** skip the LLM when the baseline is clean and within limits (rule-only ACCEPT/REJECT); use the LLM for exceptions only. Cache per run.

### 5. Multi-tenant and access control

- `tenant_id` on every table, enforced in repositories (or Postgres row-level security).
- Branch and store scoping for runs, inbox and POs.
- Roles: buyer, category manager, finance, admin. Approval limits by value (e.g. buyer up to ₹50,000, manager above).
- SSO (Google Workspace, Microsoft Entra ID) via OIDC.

### 6. Infrastructure and operations

- Dockerfiles for backend and frontend, `docker-compose.yml` with Postgres and Redis.
- GitHub Actions: lint, type check, tests (SQLite and Postgres), offline evaluation, image build.
- Staging and production environments; secrets in a secrets manager, never `.env` in prod.
- Monitoring: OpenTelemetry traces, Sentry for errors, Langfuse or LangSmith for LLM traces, uptime checks.
- Database backups and a restore drill.

### 7. Security and compliance

- Append-only audit log: who approved what, which model version, which facts, which prompt version.
- Rate limits and account lockout on login; rotate JWT secret; CSRF protection for cookie auth.
- India DPDP Act readiness: data processing agreement, data stays in an Indian region, option for Azure OpenAI or Bedrock in-region, or a self-hosted open model.
- Pen test and a short security whitepaper before the first enterprise pilot.

## Agent engineering audit

The agent's safety design is production-quality; its memory, context tracking and evaluation are prototype-quality. The biggest gaps: prompts and LLM inputs are not saved, so no decision can be replayed; lessons never expire and are not ranked; and on a Groq outage the same Gemini model both decides and reviews.

Files audited: `agent/graph.py`, `agent/service.py`, `agent/prompts/decide.md` and `review.md`, `agent/llm/*`, `memory/*`, `validation/data_quality.py`, `evaluation/checks.py`, `config/settings.yaml`.

### Scorecard

| Area | Score (1–5) | Verdict |
| --- | --- | --- |
| Guardrails and safety | 5 | LLM has no tools, never does arithmetic; hard limits enforced by code; untrusted notes never reach the prompt |
| Agent control flow | 4 | Clear LangGraph with bounded retries and deterministic short-circuits; graph ends before any side effect |
| LLM reliability | 3 | Pydantic-validated JSON, retry and fallback, cost logging; no backoff, no circuit breaker, shared fallback |
| Context engineering | 3 | One curated fact pack, units labelled; no history, no field glossary, schema re-sent every call |
| Memory | 2 | Buyer-confirmed lessons work; exact SKU × store only, never expire, unranked, unbounded |
| Observability and replay | 2 | Tokens, cost, latency per call; prompt, input, output and prompt version are not stored |
| Evaluation | 3 | 25 hand-checked cases and an independent limit check; offline mode tests the pipeline, not the model |
| Self-improvement loop | 1 | No metric on buyer agreement, no prompt or model versioning, no promotion process |

### Findings

| # | Area | Finding | Evidence | Fix |
| --- | --- | --- | --- | --- |
| A1 | Replay | `llm_calls` stores tokens, cost and latency only; not the system prompt, user payload, raw output or prompt version | `agent/models.py` `LlmCall` | Store prompt hash and version, input JSON, output JSON per call; keep 90 days |
| A2 | Prompts | Prompts load from `.md` files with no version id; a changed prompt cannot be tied to the decisions it made | `agent/prompts/__init__.py` | Add a version header to each prompt; record it on the run and each LLM call |
| A3 | Reviewer independence | Decider and reviewer both fall back to Gemini 2.5 Flash, so in a Groq outage one model grades itself | `agent/llm/factory.py` `build_llm` | Give the reviewer a different fallback provider, or skip LLM review and require a human |
| A4 | Memory scope | Lessons match exact SKU and store only; a lesson about a supplier or a whole category is repeated per item | `memory/repository.py` `list_by` | Add scope levels: SKU × store, SKU, category × store, supplier, tenant |
| A5 | Memory lifetime | Lessons never expire, even "demand is lower for the next two months" | `memory/models.py` | Add `valid_from`, `valid_until`, review date; auto-disable expired lessons |
| A6 | Memory size | All active lessons go into the prompt, no limit or ranking | `graph.py` `recall_memory` | Cap at top N by scope match, recency and past usefulness; summarise the rest |
| A7 | Memory quality | `times_applied` counts use, not whether the lesson helped; no author, no conflict check | `memory/service.py` | Track outcome after use (buyer accepted?), store `created_by`, flag contradicting lessons |
| A8 | Episodic context | The agent does not see its own past runs for the item: last order, last buyer change, last forecast error | `graph.py` `facts()` | Add a short "recent history" block: last 3 decisions, buyer action, actual vs forecast |
| A9 | Groundedness | Number checking relies on the reviewer LLM; `facts_cited` is never checked by code | `graph.py` `review` | Add a deterministic check: every number in `reasons` must appear in FACTS; then the LLM review |
| A10 | Output format | JSON mode plus the schema pasted into the system prompt on every call | `agent/llm/_http.py` `with_schema` | Use strict structured outputs (JSON schema mode) where the provider supports it; shorter prompts |
| A11 | Provider errors | HTTP 429 and 5xx go straight to fallback; no backoff, no circuit breaker; primary retried on every call while down | `agent/llm/fallback.py` | Retry 429 with jittered backoff; circuit breaker per provider; health-based routing |
| A12 | Dead config | `llm.max_tool_calls: 4` exists but the LLM has no tools | `core/config.py:116` | Remove, or implement read-only investigation tools behind it |
| A13 | Cost | Every non-blocked run calls 2 LLMs (up to 4 with a retry), even when the baseline is clean | `graph.py` routing | Rule-only path for clean, in-tolerance cases; LLM only for exceptions |
| A14 | Evaluation | Offline eval uses a scripted LLM; live eval is manual and not in CI; no measure of reason quality | `evaluation/runner.py` | Live eval nightly on a fixed set, gate prompt and model changes on it, add an LLM-judge rubric |
| A15 | Prompt injection | Supplier notes are filtered by 4 regex patterns, then dropped; buyer lesson text goes to the prompt unfiltered | `validation/data_quality.py`, `graph.py` | Keep dropping notes; tag lessons as quoted data in the prompt; widen the injection test set |

### What to keep as is

- The LLM gets no action tools; only code from an approved proposal touches the ERP.
- Plain code does every number; the LLM chooses and explains.
- Blocking data never reaches the LLM.
- The graph ends at the human gate, so a restart has no side effects.
- An independent hard-limit check in evaluation, separate from the validator.

## Production agent practices

A production agent is a system that decides, records, and improves under control: what it remembers, what it sees, what it may do, how it is measured, and how a new version earns its way into production.

### 1. Memory: four layers, each with a clear owner

| Layer | What it holds | Lifetime | Today | Add |
| --- | --- | --- | --- | --- |
| Working | The current run's facts, decision, feedback from the validator | One run | LangGraph state | Nothing; already right |
| Episodic | Past runs for this item: proposal, buyer action, ERP result, actual sales afterwards | 6–12 months | Rows exist in `agent_runs` but are not read back | A "recent history" block of the last 3 runs in the fact pack (A8) |
| Semantic (lessons) | Confirmed buyer knowledge: "Bandra demand drops in monsoon" | Until expiry or disabled | Exact SKU × store, never expires | Scopes, expiry, ranking, outcome tracking, conflict checks (A4–A7) |
| Procedural (policy) | Rules the company sets: service level per category, max days of cover, approval limits | Versioned config | `config/settings.yaml`, one global set | Per-tenant, per-category policy tables, edited in the UI, versioned |

Rules for memory:

- **Humans confirm before anything becomes memory.** Keep the pending → confirmed flow; add an auto-suggested lesson when the same override repeats 3 times.
- **Memory never relaxes a hard limit.** The validator stays the final word.
- **Retrieve, rank, cap.** Select by scope match first (SKU × store > SKU > category × store > supplier > tenant), then recency and past usefulness; send at most 5 lessons.
- **Forget on purpose.** Every lesson has `valid_until`; seasonal lessons expire; a lesson that buyers keep overriding is flagged for review.
- **Attribute everything.** Who wrote it, which run, which tenant.
- **Vector search only when needed.** Structured scopes cover most cases; add embeddings later if lesson counts reach thousands per tenant.

### 2. Context engineering: give the model less, but exactly the right things

- **One fact pack, built by code, with a glossary.** Keep the curated JSON; add a short glossary of each field with units (units, ₹, days) so the model never guesses. The `max_qty_units_by_cap` fix shows why.
- **Order matters.** Put stable text first (role, rules, schema) so provider prompt caching works; put the run's facts last.
- **Add the evidence buyers use:** recent history (A8), forecast accuracy for this item, supplier on-time rate, upcoming festivals or promotions in the protection period.
- **Keep untrusted text out.** Supplier and product notes stay excluded; lessons are wrapped as quoted data with an instruction that they are buyer notes, not commands.
- **Context budget.** Set a token budget per section (facts, history, lessons) and test that the largest real case fits.
- **Version every prompt.** A version id in each `.md` file, recorded on every LLM call and run (A2).
- **Structured output, strictly.** Use JSON-schema mode where supported; keep Pydantic as the second check (A10).

### 3. Tools and autonomy

- **Keep action tools away from the LLM.** Creating, submitting and cancelling POs stays in code, triggered only by an approved proposal.
- **Read-only tools later, if needed.** For Scenario 2 and 3 investigations (alternate suppliers, stock in nearby stores), offer a small set of read-only tools with a call budget; that is what `max_tool_calls` was meant for (A12).
- **Autonomy is earned per category.** Move a category to auto-approve only when buyer agreement stays above an agreed rate (for example 95% over 4 weeks) and the order is below the value limit.

### 4. LLM operations

- Retry 429 and 5xx with jittered backoff; circuit breaker per provider; route around a provider that is down (A11).
- Different fallback for decider and reviewer, so review stays independent (A3).
- Rule-only path for clean cases cuts LLM calls and cost (A13).
- Pin model ids; any model change goes through the eval gate below.
- Per-tenant cost and token budget, with alerts.

### 5. Evaluation: four levels

1. **Unit and graph tests** with a scripted LLM (have this): every path deterministic.
2. **Golden set, live models** (have the runner, make it routine): grow from 25 to 200+ cases, including real anonymised cases from pilots; run nightly and on every prompt or model change.
3. **Reason quality:** a deterministic number check (A9) plus an LLM-judge rubric (cites the binding limit, mentions warning flags, no invented facts), with the judge spot-checked by a human monthly.
4. **Production metrics:** buyer agreement rate, override size, escalation rate, hard-limit violations (target 0), stockouts and excess stock after orders, cost and latency per run.

Release rule: a new prompt, model or policy ships only if it does not lower verdict accuracy, keeps 0 hard-limit violations, and does not raise cost or latency beyond a set margin.

### 6. Observability and audit

- One trace per run across graph nodes, LLM calls and ERP calls (OpenTelemetry), viewable in Langfuse or LangSmith.
- Store prompt version, input, output and model per LLM call, so any decision can be replayed (A1).
- Dashboards: agreement rate by category, escalations by reason, fallback rate, cost per decision.
- Audit log that cannot be edited: who approved, what the agent saw, what it said.

### 7. How the agent evolves

Every buyer approve, change or reject is a free label. Collect them, find where the agent and buyers disagree, and turn each pattern into a candidate change that must pass the eval gate before it ships.

&#91;embedded content: agent improvement loop · 6 steps\]

What each pattern becomes:

- **Same override repeated for one item or store** → a suggested lesson for the buyer to confirm.
- **Systematic override across a category** (buyers always order 15% more before weekends) → a policy or forecast feature change, not a lesson.
- **Agent reasoning wrong but numbers right** → a prompt change, tested on the golden set.
- **Forecast error behind the override** → retrain or add features to the forecast model.
- **Later, at volume:** fine-tune a smaller model on approved decisions to cut cost, still behind the same validator.

Run changes in **shadow mode** first: the new version decides alongside the current one without acting, and you compare against what buyers did. Then send 10% of runs to it, then all.

## Product features and positioning

Sell it as an autonomous replenishment agent that buyers supervise, not as a chatbot: it reviews every reorder, catches wrong recommendations, respects budget, storage and shelf life, places the PO and verifies it in the ERP. Buyers handle only exceptions.

### Features that make it worth paying for

| Feature | What it does | Builds on |
| --- | --- | --- |
| Autonomy levels | Suggest only → auto-approve under a value and risk limit → fully automatic with daily review | Existing human gate and validator |
| Portfolio allocation | Splits one budget and one storage zone across all products by stockout risk and margin | Planning core, caps |
| Supplier short-ship (Scenario 2) | 500 ordered, 250 available: check stock cover, try alternate supplier, split PO, or escalate | Execution feedback loop |
| Demand spike (Scenario 3) | Sales jump against an open PO: expedite, top-up order, or move stock between stores | Data-quality forecast gap check |
| Inter-store transfer | Move stock from an overstocked dark store to a short one before buying more | Multi-store data already in the model |
| Festival and promo buying | Plan stock ahead of Diwali, Holi, sales events | Forecast features |
| Supplier scorecards | On-time %, fill rate, price drift from ERP verification history; used in supplier choice | ERP verify results |
| Expiry and waste control | Flag stock likely to expire; suggest markdown or transfer | Shelf-life cap |
| Exception inbox and digest | Daily summary on Slack, WhatsApp or email: "12 auto-placed, 3 need you, 2 stockout risks" | Notifications module |
| Change requests | Ask finance for more budget or ops for more space, then re-run automatically | Placeholder page exists |
| ROI dashboard | Stockouts avoided, excess stock cut, waste cut, working capital freed, buyer hours saved | Observability module |

### Who to sell to

- **Best fit:** mid-size quick-commerce and dark-store operators, regional grocery chains, pharmacy chains, D2C brands with own warehouses, cloud kitchens buying raw materials.
- **Harder:** the largest quick-commerce players usually build in-house; approach them later with proof from smaller customers.
- **Buyer persona:** head of category or supply chain; finance is the second signer because of budget control.

### Why they will trust it

- The LLM never does the maths; formulas are tested and explainable.
- Hard limits cannot be overridden by the LLM, a lesson or a supplier note.
- A human approves until the customer chooses more autonomy.
- Every order is read back from the ERP and checked; differences are never fixed silently.
- Every decision is logged with its facts, model and reasons.

### Go-to-market

1. **Paid pilot:** 4–6 weeks, one category in one city, measured against a baseline period (stockout rate, days of cover, waste, buyer time).
2. **Pricing options:** per store per month, or per active SKU-store, plus a one-time onboarding fee for data and ERP integration. Higher tier for auto-approval and portfolio allocation.
3. **Sales assets:** a 3-minute demo video, a one-page case study from the pilot, a security whitepaper, and a public sandbox on demo data.
4. **Proof metric to lead with:** stockouts avoided and working capital freed, in rupees.

## Today's work plan

Today we can fix the 4 bugs, start the rename, and add Docker and CI, which makes the repo safe to demo and ready for the bigger changes. Each item is one branch and one PR into `develop`, following the repo's test-first commit style.

### Order of work

- [ ] **1. Rename (needs your name choice first):** apply the rename checklist above; delete the assignment PDF.
- [ ] **2. Fix B1, placed orders count as incoming stock:** after a verified submit, write a `PurchaseOrder` + `PoLine` with the ERP number and ETA; on cancel, close it. Test: run the same product twice; the second run sees the first order and proposes REJECT or a smaller quantity.
- [ ] **3. Fix B2, budget commitments:** add `committed_inr` updates on submit and release on cancel, in the same transaction, with a row lock. Test: two approvals in one category cannot exceed the budget.
- [ ] **4. Fix B3, one open run per product × store:** return the existing open run from `start_run`, plus a partial unique index in a new Alembic migration. Test: two starts give one run.
- [ ] **5. ERP adapter interface:** add `ErpAdapter` protocol, move the mock behind it, inject it into execution. No behaviour change; all 308 tests stay green.
- [ ] **6. Docker:** `backend/Dockerfile`, `frontend/Dockerfile`, `docker-compose.yml` with Postgres and Redis; README section "Run with Docker".
- [ ] **7. CI:** `.github/workflows/ci.yml` running ruff, mypy, pytest (SQLite and Postgres service), offline evaluation, frontend lint, typecheck and Vitest.
- [ ] **8. README cleanup:** product intro, remove the "No hosted deployment" contradiction, link this plan.

Agent quick wins that also fit today (from the agent audit):

- [ ] **A1 + A2:** prompt version header; store prompt version, input and output on each LLM call (new migration).
- [ ] **A3:** separate fallback for the reviewer, or human review when both would use the same model.
- [ ] **A9:** deterministic check that every number in the reasons appears in FACTS.
- [ ] **A5:** `valid_until` on lessons, with expired lessons skipped in `recall_memory`.
- [ ] **A12:** remove the unused `max_tool_calls` setting.

### Done means

- All backend and frontend tests pass, plus new tests for B1–B3.
- Offline evaluation still 25/25 with 0 hard-limit violations.
- `docker compose up` brings the full app up on a clean machine.
- CI is green on the PR.

### Left for later (too big for one day)

B4 portfolio allocation, the forecasting model, job queue and nightly batch, multi-tenancy, Scenarios 2 and 3. These are in the roadmap below.

## Roadmap after today

About 10 weeks takes the repo from a hardened prototype to a paid pilot, if one person works on it full time. Each phase ends at a gate that must pass before the next starts.

&#91;embedded content: roadmap · 4 phases, 4 exit gates\]

The forecasting model and portfolio budget (phase 3) are what separate this from a rules engine; the pilot (phase 4) is what lets you sell it. Durations are estimates for planning, not commitments.
