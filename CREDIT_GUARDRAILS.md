# Credit Guardrails

**Credit Guardrails** gives organizations budgets, alerts, and an approval-driven top-up process for Copilot Studio agent **Copilot Credit** consumption. It complements [Agent Inventory](./AGENT_INVENTORY.md) / [Agent Insights Hub](./AGENT_INSIGHTS_HUB.md) (which collect consumption data) and [Compliance Hub](./COMPLIANCE_HUB.md) / [PowerShield](./POWER_SHIELD.md) (which govern configuration and connector access) by governing **spend**.

> [!IMPORTANT]
> **Enforcement stays with the Power Platform admin center.** The only mechanism that stops an agent's credit usage is PPAC **Stop usage** (Manage → Licensing → Copilot Studio → Manage Agents). Credit Guardrails observes consumption, alerts owners, routes approvals, and automates allocation changes **where an API exists** — it never stops an agent itself.

## What it does

- **Budgets** — assign each agent a credit budget per period (Agent Budget table), with owners and policies.
- **Monitoring** — a scheduled **Consumption Sync** flow snapshots per-agent credit consumption (from the kit's Insights Hub data, with CSV fallback) and detects new, unmonitored agents.
- **Alerts** — a **Threshold Watcher** flow sends Teams adaptive cards at 80% of budget and a confirm-stop card at 100% (the stop itself is a manual PPAC action).
- **Top-up requests** — makers request additional credits from the warning card; requests are routed through **auto / standard / escalated** approval tiers per Budget Policy, using the Approvals connector with manager fallback via Office 365 Users.
- **Fulfillment** — an **Allocation Executor** flow (feature-flagged **off** by default) applies approved environment-level allocations via the Power Platform API (`licensing/allocationsV2`, entitlement `MCSMessages`, api-version `2024-10-01`). Anything without an API — agent-level limits, or policy blocks such as `TenantPoolLockedByPolicy` — routes to a **ManualPpac** admin card with a deep link to PPAC.
- **Hygiene** — an **Expiry And Digest** flow expires stale requests and sends admins a periodic digest.

## Components

| Piece | Where |
|---|---|
| Dataverse tables: Agent Budget, Credit Snapshot, Credit Request, Budget Policy, Budget Owner | Solution `CreditGuardrailsForCopilotAgentKit` (prefix `cgk`) |
| Model-driven app "Credit Guardrails" (Budgets / Requests / Configuration areas) | Solution |
| Six cloud flows (see enablement order below) | Solution |
| Adaptive card payloads | [`CreditGuardrails/cards/`](./CreditGuardrails/cards/) |
| Custom connector (Power Platform API licensing) | [`CreditGuardrails/connector/`](./CreditGuardrails/connector/) |
| Deployment settings template | [`CreditGuardrails/config/deploymentSettings.template.json`](./CreditGuardrails/config/deploymentSettings.template.json) |

> [!NOTE]
> The Dataverse solution source (`CreditGuardrails/SolutionPackage/`) is added in the build's Stage 2. Schema details are specified in the design plan (v1 §5). *[CONFIRM] — v1 plan pending commit to `docs/plans/`.*

## Prerequisites

- Copilot Agent Kit main solution installed (Credit Guardrails reads agent and consumption data collected by the kit).
- Microsoft Teams and Approvals available to budget owners and approvers.
- For the Allocation Executor (optional, off by default): a Microsoft Entra app registration configured for the Power Platform API, an identity permitted to manage licensing and capacity (Power Platform Administrator / Global Administrator or equivalent), and an Azure Key Vault to back the `cgk_PPApiSecret` secret environment variable.

## Setup

1. **Import the solution** (managed for production, unmanaged for dev).
2. **Connection references** — create/bind connections for:
   - Credit Guardrails - Dataverse
   - Credit Guardrails - Teams
   - Credit Guardrails - Approvals
   - Credit Guardrails - Office 365 Users
   - Credit Guardrails - SharePoint
   - Credit Guardrails - HTTP with Microsoft Entra ID (Base Resource URL and Microsoft Entra ID resource URI: `https://api.powerplatform.com`)
3. **Environment variables** (`cgk_`):
   | Variable | Default | Notes |
   |---|---|---|
   | `cgk_ExecutorEnabled` | **No** | Leave off until the executor prerequisites are configured and tested |
   | `cgk_PPApiSecret` | — | **Azure Key Vault-backed secret** environment variable; never a plain-text value |
   
   *[CONFIRM] Full list per v1 §5.6.*
4. **Enable cloud flows child-first** (kit convention — Grandchild → Child → parent):
   1. Credit Guardrails | Allocation Executor (Child) *(stays effectively disabled while `cgk_ExecutorEnabled` = No)*
   2. Credit Guardrails | Threshold Watcher (Child)
   3. Credit Guardrails | Request Intake (Child)
   4. Credit Guardrails | Approval Router
   5. Credit Guardrails | Expiry And Digest
   6. Credit Guardrails | Consumption Sync
5. **Assign security roles**:
   | Role | Access |
   |---|---|
   | Credit Guardrails Administrator | Full access to all Credit Guardrails tables and configuration |
   | Credit Guardrails Approver | Read budgets/snapshots; write request decisions |
   | Credit Guardrails Maker | Read own budgets; create requests |
6. **Create Budget Policies and Agent Budgets** in the Credit Guardrails app, then run Consumption Sync once to seed snapshots.

## Usage walkthroughs

### Maker / agent owner
1. You receive a Teams **threshold warning card** when your agent crosses 80% of budget.
2. Choose **Request credit top-up**, fill in credits needed, urgency, and business justification.
3. Track the request in the app (**My Requests**); you receive a **decision notification card** when it's decided.

### Approver
1. You receive an **approval request card** (tier decided by Budget Policy: auto / standard / escalated; manager fallback if no approver resolves).
2. Approve or reject with an optional comment — the decision is written to the request's audit section.

### Administrator
1. **Onboarding**: when Consumption Sync detects an unmonitored agent, you receive an **onboarding card** — create a budget or ignore.
2. **Manual fulfillment**: when an approved request can't be automated (agent-level limit, or `TenantPoolLockedByPolicy`), you receive an **admin action card** with a PPAC deep link (Manage → Licensing → Copilot Studio → Manage Agents); complete the change in PPAC and press **Mark as completed**.
3. **Enforcement**: at 100% of budget you receive a confirm-stop card — stopping usage is *your* action in PPAC, never the flow's.

## Limitations

- Enforcement (stopping usage) is manual-only by design — PPAC **Stop usage** is the sole enforcement point.
- Agent-level credit limits have no public API; they always use the manual PPAC path (`ManualPpac`).
- The Allocation Executor writes the **complete** environment allocation (PUT semantics) — concurrent manual PPAC edits between read and write can be overwritten.
- Consumption data freshness is bounded by the upstream licensing API's reporting lag and the Consumption Sync schedule.
- *[CONFIRM] Additional limitations per v1 §5.8.*

## Related documentation

- [Component folder](./CreditGuardrails/README.md)
- [Design and execution plans](./docs/plans/)
- Microsoft Learn: *Manage Copilot credit allocations programmatically* (Power Platform API `licensing/allocationsV2`)
