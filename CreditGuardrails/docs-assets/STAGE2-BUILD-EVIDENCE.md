# Credit Guardrails — Stage 2 build evidence

Stage 2 (Power Platform build + export) was executed against the developer environment
**Liams Developer Environment** (`https://liamogradydev.crm.dynamics.com/`) using Microsoft's
official Power Platform Skills (`model-apps` / `app-builder` for schema, app, roles; the
`power-automate` FlowAgent for cloud flows) and `pac` for export/unpack.

## Solution

- Solution: `CreditGuardrailsForCopilotAgentKit` (unmanaged in dev), auto-created publisher
  prefix **`cgk`** (own publisher — deliberately not the kit's).
- **Kit publisher prefix [CONFIRM] resolved:** the Copilot Agent Kit (`CopilotStudioAccelerator`)
  is installed; its publisher is `PowerCat`, prefix **`cat`**. Our add-on keeps `cgk`.

## Build result (app-builder `--apply --verify`)

`build complete — 84 created, 0 skipped, 0 failed` · `verify PASS (89/89 present)`

| Component | Result |
|---|---|
| Tables | 5 — `cgk_agentbudget`, `cgk_creditsnapshot`, `cgk_creditrequest` (autonumber `CR-{SEQNUM:5}`), `cgk_budgetpolicy`, `cgk_budgetowner` |
| Relationships | 6 (2 parent 1:N + 4 systemuser lookups: owner, requester, approver, budget-owner) |
| Views | 12 (budgets by status Within/Nearing/Over/Stopped/Unmonitored; My Requests / Pending / All) |
| Charts | 3 (Budgets by Status, Budgets by Harness, Requests by Status) |
| Forms | 5 (Agent Budget with Credit Snapshot subgrid + Request History; Credit Request audit; others) |
| Model-driven app | "Credit Guardrails" — areas Budgets / Requests / Configuration |
| Security roles | 3 — Administrator (full), Approver (read budgets/snapshots, write decisions), Maker (read own, create requests) |
| Environment variables | 13 `cgk_` — `cgk_PPApiSecret` **Secret type**, `cgk_ExecutorEnabled` default **No** |
| Connection references | 6 — "Credit Guardrails - Dataverse/Teams/Approvals/Office 365 Users/SharePoint/HTTP with Microsoft Entra ID" (added as solution components) |
| Cloud flows | 6 — Consumption Sync, Threshold Watcher Child, Request Intake Child, Approval Router, Allocation Executor Child, Expiry And Digest (all Stopped) |

## Smoke-test data path (v1 M3 acceptance) — seeded and verified

| Item | State |
|---|---|
| `cgk_budgetpolicy` "Default Policy" | default=500, alert=80, auto-approve=250, standard=5000, SLA=48h |
| `cgk_agentbudget` "Contoso HR Assistant" | limit=500, **MTD=410 (82%) -> status NearingLimit** — the 80% early-warning scenario |
| `cgk_agentbudget` "Fabrikam Support Bot" | limit=1000, MTD=250 -> WithinLimit |
| `cgk_creditsnapshot` | 3 rows (burn history for the demo budgets) |

The seeded `NearingLimit` budget at 82% is the exact input the Threshold Watcher acts on
(80% early-warning card -> Request top-up -> auto-approve <=250 -> executor manual path).

## Guardrails honoured

- No secrets in the repo or deployment settings; `cgk_PPApiSecret` is a Secret-type env var
  (Key Vault reference set at deploy time via `deploymentSettings`, never committed).
- Executor ships **off** (`cgk_ExecutorEnabled` = No) — the module installs read-only.
- PPAC **Stop usage** is the only enforcement point; no flow claims to stop an agent, and the
  AgentLimit scope is always the manual `ManualPpac` path (no API invented).
- Source contains only `CreditGuardrails/**` + config; no agent-infrastructure files.

## Remaining for the live end-to-end run (Stage 3)

The six flows are built, in the solution, and Stopped. A full live sync->card->request->approve->
executor run is deferred to Stage 3 because it requires:

1. **`#M4-CONN`** — rebind the six flow definitions from the environment connection references
   they currently bind to, onto the solution's `cgk_` connection references, and finalize the
   Allocation Executor's `allocationsV2` calls (custom connector / HTTP-with-Entra, client
   credentials). The Flow save API would not re-map the Teams connection reference headlessly.
2. **`#M5-CARDS`** — wire the full canonical Adaptive Card payloads from `CreditGuardrails/cards/`
   into the Teams post actions (the Threshold Watcher and Allocation Executor currently carry
   static placeholder cards; the dynamic `concat` card and a boolean Switch case were replaced
   to keep the flows saveable). Populate `cgk_AdminTeamsTeamId` / `cgk_AdminTeamsChannelId`.
3. Enable the flows child-first per the install order once bindings and Teams IDs are set.
