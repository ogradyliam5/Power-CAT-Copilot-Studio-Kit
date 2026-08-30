# Credit Guardrails (Proposed add-on)

> **Status:** Proposal / in development — not yet part of a kit release. Tracked in the Credit Guardrails feature-request issue. Design plans: [`docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md`](docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md) (feature spec) and [`docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`](docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md) (execution runbook).

**Credit Guardrails** gives every Copilot Studio agent a build/test **Copilot Credit budget** with an early warning (default **80%**), a hard-stop mirror, and a **"request more credits with justification"** approval workflow — the request/approval loop Microsoft explicitly leaves to each organization: *"The Power Platform admin center doesn't have a GitHub Copilot harness-specific request process. Use your organization's existing access and approval process."* (MS Learn, *Manage costs for agents powered by the GitHub Copilot harness*.)

**Pitch:** Compliance Hub for credits — budget thresholds plus PowerShield-style top-up requests, powered by the consumption data Agent Insights Hub already collects.

## Why

- Copilot Studio's **GitHub Copilot harness** bills **Copilot Credits for all work — build, test, preview, evals — regardless of M365 Copilot licensing**. Developer/trial environments start billing **1 September 2026**.
- Native controls exist but are unassembled: per-agent monthly limits with a notification threshold and a **Stop usage** toggle (PPAC → Licensing → Copilot Studio → **Manage Agents**), environment credit allocations with a tenant-pool draw switch, agent statuses (*Within limit / Nearing limit / Over limit*), and a downloadable consumption report.
- **There is no native request/approval loop.** Every organization must build one. Credit Guardrails is a reusable version, assembled from patterns the kit already ships (Compliance Hub thresholds/lifecycle, PowerShield request wizard → approve/reject → automated fulfillment, Agent Insights Hub consumption sync, Agent Inventory feed, Setup Wizard configuration).

## Personas

| Persona | What they get |
|---|---|
| **Maker** | Budget visibility, threshold warnings, a top-up request card with justification, decision notifications |
| **Budget owner / approver** | Approve/reject from a Teams card with burn history; small top-ups auto-approved by policy |
| **Admin (PPAC)** | Default budget per new GitHub-harness agent; a single action card with a deep link when a manual PPAC change is needed |
| **Finance / CoE** | Credits translated to currency, month-end forecast, full audit trail, monthly digest |

## Architecture

Ships as an **add-on solution** (`CreditGuardrailsForCopilotAgentKit`, publisher prefix `cgk_`) in [`CreditGuardrails/`](CreditGuardrails/) — own tables, flows, and a model-driven app. It integrates with Agent Insights Hub consumption data when present and degrades gracefully (CSV import fallback) when absent.

### Dataverse tables (prefix `cgk_`)

| Table | Purpose |
|---|---|
| `cgk_agentbudget` | One row per governed agent: agent/environment ids, harness type, monthly limit, alert threshold %, Stop-usage mirror, MTD credits, projected month-end, status (**WithinLimit / NearingLimit / OverLimit / Stopped / Unmonitored**), owner, cost center |
| `cgk_creditsnapshot` | Time series — one row per agent per sync (date, MTD credits, source: InsightsHub / CsvImport / PowerPlatformApi, is-billed flag) |
| `cgk_creditrequest` | The core ask — autonumber `CR-{SEQNUM:5}`; scope (AgentLimit / EnvironmentAllocation); current limit + requested increase; **required justification**; business impact (BlockedBuild / BlockedTest / ProductionRisk / Other); duration (ThisMonthOnly / Permanent); tier (AutoApprove / Standard / Escalated); status (Submitted / AutoApproved / PendingApproval / Approved / Rejected / Applied / Expired); full decision + application audit fields |
| `cgk_budgetpolicy` | Single config row — org defaults (see policy defaults below) |
| `cgk_budgetowner` | Approver routing: environment id → owner → escalation group / Teams channel |

### Cloud flows (enable child flows first, per kit convention)

| Flow | Trigger | What it does |
|---|---|---|
| `Credit Guardrails - Consumption Sync` | Scheduled (hourly/daily) | Reads consumption from Agent Insights Hub tables when present (**[CONFIRM]** table/column names), falls back to the PPAC downloadable consumption report (CSV) from a configured SharePoint drop-folder; designed as a source switch so future API adapters are additive. Detects new GitHub-harness agents with no budget row → creates one with policy defaults (status `Unmonitored`) and posts the admin onboarding card. Updates MTD credits, projected month-end and status on every budget row. |
| `Credit Guardrails - Threshold Watcher Child` | Budget row update | Crossed alert threshold (default 80%) → Teams Adaptive Card to the owner (MTD credits, limit, % used, currency equivalent, projected month-end, days remaining; **Request top-up** / **Acknowledge**). At 100%, the platform's **Stop usage** does the actual stopping — the flow marks status `Stopped`, notifies owner + budget owner, and offers a pre-filled request. |
| `Credit Guardrails - Request Intake Child` | Card submit / app form | Validates, snapshots current limit + MTD, computes the tier from `cgk_budgetpolicy`, sets status. |
| `Credit Guardrails - Approval Router` | Request created | **AutoApprove** tier → instant approval, logged. **Standard** → Power Automate Approvals to the environment's budget owner (fallback: requester's manager via Office 365 Users). **Escalated** → Approvals to the CoE/finance group with burn-history summary. 48h SLA reminder; full decision audit. |
| `Credit Guardrails - Allocation Executor Child` | Approved request (gated by `cgk_ExecutorEnabled`, default **off**) | **EnvironmentAllocation → fully automated** via Power Platform API `PUT /licensing/allocationsV2?api-version=2024-10-01`, entitlement `MCSMessages` (read-before-write; respects the `TenantPool` enforcement rule; `TenantPoolLockedByPolicy` → manual path with an explanatory card). **AgentLimit → admin-assisted** (no public API today): action card to the admin Teams channel with the exact new limit and a PPAC deep link; **Mark applied** stamps the audit fields (method `ManualPpac`). Strategy-switch design so an eventual agent-limit API changes only one branch. Requester notified either way. |
| `Credit Guardrails - Expiry And Digest` | Scheduled (daily + month-start) | Expires `ThisMonthOnly` raises (action card to re-lower in PPAC where manual); monthly CoE digest: top consumers, repeat requesters, stopped agents, approval SLA stats. |

### Approval tiers (policy defaults, all env-var overridable)

| Tier | Condition (requested increase) | Route |
|---|---|---|
| **AutoApprove** | ≤ 250 credits, once per agent per month | Approved instantly, logged |
| **Standard** | ≤ 5,000 credits | Budget owner approval (manager fallback), 48h SLA |
| **Escalated** | > 5,000 credits | CoE/finance group approval with burn history |

Other defaults: new GitHub-harness agents get a **500**-credit monthly limit; alert threshold **80%**; credit unit cost for currency display **$0.01 PAYG / $0.008 pack**.

### App surface

Model-driven app **Credit Guardrails** — areas: *Budgets* (views by status, snapshot subgrid + request history), *Requests* (My requests / Pending my approval / All), *Configuration* (policy, budget owners). Dataverse charts/dashboard: credits by agent, burn trend, requests by status.

### Adaptive Cards

Canonical payloads in [`CreditGuardrails/cards/`](CreditGuardrails/cards/): `threshold-warning`, `request-form`, `approval-request`, `decision-notification`, `admin-action-ppac`, `admin-onboard-agent`.

### Custom connector

[`CreditGuardrails/connector/`](CreditGuardrails/connector/) — typed actions `GetAvailability` and `PutAllocation` for the Power Platform API licensing endpoints (client-credentials auth against `https://api.powerplatform.com`).

## Setup (summary)

1. Import the solution (managed for production); recommended alongside the Copilot Agent Kit main solution.
2. Populate connection references and environment variables from [`CreditGuardrails/config/deploymentSettings.template.json`](CreditGuardrails/config/deploymentSettings.template.json) — full variable table in the [component README](CreditGuardrails/README.md). `cgk_PPApiSecret` must be an **Azure Key Vault-backed secret environment variable**; never store secrets in the repo or deployment settings.
3. Enable flows child-first: Threshold Watcher Child → Request Intake Child → Allocation Executor Child → Approval Router → Expiry And Digest → Consumption Sync.
4. Assign security roles: **Credit Guardrails Administrator** (full), **Credit Guardrails Approver** (read budgets/snapshots, write decisions), **Credit Guardrails Maker** (read own budgets, create requests).
5. Leave `cgk_ExecutorEnabled` **off** until the Entra app registration for the executor is configured and tested — the module is safe to install read-only.

## Explicit non-goals / limitations

- **Not an enforcement engine** — PPAC **Stop usage** is the only hard stop; this module observes, alerts, routes approvals, and automates what has an API.
- **No per-user cost attribution** — billing is agent/environment level by design.
- **No scraping of undocumented PPAC endpoints** — the agent-limit change path stays admin-assisted until Microsoft ships an API.

## Source references

- MS Learn: *Manage costs for agents powered by the GitHub Copilot harness*
- MS Learn: *Overview of billing for agents powered by the GitHub Copilot harness*
- MS Learn: *Tutorial — Manage Copilot Credits allocations programmatically* (`licensing/allocationsV2`, `MCSMessages`, `TenantPool`, `TenantPoolLockedByPolicy`, api-version `2024-10-01`)
- MS Learn: *Power Platform inventory sample queries* (harness derived from `isCLIAgent` / `model` / `createdIn`)
- MS Learn: *Manage Copilot Credits and capacity for Copilot Studio*
