# Purchasing Supervisor: Product and Technical Specification

| | |
|---|---|
| **Status** | Draft for senior review |
| **Author** | Sagar |
| **Date** | 9 Dec 2026 |
| **Working name** | Purchasing Supervisor (final name pending; the current repo name is another company's trademark and must go) |
| **Repo baseline** | `develop` at `42e65bf`; module-layer refactor in progress on `refactor/backend-module-layers` |
| **Related** | `docs/audit-and-improvement-plan.md`, `docs/product-vision.md`, assignment brief PDF |

**What I need from the reviewer:** a go / no-go on the architecture in section 7, the build order in section 14, and answers to the open questions in section 16.

---

## Related pages and documents

| What | Link |
|---|---|
| This spec as a readable page | https://claude.ai/artifact/CYqRRESFE4rAKx8zuAajDn |
| Architecture diagram and product explainer | https://claude.ai/artifact/HqUGWZ4mPW4xfQ9CxJRozE |
| Audit and improvement plan (page) | https://claude.ai/artifact/CsGwz1DvPQkRVP28rz6MHQ |
| Audit and improvement plan (source) | `docs/audit-and-improvement-plan.md` |
| Product vision and discussion notes | `docs/product-vision.md` |
| Scenario 1 design | `docs/scenario-1.md` |
| Original assignment brief | `AI Buyer Agent — Assignment.pdf` (repo root) |

The claude.ai pages are private to the author until shared from each page's Share menu.

---

## 1. Summary

We are turning an assignment prototype into a sellable product: a plug-and-play **AI supervisor for purchasing decisions**. It connects to a company's data and its existing recommendation engine, reviews every buying decision with deterministic maths, places and verifies safe orders within limits the customer sets, and sends only real exceptions to a human buyer with the evidence.

The core loop already works for one situation (reviewing a purchase recommendation). This spec generalises that loop into **playbooks**, adds real data connectors and an ERP adapter, and lays out the path to a first paid pilot and a Product Hunt launch.

**Design principle that does not change:** code does every number and every action; the LLM only chooses among options the code has already checked, and explains why; a human or an explicit policy approves; every ERP action is read back and verified.

---

## 2. Background and current state

### 2.1 Origin

The repo started as a one-day take-home assignment: build an AI purchasing agent for a retail / quick-commerce company with four scenarios (recommendation review, supplier short-ship, demand change, purchasing constraint). Only Scenario 1 was required end to end and only Scenario 1 is built.

### 2.2 What exists today (FACT, verified in the repo)

- **Backend:** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2 async, Alembic, LangGraph. ~6,900 lines, 308 backend tests, ruff and mypy configured.
- **Agent loop for Scenario 1:** facts collected by code, data-quality gate, calculator (safety stock, need, MOQ and case-pack rounding, budget / storage / shelf-life caps), LLM decision (Groq gpt-oss-120b, Gemini 2.5 Flash fallback), rule validator plus a second-LLM reviewer, human approval, ERP draft → read back → submit → read back, buyer lessons.
- **Mock ERP** with idempotent draft, submit, cancel and six injected "surprises" (F1–F6).
- **Frontend:** Next.js 15 (inbox, run review with chart, POs, memory, admin, evaluation).
- **Evaluation:** 25 hand-checked cases, CLI and admin page.
- **Data:** seed only, 5 Mumbai dark stores, 28 days of sales, seeded forecasts.

### 2.3 Known defects (FACT, verified in code at `42e65bf`)

| # | Defect | Consequence in real use |
|---|---|---|
| B1 | Placed orders go only to the mock ERP's table; the planner reads open POs from a table only the seed writes | Re-running a product orders it again: **double orders** |
| B2 | `budgets.committed_inr` is only ever set by the seed | Every approval sees the full budget: **overspend** |
| B3 | `start_run` always inserts a new run; no lock per product × store | Two buyers or a double click create two proposals for one need |
| B4 | Each product is decided alone | Shared budget and space go to whoever runs first, not to what matters most |

### 2.4 What is missing for production

No real data ingestion, no trained forecast, no tenancy, background work runs inside the web process, in-memory event broadcaster, SQLite default, no Docker or CI, no ERP abstraction (execution imports the mock directly), Scenarios 2–4 not built.

---

## 3. Problem statement

Any business that keeps stock in several locations and buys from suppliers has the same pain: **buyers drown in exceptions.**

| Pain | What happens today | What the supervisor does |
|---|---|---|
| Recommendations nobody trusts | Buyers re-check suggested quantities by hand because the engine ignores open POs, budget or space | Reviews each against all constraints; accepts, modifies, rejects or investigates, with reasons |
| Suppliers short-ship | A PO for 500 is confirmed as 250 and nobody notices for days | Catches the gap at confirmation and proposes alternate supplier, transfer, new PO or escalation |
| Demand moves faster than the plan | Sales jump; the open PO is no longer enough | Detects the deviation, checks it is real, proposes expedite, top-up or transfer |
| Constraints block orders | The right order breaks budget or space and stalls | Finds the best order that fits, splits it over time, or raises a change request |
| Nobody checks the ERP | Orders land with wrong quantity, price or date | Reads every PO back after draft and after submit; any difference re-plans or escalates |
| Buyers look at every SKU | Thousands of rows a day for a handful of real problems | Nightly batch clears clean cases; the inbox holds only exceptions |

### 3.1 Target customers (HYP, to be validated)

- **Primary:** mid-size dark-store and quick-commerce operators, regional grocery and pharmacy chains.
- **Secondary:** D2C and FMCG brands stocking quick-commerce warehouses, cloud kitchens, spare-parts distributors.
- **Not first:** the largest quick-commerce players (they build in-house).

### 3.2 Personas

| Persona | Needs |
|---|---|
| Buyer / category planner | Fewer rows to review, trustworthy proposals, fast approve / edit / reject |
| Head of category or supply chain (economic buyer) | Fewer stockouts, less excess and waste, measurable ROI |
| Finance (second signer) | Budget never exceeded, approval limits by value, audit trail |
| IT / integration owner | Read-only start, standard connectors, no custom code per customer, security review passes |

---

## 4. Goals and non-goals

### Goals

1. Generalise the Scenario 1 loop into a playbook framework; ship playbooks for all four assignment scenarios.
2. Connect to a customer's data through configuration, not custom code, in days.
3. Run in **shadow mode** (read-only) so a customer sees value before granting write access.
4. Handle catalogue scale: ~5–10k SKUs across hundreds of locations, about one million decisions per nightly run.
5. Keep zero hard-limit violations; every decision replayable.
6. Launch publicly (Product Hunt) with a hosted sandbox and land one design-partner pilot.

### Non-goals (for this phase)

- Replacing the customer's ERP, WMS or forecasting system.
- A chat assistant for purchasing questions.
- Letting the LLM call action tools or do arithmetic.
- Fine-tuning our own model.
- Supporting every ERP on day one (adapters are added by customer demand).

---

## 5. Product scope

### 5.1 Situations (playbooks)

| Situation | Trigger | Possible outcomes | Phase |
|---|---|---|---|
| Recommendation review (S1) | Their engine proposes an order | Accept, modify, reject, investigate; place and verify | Built |
| Constraint blocks purchase (S4) | Budget, storage, MOQ or shelf life prevents the order | Best feasible order, split across weeks, change request, escalate | 3 |
| Supplier short-ship (S2) | Supplier confirms less than ordered | Accept partial, alternate supplier top-up, transfer, new PO, escalate | 3 |
| Demand spike (S3) | Sales leave the forecast band | Expedite, top-up PO, transfer, wait (one-off), escalate | 3 |
| Late open POs | Expected date passes without receipt | Chase supplier, re-plan cover, alternate source | 3 |
| Portfolio budget | Nightly run over all products | Allocate budget and space by stockout risk and margin | 4 |
| Festival and promo buying | Event inside the cover period | Pre-build stock from forecast features | 5 |
| Supplier reliability | On-time or fill rate drops | Extra safety stock, shift volume, alert | 6 |
| Expiry and waste | Batches unlikely to sell before expiry | Markdown, transfer, cut next order | 6 |

### 5.2 Features by user

- **Buyers:** exception inbox; proposal with facts, options and reasons; approve, edit (re-validated) or reject with reason; reasons become confirmed lessons; daily digest (Slack, email, WhatsApp).
- **Managers and finance:** budget and storage respected across products; approval limits by value and role; change requests for budget or space; ROI view; supplier scorecards.
- **IT:** database, file and webhook connectors; YAML mapping; ERP adapters behind one interface; multi-tenant with SSO; Docker deployment, CI, monitoring, backups.
- **Trust and safety:** no action tools for the LLM; hard limits in code; read-back verification; replayable audit trail; release gate for prompt and model changes.

### 5.3 Autonomy levels (per customer, per category)

| Level | Name | Behaviour |
|---|---|---|
| 0 | Shadow | Read only; reviews recommendations and reports what it would have caught |
| 1 | Suggest | Proposes every order; a human approves each |
| 2 | Auto under limit | Places clean orders under a value and risk limit; exceptions to inbox |
| 3 | Automatic | Runs the category; humans review a daily digest |

A category moves up only when buyer agreement stays above an agreed threshold (proposal: 95% over 4 weeks) and orders are under the value limit. Hard limits apply at every level.

---

## 6. Requirements

### 6.1 Functional

| ID | Requirement |
|---|---|
| FR-1 | Ingest inventory, sales, forecasts, open POs, supplier terms, budgets and capacity from a database, file drop or webhook, mapped by configuration |
| FR-2 | Reject malformed rows into a quarantine table with a reason; never feed them to a decision |
| FR-3 | Accept recommendations from an external engine via API or feed, or generate a baseline when none exists |
| FR-4 | Detect situations (section 5.1) on events and in a nightly batch |
| FR-5 | For each situation, run the playbook loop (section 7.4) and produce one proposal with verdict, quantity, options considered and cited reasons |
| FR-6 | Enforce hard limits in code; a proposal that breaks one can never be executed |
| FR-7 | Route proposals by approval policy: auto-execute, buyer inbox, or escalate |
| FR-8 | Execute only through an ERP adapter; read back after draft and after submit; on mismatch, re-plan once then escalate |
| FR-9 | Keep at most one open run per (tenant, SKU, location) |
| FR-10 | Reserve budget on approval, commit on submit, release on cancel, atomically |
| FR-11 | Count our own placed orders as inbound stock in every later run |
| FR-12 | Capture buyer edits and reasons; turn them into lessons only after the buyer confirms |
| FR-13 | Store the full decision record (facts, prompt version, model, inputs, outputs, approvals) for replay |
| FR-14 | Shadow mode: run every playbook with execution disabled and report agreement and would-have-caught value |

### 6.2 Non-functional

| ID | Area | Target |
|---|---|---|
| NFR-1 | Scale | 1M SKU-location evaluations per nightly run within a 4-hour window |
| NFR-2 | LLM usage | LLM called only for exceptions; target under 5% of evaluations |
| NFR-3 | Safety | 0 hard-limit violations in evaluation and production |
| NFR-4 | Latency | Single on-demand run under 15 s at p95 |
| NFR-5 | Availability | 99.5% for the API in pilot; batch retries until success or dead-letter |
| NFR-6 | Idempotency | Every external action carries an idempotency key; retries never duplicate a PO |
| NFR-7 | Isolation | Tenant data separated at the repository layer or by Postgres row-level security |
| NFR-8 | Data residency | Indian region by default; in-region LLM option (DPDP Act readiness) |
| NFR-9 | Auditability | Decision records immutable and kept at least 12 months |
| NFR-10 | Cost | Track and cap LLM cost per tenant; target cost per evaluated decision to be set after shadow pilot |

---

## 7. Architecture

### 7.1 Overview

```
Customer systems (in)            Purchasing Supervisor                          Customer systems (out)
---------------------            ---------------------                          ----------------------
DB / warehouse --+                                                              +--> ERP (PO draft, submit, cancel)
CSV / SFTP ------+--> Connectors --> Canonical data --> Situation detectors -->  +--> Stock transfers
Reco engine -----+    (YAML map)     model (Postgres)          |                +--> Buyer inbox
Webhooks --------+                                             v                +--> Slack / email / WhatsApp
                                                     Playbook engine                 +--> Change requests
                                   facts -> data gate -> solver -> options -> LLM choose & explain
                                   -> validator -> approval policy -> adapter act -> read back & verify -> learn
                                                               |
                    Shared: memory . policy . forecast model . evaluation . audit trail . observability
```

A visual version: https://claude.ai/artifact/HqUGWZ4mPW4xfQ9CxJRozE

### 7.2 Components

| Component | Responsibility | Today | Change |
|---|---|---|---|
| Connectors (`ingestion`) | Pull or receive customer data; map to canonical model; quarantine bad rows; freshness monitor | Seed script only | New module |
| Canonical data model | One schema for items, locations, suppliers, stock, sales, forecasts, POs, terms, budgets, capacity, recommendations | Partly exists across `catalog`, `inventory`, `purchasing`, `budget`, `storage`, `suppliers`, `recommendations` | Add `tenant_id`, `model_version`, batch and expiry fields |
| Situation detectors | Emit situation events from data changes or nightly scans | Buyer clicks "Run agent" | New module |
| Playbook engine | Run the loop for a situation using that playbook's plug-in | Scenario 1 graph in `agent` | Extract interface; S1 becomes first plug-in |
| Planning / solver | Coverage, safety stock, rounding, caps, option generation; later portfolio allocation | `planning` | Reused; add option generators per playbook |
| Validator | Data-quality gate, hard limits, soft policies, groundedness check | `validation` | Add deterministic numbers-in-reasons check |
| LLM layer | Choose among options, explain; independent reviewer | `agent/llm` | Versioned prompts, separate reviewer fallback, backoff and circuit breaker |
| Approval policy | Decide auto / inbox / escalate by level, value, risk | Always human | New, per tenant and category |
| ERP adapter | Draft, read, submit, cancel, list open POs, create transfers | Execution imports mock directly | `ErpAdapter` interface; mock becomes `MockErpAdapter` |
| Execution | Act, read back, compare, re-plan once, escalate | `execution` | Calls adapter only; writes inbound PO record (fixes B1); budget ledger (fixes B2) |
| Memory | Buyer-confirmed lessons | Exact SKU × store, no expiry | Scopes, expiry, ranking, outcome tracking, cap of 5 per prompt |
| Forecast service | Trained global model, P50 / P90, backtests | Seeded numbers | Phase 5 |
| Jobs and scheduler | Background runs, retries, nightly batch | `asyncio.create_task` in web process | Job queue (Arq or Celery on Redis); scheduler |
| Events | Live UI updates | In-memory broadcaster | Redis pub/sub |
| Evaluation | Golden cases per playbook, live nightly eval, release gate | 25 cases, offline mode | Per-playbook sets, LLM-judge rubric, CI gate |
| Observability and audit | Traces, LLM calls, replay | Tokens, cost, latency only | Store prompt version, input, output; OpenTelemetry; append-only audit |

### 7.3 Key interfaces (sketch)

```python
class Playbook(Protocol):
    situation: str                                  # "recommendation_review", "short_ship", ...
    def required_facts(self, s: Situation) -> FactQuery: ...
    def options(self, facts: Facts) -> list[Option]: ...       # deterministic, pre-validated
    def hard_rules(self) -> list[Rule]: ...
    def allowed_verdicts(self) -> set[Verdict]: ...
    def actions(self, decision: Decision) -> list[ActionPlan]: ...
    def verify(self, plan: ActionPlan, observed: ErpState) -> VerifyResult: ...

class ErpAdapter(Protocol):
    async def create_draft(self, po: PoDraft, key: IdempotencyKey) -> ErpPo: ...
    async def read(self, ref: ErpRef) -> ErpPo: ...
    async def submit(self, ref: ErpRef, key: IdempotencyKey) -> ErpPo: ...
    async def cancel(self, ref: ErpRef, key: IdempotencyKey) -> ErpPo: ...
    async def list_open(self, location: str) -> list[ErpPo]: ...
```

Connector mapping example:

```yaml
feed: inventory
source: { kind: postgres, dsn_env: CUSTOMER_DSN, query_file: inventory.sql }
map:
  sku: item_code
  location: store_id
  on_hand: qty_available
  reserved: qty_reserved
  as_of: snapshot_ts
rules: { on_hand: ">= 0", as_of: "fresher_than 24h" }
```

### 7.4 The decision loop (every playbook)

1. **Trigger:** a detector emits a situation, or the nightly batch selects candidates.
2. **Gather facts:** code queries the canonical model for the facts the playbook declares.
3. **Data gate:** stale, missing or impossible data ends the run as INVESTIGATE before any LLM call.
4. **Calculate options:** solver computes need and generates feasible options within all caps.
5. **Clean-case shortcut:** if the baseline is in tolerance and unambiguous, decide by rule; no LLM.
6. **Decide:** LLM picks one option and gives reasons citing facts (structured output, schema-validated).
7. **Validate:** hard limits in code; every number in the reasons must appear in the facts; independent reviewer model. Two failures escalate.
8. **Approve:** approval policy auto-approves, routes to a buyer, or escalates.
9. **Act and verify:** adapter drafts, reads back, compares, submits, reads back; a material mismatch re-plans once, then escalates.
10. **Learn:** buyer reasons become pending lessons; outcomes (agreement, actual sales) feed evaluation and forecasting.

The graph ends at the human gate, so a restart never repeats a side effect.

### 7.5 Data model additions

| Entity | New fields / tables |
|---|---|
| All tables | `tenant_id` |
| `purchase_orders`, `po_lines` | `source` (seed, agent, erp), `erp_ref`, `eta`, `status` |
| `budget_ledger` (new) | reservation / commit / release entries per run, summed into committed |
| `agent_runs` | partial unique index on (tenant, sku, location) for open statuses; `playbook`, `policy_level` |
| `llm_calls` | `prompt_version`, `prompt_hash`, `input_json`, `output_json` |
| `lessons` | `scope`, `valid_from`, `valid_until`, `created_by`, `outcome_score` |
| `demand_forecasts` | `model_version`, `p50`, `p90` |
| `stock_batches` (new, phase 6) | batch, expiry date, quantity |
| `quarantine_rows` (new) | feed, raw row, reason |

### 7.6 Technology choices

| Concern | Choice | Alternative considered |
|---|---|---|
| Database | Postgres everywhere but unit tests | Keep SQLite default (rejected: concurrent writes) |
| Jobs | Arq or Celery on Redis | Temporal (revisit if approval flows become long-running) |
| Agent orchestration | LangGraph, bounded and deterministic routing | Free-form tool-calling agent (rejected: unverifiable) |
| LLM | Provider-agnostic client, pinned model ids, in-region option | Single provider (rejected: outage = no review) |
| Forecast | One global LightGBM or Nixtla model, quantile loss | Per-SKU statistical models (rejected: cold start, slow items) |
| Tracing | OpenTelemetry + Langfuse or LangSmith | Logs only |

---

## 8. Key design decisions (for review)

1. **The LLM chooses, it never computes or acts.** Options are produced and validated by code; the LLM picks and explains. Rationale: explainable, testable, no arithmetic errors, no prompt-injected actions.
2. **Playbooks over a general free-roaming agent.** Each situation has declared facts, options, rules and actions. Rationale: bounded behaviour, per-playbook evaluation, easy to add.
3. **Rule-only path for clean cases.** At a million evaluations a night, an LLM per decision is too slow and costly. The LLM handles exceptions only.
4. **Read-only investigation tools only, with a call budget,** for S2 and S3 (alternate suppliers, nearby stock). Never action tools.
5. **Configuration-based connectors.** A YAML mapping per feed, not custom ETL per customer. Honest limit: messy data still needs onboarding work; target "days", not "zero".
6. **Shadow mode as the entry point.** Lowest trust barrier; produces the evidence that sells the pilot.
7. **Autonomy earned per category** by measured agreement, never granted globally.

---

## 9. Playbook specifications

### 9.1 S1 Recommendation review (built)

- **Facts:** on hand, reserved, 28-day sales, forecast, open POs (including ours), lead time, MOQ, case pack, price, budget remaining, storage remaining, shelf life.
- **Options:** accept as is; modified quantity at the binding cap; reject (enough cover); investigate (data gate).
- **Hard rules:** never exceed budget remaining, storage remaining, shelf-life cover; respect MOQ and case pack.
- **Actions:** draft PO → read back → submit → read back.
- **Tests:** existing 25 cases plus B1–B3 regression tests.

### 9.2 S4 Constraint blocks purchase

- **Facts:** S1 facts plus stockout date, other open demands on the same budget and space.
- **Options:** largest feasible order now; split into tranches over the cover period; change request (budget or space) with the computed shortfall; escalate.
- **Hard rules:** never exceed limits; change requests never auto-approved.
- **Verify:** each tranche verified like S1; change-request status tracked; re-run on approval.

### 9.3 S2 Supplier short-ship

- **Facts:** original PO, confirmed quantity, days of cover with confirmed quantity, alternate suppliers (terms, reliability), stock at nearby locations, budget.
- **Options:** accept partial (cover is enough); top-up PO with alternate supplier; inter-store transfer; new PO with original supplier for later date; escalate.
- **Read-only tools:** `find_alternate_suppliers`, `nearby_stock` (call budget 4).
- **Verify:** amended original PO plus new PO / transfer together equal the need; read back both.

### 9.4 S3 Demand spike

- **Facts:** actual vs forecast by day, promo calendar, stock-out days, order concentration (one large customer order?), open POs and ETAs.
- **Detector:** sales above P90 for N consecutive days, or projected stockout before next ETA.
- **Options:** expedite existing PO; top-up PO; transfer; wait (judged one-off); investigate.
- **LLM role:** judge whether the spike is real, citing evidence; numbers stay in code.
- **Verify:** updated ETA or new PO read back; projected cover recomputed.

### 9.5 Later playbooks

Late open POs, portfolio budget, festival and promo buying, supplier reliability, expiry and waste follow the same interface. Each depends on a platform piece first (ERP receipts, nightly batch, forecast model, delivery history, batch-level stock respectively).

---

## 10. Reliability and failure modes

| Failure | Handling |
|---|---|
| Primary LLM down or rate-limited | Jittered backoff, circuit breaker, fallback provider; reviewer uses a different fallback than decider; if no independent reviewer, route to human |
| LLM output invalid | Schema validation, one retry with feedback, then escalate |
| Stale or missing data | Data gate ends run as INVESTIGATE; freshness alert per feed |
| ERP call fails or times out | Idempotent retry with same key; read back before any retry decision |
| ERP state differs from expectation | One re-plan; second mismatch escalates; never silently "fix" |
| Worker crash mid-run | Job queue retries; graph is side-effect free until the human gate; actions keyed by idempotency key |
| Duplicate triggers | Partial unique index on open runs; return existing run |
| Concurrent budget use | Row-locked budget ledger in one transaction |

---

## 11. Security and compliance

- Customer data connections read-only in shadow mode; ERP write credentials only from level 1 on, scoped to PO and transfer endpoints.
- Secrets in a secrets manager; never `.env` in production.
- Tenant isolation enforced in repositories or Postgres RLS; tested.
- Login rate limiting and lockout, JWT secret rotation, CSRF protection, SSO via OIDC.
- Prompt injection: supplier and product free text never reaches the prompt; lesson text wrapped as quoted data.
- Append-only audit log of who approved what, with which facts, model and prompt version.
- India DPDP Act readiness: processing agreement, Indian-region hosting, in-region LLM option.
- Pen test and a short security whitepaper before the first enterprise pilot.

---

## 12. Evaluation and quality gates

1. **Unit and graph tests** with a scripted LLM (exists).
2. **Golden set per playbook** on live models: grow from 25 to 200+ cases, including anonymised pilot cases; run nightly and on every prompt, model or policy change.
3. **Reason quality:** deterministic numbers-in-facts check plus an LLM-judge rubric, spot-checked monthly by a human.
4. **Production metrics:** buyer agreement rate, override size, escalation rate, hard-limit violations (0), stockouts and excess after orders, cost and latency per decision.

**Release rule:** a prompt, model or policy change ships only if verdict accuracy does not drop, hard-limit violations stay at 0, and cost and latency stay within an agreed margin. New versions run in shadow first, then 10% of runs, then all.

---

## 13. Success metrics

| Stage | Metric | Target |
|---|---|---|
| Engineering | Hard-limit violations | 0 |
| Engineering | Golden-set verdict accuracy | ≥ 95% |
| Shadow pilot | Agreement with buyers' final decisions | Measured; baseline for autonomy |
| Shadow pilot | Would-have-caught value | Reported in rupees (bad orders, stockouts) |
| Paid pilot | Stockout rate, days of cover, waste, buyer hours | Improvement vs baseline period |
| Launch | Sandbox sign-ups, design-partner conversations | Set before launch |

---

## 14. Roadmap

| Phase | Scope | Exit gate | Unlocks |
|---|---|---|---|
| 1 Harden | Fix B1–B3, rename, Docker, CI, README; quick agent fixes (prompt versioning, separate reviewer fallback, numbers check, lesson expiry) | All tests green, new B1–B3 tests, eval 25/25, `docker compose up` works | Safe demo |
| 2 Platform | Playbook interface (S1 as first plug-in, no behaviour change), canonical model with `tenant_id`, YAML connectors, recommendation API, `ErpAdapter` | Same eval results through the new interface; one CSV customer dataset loads end to end | Plug-and-play |
| 3 Scenarios | S4, then S2, then S3; late open POs; read-only tools | Golden set per playbook passes the release rule | Full assignment scope |
| 4 Scale | Postgres only, job queue, Redis events, nightly batch, approval policy, portfolio allocation | 1M-evaluation batch within window on synthetic data | Exceptions-only inbox |
| 5 Forecast | Global model, P50 / P90, backtests, festival and promo features | Beats current forecast on WAPE and bias in backtest | Festival and promo buying |
| 6 Depth | Supplier scorecards, batch and expiry tracking | Enough delivery history from a live customer | Supplier reliability, expiry and waste |
| Launch | Hosted sandbox, demo video, Product Hunt, shadow pilot with a design partner | After phase 3 | First customer |

**Estimate (HYP):** phases 1–3 about 2–3 months for one person; all phases about 5–6 months. Later items appear on the launch page as a public roadmap, not as shipped features.

---

## 15. Go-to-market

- **Launch** after phase 3 with a sandbox on demo data and a 2-minute video of the supervisor catching a bad order.
- **Sell** through shadow-mode trials: 2–4 weeks read-only, then a 4–6 week paid pilot on one category in one city, measured against a baseline.
- **Pricing options:** per location per month or per active SKU-location, plus onboarding; higher tier for auto-approval and portfolio allocation.
- **Lead metric:** stockouts avoided and working capital freed, in rupees.
- Product Hunt brings visibility and early users; retail buyers mostly come from direct outreach backed by that proof.

---

## 16. Risks and open questions

### Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Wrong restocking model: many dark stores are refilled by transfers from a central warehouse, not by POs | Core flow mismatched to market | Interview 8–10 operators before phase 3; transfer orders are a first-class action in `ErpAdapter` |
| Customer data quality | Slow onboarding, wrong decisions | Data contracts, quarantine, data gate, shadow mode first |
| Forecast is weak | Buyers distrust proposals | Phase 5 with backtests; allow plugging in the customer's own forecast |
| Incumbents (Increff, RELEX, Blue Yonder, o9, Lokad) | Hard to differentiate | Position as the exception and verification layer on top of existing tools |
| ERP write access refused | No autonomy | Level 0–1 still valuable; draft POs and exports |
| LLM cost at scale | Margins | Rule-only path, LLM for exceptions only, per-tenant budgets |
| One-person team | Timeline slips | Phase gates; launch after phase 3, not phase 6 |

### Open questions for the reviewer

1. Is the playbook abstraction the right cut, or should S2–S4 be built concretely first and the interface extracted after (my current lean: extract from S1 now, keep it minimal)?
2. Arq vs Celery vs Temporal for jobs, given human approvals can wait hours?
3. Should we support the customer's own forecast as an input from day one instead of building ours first?
4. Tenant isolation: repository filtering or Postgres RLS from the start?
5. `main` is 15 commits ahead of `develop`; which branch is the base for phase 1?
6. Final product name (options in the audit: Replenix, StockSense, BuyPilot, Procura, OrderMind, DarkStore OS) — trademark and domain not yet checked.

---

## Appendix A. Glossary

- **SKU × location:** one product at one store or warehouse; the unit of a decision.
- **Protection period:** lead time plus review cycle; the window an order must cover.
- **Safety stock:** extra stock for demand uncertainty; today z · σ · √P at 95% service, later from forecast P90.
- **MOQ / case pack:** supplier's minimum order and the multiple orders must be rounded to.
- **Shadow mode:** reviews decisions without executing anything.
- **Playbook:** the declared facts, options, rules, actions and checks for one business situation.
- **WAPE:** weighted absolute percentage error, a forecast accuracy measure.

## Appendix B. Evidence for B1–B3 (at `42e65bf`, before the module-layer refactor)

- B1: agent orders written in `erp_mock/service.py:70`; planner reads `purchase_orders` in `planning/repository.py:112`, written only by `seed/scenario1.py:149`.
- B2: `committed_inr` set only at `seed/scenario1.py:208`, read at `planning/loader.py:96`, never updated.
- B3: `agent/service.py:140` `start_run` inserts a new `AgentRun` every call.
