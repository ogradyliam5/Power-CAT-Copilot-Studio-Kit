# Credit Guardrails

**Credit Guardrails** is a Copilot Agent Kit add-on module that gives every Copilot Studio agent a build/test **Copilot Credit budget** with an 80% early-warning, a hard-stop mirror, and a **"request more credits with justification"** approval workflow.

It observes consumption, alerts owners at configurable thresholds, routes top-up requests through tiered approvals, and automates allocation changes where an API exists (Power Platform API `licensing/allocationsV2`). **Enforcement (stopping an agent's usage) remains exclusively with Power Platform admin center (PPAC) → "Stop usage"** — this module never claims to stop anything itself.

- Full documentation: [`CREDIT_GUARDRAILS.md`](../CREDIT_GUARDRAILS.md)
- Design plan (v1 feature spec §5 — authoritative for schema, flows, cards, env vars, roles): [`docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md`](../docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md)
- Execution runbook (v2): [`docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`](../docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md)

## Folder layout

| Path | Contents |
|---|---|
| `SolutionPackage/` | Unpacked Dataverse solution source (`pac solution unpack`) — added in Stage 2 of the build plan |
| `cards/` | Canonical Adaptive Card payloads used by the flows |
| `connector/` | Custom connector definition for the Power Platform API licensing endpoints (`allocationsV2`) |
| `config/deploymentSettings.template.json` | Deployment settings template — connection references + environment variables, placeholders only |
| `deploy-validation-CreditGuardrails.yml` | Validation pipeline (pack solution, run checks) |

## Solution

- Solution name: `CreditGuardrailsForCopilotAgentKit`
- Publisher prefix: `cgk` — own publisher, deliberately **not** the kit's prefix ([CONFIRM] kit prefix on an installed kit, expected `cat_`)
- Ships as an **add-on** (own solution, own model-driven app); integrates with Agent Insights Hub consumption data when present and degrades gracefully to CSV import when absent

## Install order (summary — see CREDIT_GUARDRAILS.md for full steps)

1. Install the Copilot Agent Kit main solution (recommended — Credit Guardrails prefers Agent Insights Hub consumption data and Agent Inventory for new-agent detection).
2. Import the Credit Guardrails solution (managed for production).
3. Create connections and populate `config/deploymentSettings.template.json` values (connection references + `cgk_` environment variables). **Never commit real values or secrets.** `cgk_PPApiSecret` must be a **Key Vault-backed secret environment variable**.
4. Enable cloud flows child-first per the kit convention (Grandchild → Child → the rest):
   1. Credit Guardrails - Threshold Watcher Child
   2. Credit Guardrails - Request Intake Child
   3. Credit Guardrails - Allocation Executor Child *(gated by `cgk_ExecutorEnabled`, default off)*
   4. Credit Guardrails - Approval Router
   5. Credit Guardrails - Expiry And Digest
   6. Credit Guardrails - Consumption Sync
5. Assign security roles (Credit Guardrails Administrator / Approver / Maker).
6. Leave `cgk_ExecutorEnabled` **off** until the executor prerequisites (Entra app registration, client-credentials auth) are configured and tested — the module is safe to install read-only.

## Connection references

| Connection reference | Connector |
|---|---|
| Credit Guardrails - Dataverse | Microsoft Dataverse |
| Credit Guardrails - Teams | Microsoft Teams |
| Credit Guardrails - Approvals | Approvals |
| Credit Guardrails - Office 365 Users | Office 365 Users |
| Credit Guardrails - SharePoint | SharePoint (consumption-report CSV fallback) |
| Credit Guardrails - HTTP with Microsoft Entra ID | HTTP with Microsoft Entra ID (alternative to the custom connector) |

## Environment variables (`cgk_`, per v1 §5.6)

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `cgk_PPApiClientId` | Text | — | Entra app registration (client) ID for the allocationsV2 executor |
| `cgk_PPApiTenantId` | Text | — | Directory (tenant) ID for the executor app registration |
| `cgk_PPApiSecret` | Secret (Azure Key Vault) | — | Client secret — **Key Vault-backed; never a plain-text value; never in the repo or deployment settings** |
| `cgk_ExecutorEnabled` | Yes/No | **No** | Feature flag for the Allocation Executor Child flow — ships off so the module installs read-only |
| `cgk_DefaultAgentLimit` | Whole number | 500 | Default monthly credit limit for newly detected GitHub-harness agents |
| `cgk_AlertThresholdPct` | Whole number | 80 | Early-warning threshold (% of limit) |
| `cgk_AutoApproveMax` | Whole number | 250 | Max requested increase auto-approved (once per agent per month) |
| `cgk_StandardTierMax` | Whole number | 5000 | Max requested increase for the standard approval tier; above = escalated |
| `cgk_CreditUnitCost` | Decimal | 0.01 | Credit unit cost for currency display (PAYG $0.01 / pack $0.008) |
| `cgk_AdminTeamsTeamId` | Text | — | Teams team for admin action/onboarding cards |
| `cgk_AdminTeamsChannelId` | Text | — | Teams channel for admin action/onboarding cards |
| `cgk_ConsumptionCsvSiteUrl` | Text | — | SharePoint site hosting the PPAC consumption-report CSV drop-folder (fallback source) |
| `cgk_ConsumptionCsvLibrary` | Text | — | SharePoint library/folder for the CSV drop |

## Remaining [CONFIRM] items (resolve in Stage 2/3)

- Kit publisher prefix on an installed kit (expected `cat_`).
- Agent Insights Hub consumption table/column names on an installed kit (Consumption Sync Source A).
- Maintainers' preferred solution-source format for contributions (`SolutionPackage/src` was removed from the main solution ~7 months ago) and release-artifact placement — asked in the upstream feature-request issue.
