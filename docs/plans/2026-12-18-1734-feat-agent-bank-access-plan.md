---
title: Agent Bank Access - Plan
type: feat
date: 2026-12-18
topic: agent-bank-access
artifact_contract: ce-unified-plan/v1
product_contract_source: ce-brainstorm
execution: code
---

# Agent Bank Access - Plan

## Goal Capsule

- **Objective:** Lennart's agents, starting with the OpenBot agent Martin, can read current balances and search the transaction history of every account Lennart holds at his six banks through one private access point, so he no longer opens bank apps to check liquidity or to reconcile payments.
- **Product authority:** This plan covers the data foundation and read-only agent access. The dashboard, payment initiation and a hosted service for other people are context, not active scope. Mentat's product direction was reset on 2026-12-18 and `STRATEGY.md` was removed; where this plan conflicts with `docs/plans/2026-07-02-001-feat-product-iterations-plan.md` (insights computed in Mentat, CLI-first, units U4 to U8), this plan wins.
- **Open blockers:** None.

---

## Product Contract

### Summary

Mentat becomes a self-hosted bank access service on ludos-mac, reachable over Tailscale. It connects all of Lennart's accounts, keeps balances and transactions in its own durable store, and gives agents one MCP endpoint with a read-only key per agent, a query over the stored data and a few prepared views. A minimal web interface covers connecting accounts, renewing bank consents and managing agent keys.

```mermaid
flowchart TB
  F[FinTS: Sparkasse Lueneburg, Sparkasse Uelzen, Volksbank Mittweida, FYRST] --> S[Mentat store: balances and transactions]
  E[PSD2 via aggregator: C24 private and joint] --> S
  V[Vivid Business API] --> S
  S --> M[One MCP endpoint, read-only key per agent]
  M --> A[Agents in the tailnet, first: Martin in OpenBot]
  W[Web interface: connect, renew consent, manage keys] --> S
```

### Problem Frame

Lennart's money sits in at least seven accounts at six institutions: Sparkasse Lüneburg, Sparkasse Uelzen, Volksbank Mittweida, C24, Vivid Business and FYRST. At C24 he holds a private account and a joint account with Jasmin. Vivid Business runs on Banking Circle, and FYRST runs on Postbank systems. Checking whether money runs short anywhere means opening about ten apps. Every Monday he matches bank transactions against open invoices from his email by hand, in online banking and Gmail, which takes about 30 minutes. Later he wants an agent to schedule transfers from invoice due dates so he only approves them.

Current LLM agents can do this reconciliation and analysis themselves once they have the data. What they lack is access. Every institution has a different interface, some demand an app approval per connection, history windows differ, and nothing gives an agent the whole picture in one place. Connecting each bank to each agent separately multiplies setup effort, spreads credentials and costs tokens, because agents then load many tool sets and crunch raw data.

The earlier direction assumed weaker models: Mentat's own code would compute tags and insights, and LLMs would only propose. That assumption no longer holds, so Mentat's job narrows to reliable, private access.

### Actors

- A1. Lennart: owns the accounts and the Mentat instance, connects banks, renews consents, issues and revokes agent keys.
- A2. Agent: reads through MCP, on a schedule or ad hoc. The first agent is Martin, an OpenBot agent on ludos-mac; other self-hosted agents in the tailnet follow.
- A3. Bank or data provider: FinTS servers, the PSD2 aggregator, the Vivid Business API. Each sets its own consent lifetime, fetch limits and history window.

### Key Decisions

- **Mentat is a standalone bank service with its own slim MCP.** (session-settled: user-directed, chosen over a complete "Executor for banking" and over a Mentat app inside Executor: bank credentials stay under Lennart's control, Martin gets data soonest, and Executor can still front Mentat later.) Governs R8, R9, R14.
- **Agents get a query over stored data plus a few prepared views, not one tool per question.** (session-settled: user-approved, part of the chosen approach: it answers questions nobody anticipated and returns results instead of raw rows, which saves tokens.) Governs R11, R12.
- **Mentat keeps transactions durably, independent of each bank's history window.** (session-settled: user-approved, Vivid returns only 90 days, and recurring-cost or cash-flow questions need longer history.) Governs R6, R7.
- **Mentat runs on ludos-mac and is reachable only inside Lennart's Tailscale network.** (session-settled: user-directed, chosen over a rented server, a home Mac exposed through a public tunnel, and deferring the choice: the data stays at home and off the public internet.) Governs R15.
- **Self-host first, keep a hosted service for other people possible.** (session-settled: user-directed, chosen over self-host only, open-source self-host, and a hosted service from day one.) Governs R16.
- **This plan covers the data foundation and agent access; the dashboard and payments follow.** (session-settled: user-directed, chosen over dashboard first and over one plan for everything.)
- **"Kontoauszüge" means agent-searchable transaction history, not official bank PDF statements.** (session-settled: user-directed, chosen over generated and official PDF statements: the agent needs searchable bookings, not bank documents.) Governs R10.
- **Payments, when they come, keep the bank's own approval.** The agent initiates on request, Mentat forwards it, and Lennart checks and approves in his bank's app, as with a transfer started from DATEV. (session-settled: user-directed, chosen over payments without any manual approval.)

### Requirements

**Coverage and freshness**

- R1. Mentat connects every account Lennart holds at Sparkasse Lüneburg, Sparkasse Uelzen, Volksbank Mittweida, C24 (private and joint), Vivid Business and FYRST, including sub-accounts the institution exposes.
- R2. Each connection keeps working without Lennart's involvement between the consent renewals the bank requires.
- R3. Mentat fetches balances and transactions in the background within each bank's fetch limits, and serves agent requests from stored data.
- R4. Every balance and transaction answer states, per account, when its data was last fetched successfully.
- R5. When an account cannot be refreshed, for example because a consent expired or the bank requires a TAN, Mentat reports this per account in agent answers and in the web interface instead of presenting old data as current.

**History**

- R6. Mentat keeps every fetched transaction durably, so history grows beyond each bank's retrieval window.
- R7. Lennart can backfill an account's older history once from a bank export file, without creating duplicates of transactions Mentat already holds.

**Agent access**

- R8. Agents reach all connected accounts through a single MCP endpoint.
- R9. Each agent gets its own key that can only read, can be revoked on its own, and in this version sees all accounts.
- R10. Agents can search transactions across accounts by text, amount, date range, account and counterparty.
- R11. Agents get prepared views for at least the current balances of all accounts and the transaction search in R10.
- R12. Agents can run their own read-only queries over stored balances and transactions and receive only the results.

**Setup and trust**

- R13. A web interface on the same instance lets Lennart connect accounts, renew bank consents, and create or revoke agent keys.
- R14. Bank credentials and consents stay inside Mentat; agents never receive them.
- R15. Mentat is reachable only from devices in Lennart's Tailscale network.
- R16. Bank access paths and the storage location stay replaceable, so a later hosted service can use a licensed data provider and cloud storage without changing what agents see.

### Key Flows

- F1. Connect an account
  - **Trigger:** Lennart adds an institution in the web interface.
  - **Actors:** A1, A3
  - **Steps:** Lennart enters access data or starts the provider's consent; he approves in the bank's app; Mentat fetches the available history and balances; the account shows as connected with its data date.
  - **Covered by:** R1, R6, R13, R14
- F2. Monday reconciliation
  - **Trigger:** An OpenBot routine starts Martin every Monday.
  - **Actors:** A2
  - **Steps:** Martin asks Mentat for last week's incoming transactions across all accounts; he reads open invoices from Gmail with his own tools, outside Mentat; he reports to Lennart which invoices are still unpaid.
  - **Covered by:** R4, R8, R10, R12
- F3. Consent renewal
  - **Trigger:** A bank consent expires or the bank demands a TAN for further fetches.
  - **Actors:** A1, A2, A3
  - **Steps:** Background fetching for that account stops; agent answers and the web interface flag the account; Lennart renews in the web interface and approves in the bank's app; fetching resumes.
  - **Covered by:** R2, R5, R13

### Acceptance Examples

- AE1. **Covers R3, R4.** Given all accounts were fetched at 06:00, when Martin asks for all balances at 09:00, then he gets every account's balance marked as of 06:00, and Mentat does not contact the banks for that request.
- AE2. **Covers R5.** Given the C24 consent expired yesterday, when Martin asks for all balances, then both C24 accounts show their last known balance with its date and a note that the consent needs renewal, while the other accounts are current.
- AE3. **Covers R6.** Given Vivid was connected in October, when Martin searches Vivid transactions from October in March, then he finds them, although Vivid itself returns only the last 90 days.
- AE4. **Covers R7.** Given Mentat already holds a Sparkasse account's transactions since November, when Lennart backfills a Sparkasse export covering September to December, then September and October are added and November and December are not duplicated.
- AE5. **Covers R9.** Given Lennart revoked one agent's key, when that agent sends any request, then it is refused, and other agents keep working.
- AE6. **Covers R15.** Given a device outside the tailnet, when it sends a request to Mentat, then the request does not reach Mentat.

### Success Criteria

- Lennart no longer opens bank apps to check balances; Martin answers "where is money running short" from Mentat.
- The Monday reconciliation runs as a Martin routine without manual bank access.
- Consent renewals are Lennart's only routine bank interaction, at the cadence each bank imposes.

### Scope Boundaries

**Deferred for later**

- Dashboard for Lennart with cash flow, income versus expenses, fixed costs and subscriptions.
- Prepared analysis views for cash flow, income versus expenses, fixed costs and subscriptions; until then agents compute them through R12.
- Payment initiation, including scheduled transfers from invoice due dates.
- Per-account permissions per agent key.
- A log of which agent requested what.
- Access for agents hosted in a vendor's cloud, for example through Tailscale Funnel.
- A hosted service for other people, which needs a licensed data provider or a BaFin registration as Kontoinformationsdienst.
- Fronting Mentat with Executor.
- Official bank PDF statements.

**Outside this product's identity**

- Bookkeeping, tax returns and invoice management; Haben and similar tools cover that.
- Mentat writing financial insights or narratives itself; agents do that from Mentat's data.
- Automating the bank's approval step for payments.

<!-- ce-section: work-relationships -->
### How This Work Fits Together

This plan covers the data foundation and read-only agent access. The breakdown below is the current understanding, not a committed roadmap.

- Dashboard for Lennart
  - Depends on the stored data in R6 and the views in R11.
  - Can proceed independently of payment initiation.
- Prepared analysis views (cash flow, fixed costs, subscriptions)
  - Depends on R6 and R12.
  - Shares its views with the dashboard.
- Payment initiation
  - Depends on the connections in R1.
  - Still to decide: the approval path per bank; Vivid's API cannot send payments yet.
- Hosted service for other people
  - Depends on R16.
  - Still to decide: licensed provider and business model.

### Dependencies / Assumptions

- Access paths per institution, from research on 2026-12-18: FinTS for Sparkasse Lüneburg, Sparkasse Uelzen and Volksbank Mittweida; FYRST through the Postbank FinTS server with BestSign, reported by other users and not tested here; C24 has no FinTS and is reachable only through PSD2; Vivid Business through its own API, because its FinTS access asks for an app approval on every connection.
- The Vivid Business API is in beta, needs a paid Vivid plan, and returns 90 days of transactions. Lennart is assumed to have a paid plan.
- Enable Banking's restricted mode is free for personal use on one's own accounts. Consents last about 180 days, and many banks allow about four unattended fetches per day.
- FinTS banks require a TAN approval for fetching at intervals; the interval per bank is unverified.
- Through the C24 joint account, agents see Jasmin's transactions. This is assumed to be agreed with her.
- ludos-mac is always on, and Martin runs on it or elsewhere inside the tailnet. OpenBot can use external MCP servers.
- Existing code: the AqBanking wrapper fetches accounts and balances, not transactions (`src/personal_finance_agent/aqbanking.py`); the local ledger is a JSONL file (`src/personal_finance_agent/ledger/`); the profile-driven CSV importer exists (`src/personal_finance_agent/connectors/`). An architecture review on 2026-12-18 reproduced cases in which a CSV import removes another account's transactions or a whole month, and in which a German-format amount `12.34` is read as `1234.0`. R6 and R7 must not inherit these defects.

### Outstanding Questions

**Resolve Before Planning**

- None.

**Deferred to Planning**

- Which existing Python code to keep, and whether the store stays JSONL or moves to SQLite.
- Whether FinTS stays on AqBanking or moves to a FinTS library.
- The refresh schedule per bank, and whether an agent can trigger a fresh fetch where a bank allows it without a TAN.
- How Lennart learns about a needed consent renewal when no agent is asking.
- The form of the read-only query in R12.
- How backfilled transactions are matched to fetched ones for the same account (R7).

### Sources / Research

- Executor, the model for the access pattern: https://executor.sh/docs and https://executor.sh/docs/concepts/tools-and-approvals
- OpenBot MCP support: https://github.com/openbot-hub/openbot/blob/main/docs/openbot-mcp.md
- Enable Banking coverage, limits and restricted mode: https://enablebanking.com/knowledge-base
- GoCardless Bank Account Data closed to new users since 2025: https://github.com/actualbudget/actual/issues/5445
- C24 PSD2 access through finAPI, no FinTS: https://hilfe.c24.de/hc/de/articles/360017014279-Wie-ist-PSD2-bei-der-C24-Bank-umgesetzt
- Vivid Business API and MCP: https://vivid.money/en-eu/business/api/ and FinTS approval per connection: https://help-business.vivid.money/en/articles/17744258-how-do-i-connect-my-accounting-software-to-vivid-business-via-fints-hbci
- FYRST through Postbank FinTS: https://github.com/Speicherstadt/haben/pull/2901
- Haben, adjacent self-hosted bookkeeping with FinTS, Enable Banking and MCP: https://github.com/Speicherstadt/haben
- Previous product plan: `docs/plans/2026-07-02-001-feat-product-iterations-plan.md`
- CSV import contract: `docs/plans/2026-09-03-003-feat-csv-import-adapters-plan.md`
