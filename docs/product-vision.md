# Product vision: a plug-and-play AI purchasing supervisor

Written 2026-12-06. Companion to [audit-and-improvement-plan.md](audit-and-improvement-plan.md) (what is wrong with the repo today) and the original brief (`AI Buyer Agent — Assignment.pdf` at the repo root).

## In six lines

**What we are building**
1. A plug-and-play "AI purchasing supervisor" for any business that holds stock in several places (dark stores, warehouses, shops) and buys from suppliers.
2. It plugs into a company's database, ERP or existing recommendation engine, reviews each purchase decision, flags the bad ones, and handles routine cases within limits the customer sets.
3. Only real exceptions go to a human, each with evidence attached. The goal is to sell it, starting with a read-only "shadow mode" pilot.

**What the project is today**
1. The repo `rappi-turbo` is the assignment prototype. It handles only Scenario 1 (review a "buy 800 units" recommendation) end to end: backend, agent, mock ERP, UI, 25 test cases.
2. It runs only on seeded fake data for a Mumbai dark-store setup, one product × store at a time, for one company.
3. It has 3 known bugs (B1-B3: double orders, budget never used up, no per-item lock), still carries Rappi's name, and has no Docker or CI.

## Is the audit a good plan for a sellable product?

Good engineering plan, half a plan for selling.

**Right:** B1-B3 are real bugs (checked in code). The core design (code does the maths, the LLM only judges, a human approves, the ERP is read back) is the best selling point. The priority order and the agent audit are accurate.

**Missing:**
1. **It may model the wrong restocking flow.** The app has each dark store buying from suppliers with POs and lead times. In Indian quick commerce, central purchasing often buys into a mother warehouse and dark stores are refilled by daily stock transfers. Check this with real operators before building more.
2. **The numbers do not match quick-commerce reality.** A 7-day order cycle is far slower than daily refills. Perishables drive most of the waste. A real customer has roughly 5-10k SKUs across hundreds of stores, around a million decisions a night, so an LLM call per decision is too slow and costly. The rule-only path must handle most decisions.
3. **The forecast is the product; the LLM is the extra.** Buyers judge stockouts and forecast accuracy, not the prose of the reasons. Forecasting belongs right after the bug fixes.
4. **No competitor analysis.** Increff, RELEX, Blue Yonder, o9 and Lokad already sell replenishment software. A plausible position: exception handling and explainable orders, with human approval, on top of whatever forecasting the customer has.
5. **Thin target market.** The big players build in-house. Better entry points to validate: D2C and FMCG brands stocking quick-commerce warehouses, and regional grocery or pharmacy chains.
6. **10 weeks for one person is optimistic.** More like 4-6 months.

## What the assignment asks

Four scenarios, only the first is built:

1. **Review a recommendation** ("buy 800 units"): accept, modify, reject or investigate. Built.
2. **Supplier short-ships:** PO for 500, supplier can send 250. Source elsewhere, raise another PO, live with current stock, or escalate.
3. **Demand jumped:** sales well above forecast, the open PO is no longer enough. Should the plan change, and what evidence proves it?
4. **A constraint blocks the purchase:** budget, storage or MOQ. Find an alternative instead of executing blindly.

Optional extras it lists: open POs, supplier reliability, alternate suppliers, promotional buying, forecast anomalies, replenishment, safety stock, seasonal demand.

All of them follow one loop, which Scenario 1 already implements:

> something happens -> gather facts -> calculate the possible options -> decide -> check against hard limits -> human approves (or policy auto-approves) -> act in the ERP -> read it back and verify -> learn

So the framework is Scenario 1's pipeline made general, not a new product.

## What problem it solves

Any business holding stock at several locations and buying from suppliers: dark stores, grocery and pharmacy chains, restaurant and cloud-kitchen supply, D2C warehouses, spare-parts distributors, hospital supplies.

The shared pain: buyers drown in exceptions. Recommendations they do not trust, suppliers that short-ship or deliver late, demand that moves, budgets and storage that block orders, and ERP orders nobody double-checks. The product sits between their data or recommendation engine and their ERP, reviews every decision, handles routine cases inside the customer's limits, and sends only real exceptions to a human with the evidence.

## The plug-and-play design

```
Customer side                 Your framework                                   Customer side
-------------                 --------------                                   -------------
DB / warehouse -+                                                             +-> ERP (PO, transfer)
CSV / SFTP -----+-> Connectors -> Canonical data -> Situation detectors ->    +-> Slack / email
Their reco      |   (mapping       (items, stores,     |                      +-> Change requests
engine ---------+    config)        stock, POs, ...)   v
                                              Playbook engine
                                   facts -> solver -> options -> LLM picks ->
                                   validator -> approval policy -> action -> verify
                                                       |
                                        Memory . Eval harness . Audit trail
```

Six parts:

1. **Connectors and one shared data model.** One schema (item, location, supplier, stock snapshot, sales, forecast, PO or transfer, supplier terms, budget, capacity, recommendation). Each customer gets a YAML mapping (their table and column to your field), not custom code. Their recommendation engine stays; its output arrives as a "Recommendation" event and we act as reviewer. Customers with no engine use a built-in baseline.
2. **Situation detectors** decide when work starts: a new recommendation (S1), a supplier confirms less than ordered (S2), sales leave the forecast band (S3), a plan would break a limit (S4), a PO is late, supplier on-time rate drops, stock nears expiry, a promo is coming.
3. **Playbooks**, one per situation. Each declares the facts it needs, how options are generated, hard rules, allowed verdicts and actions, and approval policy. A new playbook is a config plus a small plugin; it never touches the core.
4. **Shared engines** in plain code: coverage and safety-stock calculator, option generator, constraint checker, later the portfolio allocator (audit B4). The LLM never does arithmetic.
5. **Action adapters** for ERPs, transfer orders and notifications behind one interface (the audit's `ErpAdapter`, made general).
6. **Policy and evaluation.** Autonomy levels per customer and category, a test set per playbook, every decision replayable.

How the remaining scenarios fit:

| Scenario | New facts needed | Options the code generates | What the LLM does |
|---|---|---|---|
| 2 Short-ship | Supplier confirmation, alternate-supplier catalogue, days of stock cover | Accept the partial, top up from an alternate supplier, raise a new PO later, transfer from another store, escalate | Picks and explains; read-only tools check alternates and nearby stock |
| 3 Demand spike | Sales vs forecast, promo calendar, stock-out days, one-off bulk orders | Expedite the PO, top-up PO, transfer, wait if one-off | Judges whether the spike is real, citing evidence |
| 4 Constraint | Existing caps plus the change-request flow | Partial order, split across weeks, request more budget or space, rank against other products | Explains the trade-off |

Scenario 4 is mostly Scenario 1's caps plus the change-requests page that is still a placeholder. Scenarios 2 and 3 give the unused `max_tool_calls` setting a job: a small set of read-only investigation tools with a call budget.

## Honest limits

- "Plug and play" is only partly keepable. Customer data is messy. "Set up in days with a mapping config" is realistic; "zero setup" is not. Mapping each customer's data is the biggest real effort.
- Write access to an ERP is a trust barrier. Start read-only, producing draft POs or an export.
- Do not build the general framework before a real customer. Extract it from 2-3 working playbooks instead of designing it up front.

## Go-to-market: shadow mode first

Plug into the customer's database and recommendation engine read-only and review every recommendation without acting. After 2-4 weeks, show them what would have been caught (for example "37 bad orders worth X rupees, 12 stockouts"). Almost no risk for the customer, and the easiest way to land a first one.

## Build order

1. Fix bugs B1-B3 and rename the product.
2. Turn Scenario 1 into the first playbook (a refactor, no behaviour change). Add the shared data model, a CSV/SQL mapping connector, and an API that takes in recommendations.
3. Scenario 4, then Scenario 2, then Scenario 3. Each reuses more of the last.
4. Detectors, nightly batch, autonomy policy, test cases per playbook.
5. Shadow-mode pilot with one design partner, then real data and a forecast model.

## Open items

- `main` is 15 commits ahead of `develop` (the audit was reviewed against `main`). Decide whether to merge `main` into `develop` before building.
- Talk to 8-10 people who run replenishment before committing to phases 2-4. Ask how restocking works, where it breaks, and what tools they use.
- Pick the new product name (options in the audit) and check trademark, domain and GitHub org.
