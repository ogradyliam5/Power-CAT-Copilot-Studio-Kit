# Credit Guardrails

**Credit Guardrails** is a Copilot Agent Kit module that gives organizations budgets, alerts, and an approval-driven top-up process for Copilot Studio agent **credit (message) consumption**.

It observes consumption, alerts owners at configurable thresholds, routes top-up requests through tiered approvals, and automates allocation changes where an API exists (Power Platform API `licensing/allocationsV2`). **Enforcement (stopping an agent's usage) remains exclusively with Power Platform admin center (PPAC) → "Stop usage"** — this module never claims to stop anything itself.

- Full documentation: [`CREDIT_GUARDRAILS.md`](../CREDIT_GUARDRAILS.md)
- Design plan (v1 feature spec §5 — authoritative for schema, flows, cards, env vars, roles): [`docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md`](../docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md) *([CONFIRM] to be committed)*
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
- Publisher prefix: `cgk` (deliberately **not** the kit's own prefix — [CONFIRM] kit prefix on the installed kit before release)

## Install order (summary — see CREDIT_GUARDRAILS.md for full steps)

1. Install the Copilot Agent Kit main solution (Credit Guardrails reads agent/consumption data collected by Agent Inventory / Agent Insights Hub).
2. Import the Credit Guardrails solution (managed for production).
3. Create connections and populate `config/deploymentSettings.template.json` values (connection references + `cgk_` environment variables). **Never commit real values or secrets.** `cgk_PPApiSecret` must be a **Key Vault-backed secret environment variable**.
4. Enable cloud flows child-first per the kit convention (Grandchild → Child → parent). See CREDIT_GUARDRAILS.md for the exact order.
5. Assign security roles (Credit Guardrails Administrator / Approver / Maker).
6. Leave `cgk_ExecutorEnabled` **off** until the allocation executor prerequisites (Entra app registration) are configured and tested.

## Connection references

| Connection reference | Connector |
|---|---|
| Credit Guardrails - Dataverse | Microsoft Dataverse |
| Credit Guardrails - Teams | Microsoft Teams |
| Credit Guardrails - Approvals | Approvals |
| Credit Guardrails - Office 365 Users | Office 365 Users |
| Credit Guardrails - SharePoint | SharePoint |
| Credit Guardrails - HTTP with Microsoft Entra ID | HTTP with Microsoft Entra ID (preauthorized) |

## Environment variables (`cgk_`)

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `cgk_ExecutorEnabled` | Yes/No | **No** | Feature flag for the Allocation Executor Child flow. Ships off. |
| `cgk_PPApiSecret` | Secret (Azure Key Vault) | — | Client secret for the Entra app registration used by the allocationsV2 executor. **Key Vault-backed; never a plain-text value.** |

> **[CONFIRM]** The complete `cgk_` environment variable list is defined in v1 plan §5.6 and must be reconciled into this table and `config/deploymentSettings.template.json` once v1 is committed to `docs/plans/`.
