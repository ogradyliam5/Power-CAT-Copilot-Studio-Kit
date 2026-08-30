# Credit Guardrails for the Copilot Agent Kit — Implementation Plan

> **Audience:** GitHub Copilot (coding agent) + the human contributor (Liam O'Grady).
> **Target repo:** `microsoft/Power-CAT-Copilot-Studio-Kit` (branded **Copilot Agent Kit**).
> **Goal:** Contribute a new kit module — **Credit Guardrails** — that gives every Copilot Studio agent a build/test credit budget with an 80% early-warning, a hard stop, and a **"request more credits with justification"** approval workflow. Fills the gap Microsoft explicitly leaves open: *"The Power Platform admin center doesn't have a GitHub Copilot harness-specific request process. Use your organization's existing access and approval process."* (MS Learn, Manage costs for agents powered by the GitHub Copilot harness).

---

## 0. How to use this document

- **With GitHub Copilot coding agent:** commit this file to your fork (suggested path: `docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md`), then open an issue per milestone and assign it to Copilot, referencing this file — or run Copilot agent mode in VS Code with this file open as the task brief. Work milestone by milestone (M0 → M7); each has acceptance criteria.
- **Important reality check:** most of this module is **Dataverse solution content** (tables, cloud flows, a model-driven app). That is authored in a **Power Platform dev environment**, then exported and checked into the repo — not hand-written as code. GitHub Copilot's jobs here are: scaffolding the repo folder + pipelines + docs, generating the Adaptive Card JSON, generating the Power Platform API call bodies and custom connector definition, writing the deployment settings/config files, and drafting the issue/PR text. The human does the in-environment authoring (or drives it with pac CLI where possible).
- Items marked **[CONFIRM]** must be verified against the live repo / an installed kit before building — do not guess them.

---

## 1. Background (why this feature)

- Copilot Studio's **GitHub Copilot harness** (GA 3 Aug 2026) bills **Copilot Credits for all work — build, test, preview, evals — regardless of M365 Copilot licensing**. Developer/trial environments start billing **1 September 2026**.
- Native controls exist but are unassembled: per-agent monthly limits with a notification threshold and **Stop usage** toggle (PPAC → Licensing → Copilot Studio → **Manage Agents**), environment credit allocations with a tenant-pool draw switch, agent statuses (*Within limit / Nearing limit / Over limit*), and a downloadable consumption report.
- **There is no request/approval loop.** Microsoft's own doc tells admins to document who approves, what justification is required, and how makers submit requests. Every org must build this themselves. The kit is the natural home for a reusable version.
- Community pain (researched Aug 2026): bill shock, "meter runs from the first test prompt", "admin centre only shows credits, not dollars", no worked pricing examples.

## 2. Why the Copilot Agent Kit is the right vehicle (verified against repo)

The kit already contains the exact architectural patterns this module needs — Credit Guardrails is a composition of proven kit patterns, which is the strongest argument to maintainers:

| Existing kit feature | Pattern we reuse |
|---|---|
| **Compliance Hub** | Threshold evaluation → auto-created case → SLA-driven review lifecycle → enforcement actions (manual review / quarantine) + Teams/Outlook notifications, intake forms, dashboards |
| **PowerShield** | Maker self-service **request wizard → admin approve/reject → automated fulfilment**, full auditability (built for DLP connector access; we apply it to credits) |
| **Agent Insights Hub** | Already syncs **credit consumption** telemetry into Dataverse (on-demand up to 365 days + scheduled daily syncs) — our primary data source |
| **Agent Inventory** | Tenant-wide agent list via the "Power Platform for Admins" connection references; the feed that lets us detect new GitHub-harness agents |
| **Setup Wizard** | Post-deploy configuration of connection references, environment variables and flow enablement — we plug into the same experience |

**Pitch one-liner for the issue:** *"Compliance Hub for credits: budget thresholds + PowerShield-style top-up requests, powered by the consumption data Agent Insights Hub already collects."*

## 3. Verified repo facts (recon completed Aug 2026)

- **Layout:** top-level component folders — `.github/`, `AgentReviewTool/`, `CopilotStudioAccelerator/` (main solution), `CopilotstudioAcceleratorResources/` (release artefacts), `PowerCAT.PackageDeployer.Package/`, `RubricRefinement/`, `agent-review-pipeline/`, `mcp-apps/`, `docs/`, `media/` — plus **feature docs as top-level UPPERCASE .md files** (e.g. `COMPLIANCE_HUB.md`, `POWER_SHIELD.md`, `AGENT_INVENTORY.md`).
- `CopilotStudioAccelerator/` contains `SolutionPackage/`, `config/`, and Azure Pipelines YAML (`deploy-validation|test|prod-CopilotStudioAccelerator.yml`). Note: `SolutionPackage/src` was **deleted** ~7 months ago — the repo no longer tracks fully unpacked solution source for the main solution. **[CONFIRM]** current expected format for contributed solution content (ask maintainers in the issue: unpacked source vs. solution zip in resources folder).
- **Releases** ship managed solutions; installation is via Microsoft Marketplace or GitHub releases + Package Deployer.
- **Flow enablement convention:** flows named `...Grandchild` are enabled first, then `...Child`, then the rest — name our flows to fit this convention.
- **Connection reference naming:** `Copilot Agent Kit - Dataverse`, `Copilot Agent Kit - Power Platform for Admins` (V2 variant exists), `Copilot Agent Kit - SharePoint`.
- **Contributing:** `CONTRIBUTING.md` = Microsoft CLA (cla.microsoft.com, CLA-bot decorates the PR) + Code of Conduct. README asks for **feature requests as issues first** (search before filing; 👍/👎 reactions for voting). `OFFICEHOURS.md` exists — Power CAT runs office hours where the proposal can be socialised.
- **Commit style:** conventional-ish prefixes observed (`feat (mcp-apps): …`, `fix: …`, `docs: …`). Maintainers already co-author with GitHub Copilot (`denise-msft and Copilot` commits) — an AI-assisted contribution is culturally normal here.
- **[CONFIRM]** the kit publisher prefix (inspect an installed kit; expected `cat_`). Strategy below assumes our own publisher for the add-on.

## 4. Product decision: ship as an **add-on solution**, not a change to the core solution

Modifying the kit's main managed solution from outside is impractical (no tracked unpacked source; managed layers). Follow the repo's own precedent of separable components (`RubricRefinement/`, `mcp-apps/`, `AgentReviewTool/`):

- New top-level folder **`CreditGuardrails/`** mirroring the `CopilotStudioAccelerator/` structure: `SolutionPackage/`, `config/` (deployment settings), and a `deploy-*.yml` pipeline.
- **Own solution + own publisher** (suggested name `CreditGuardrailsForCopilotAgentKit`, publisher prefix `cgk_`) with an explicit dependency note on the kit (optional integration with Agent Insights Hub data when present; degrade gracefully when absent).
- New top-level doc **`CREDIT_GUARDRAILS.md`** in the established doc style, README feature section, `RELEASE_NOTES.md` entry.

This keeps the PR reviewable, installable independently, and non-breaking — the shape of contribution maintainers can actually accept.

---

## 5. Feature specification

### 5.1 Personas & stories
- **Maker:** "My agent stopped mid-testing. Show me my budget, let me request +1,000 credits with a justification, and tell me when it's approved."
- **Budget owner / approver:** "Approve or reject from a Teams card with the agent's burn history in front of me. Small top-ups shouldn't need me at all."
- **Admin (PPAC):** "Every GitHub-harness agent gets a default budget. I get one action card when a manual PPAC change is needed, with a deep link."
- **Finance/CoE:** "Credits translated to currency, forecast to month end, full audit trail of who asked, who approved, what it cost."

### 5.2 Dataverse schema (all tables prefixed `cgk_`, user-owned unless noted)

**`cgk_agentbudget`** — one row per governed agent
| Column | Type | Notes |
|---|---|---|
| cgk_name | Text | Agent display name |
| cgk_agentid | Text | Copilot Studio agent/bot id |
| cgk_environmentid / cgk_environmentname | Text | From inventory |
| cgk_harness | Choice | GitHubCopilot / Standard / CopilotChat (derive per inventory guidance: `isCLIAgent`, `model`, `createdIn` — the Harness column is UI-only today) |
| cgk_monthlylimit | Whole number | Mirrors the PPAC agent limit |
| cgk_alertthresholdpct | Whole number | Default 80 |
| cgk_stopusageenabled | Yes/No | Mirrors PPAC toggle |
| cgk_mtdcredits | Decimal | Latest month-to-date consumption |
| cgk_projectedmonthend | Decimal | Computed: mtd / day-of-month × days-in-month |
| cgk_status | Choice | WithinLimit / NearingLimit / OverLimit / Stopped / Unmonitored |
| cgk_owner | Lookup (systemuser) | Accountable maker/owner |
| cgk_costcentre | Text | Optional finance tag |

**`cgk_creditsnapshot`** — time series, one row per agent per sync
| Column | Type | Notes |
|---|---|---|
| cgk_agentbudget | Lookup | Parent |
| cgk_snapshotdate | Date | |
| cgk_mtdcredits | Decimal | |
| cgk_source | Choice | InsightsHub / CsvImport / PowerPlatformApi |
| cgk_isbilled | Yes/No | Supports the pre-Sept-2026 "Non-billed Copilot Credits" directional view |

**`cgk_creditrequest`** — the core ask
| Column | Type | Notes |
|---|---|---|
| cgk_requestnumber | Autonumber | CR-{SEQNUM:5} |
| cgk_agentbudget | Lookup | |
| cgk_requester | Lookup (systemuser) | |
| cgk_scope | Choice | AgentLimit / EnvironmentAllocation |
| cgk_currentlimit | Whole number | Snapshot at request time |
| cgk_requestedincrease | Whole number | |
| cgk_justification | Multiline text | **Required** |
| cgk_businessimpact | Choice | BlockedBuild / BlockedTest / ProductionRisk / Other |
| cgk_duration | Choice | ThisMonthOnly / Permanent |
| cgk_tier | Choice | AutoApprove / Standard / Escalated (computed by flow from policy) |
| cgk_status | Choice | Submitted / AutoApproved / PendingApproval / Approved / Rejected / Applied / Expired |
| cgk_approver, cgk_decisiondate, cgk_decisioncomment | | Audit |
| cgk_appliedon, cgk_appliedby, cgk_applicationmethod | | Audit (Api / ManualPpac) |
| cgk_expirydate | Date | For ThisMonthOnly raises |

**`cgk_budgetpolicy`** — single config row (org defaults)
Default limit for new GitHub-harness agents (suggested 500), alert threshold (80), auto-approve max (250, once/agent/month), standard-tier max (5,000), credit unit cost for currency display (PAYG $0.01 / pack $0.008 — env-var overridable), approval SLA hours (48).

**`cgk_budgetowner`** — approver routing: environment id → owner (systemuser) → escalation group / Teams channel id.

### 5.3 Cloud flows (names follow the kit's Grandchild/Child enablement convention)

1. **`Credit Guardrails - Consumption Sync`** *(scheduled, hourly or daily)*
   - **Source A (preferred):** read credit-consumption rows Agent Insights Hub already syncs into Dataverse **[CONFIRM table/column names from an installed kit]**.
   - **Source B (fallback, always shipped):** import the PPAC **downloadable consumption report** (CSV) from a configured SharePoint library drop-folder (env var) — parse, upsert snapshots. This keeps the module working for orgs without Insights Hub configured.
   - **Source C (future adapter):** consumption API, when/if Microsoft ships one. Design the flow as a switch on `cgk_source` so adapters are additive.
   - Also detects **new GitHub-harness agents with no `cgk_agentbudget` row** (via Agent Inventory data) → creates the row with policy defaults, status `Unmonitored`, and posts the admin onboarding card (set the PPAC limit + Stop usage, deep link included).
   - Updates `cgk_mtdcredits`, `cgk_projectedmonthend`, `cgk_status` on every budget row.

2. **`Credit Guardrails - Threshold Watcher Child`** *(triggered on budget row update)*
   - Crossed alert threshold (default 80%) → **Teams Adaptive Card to owner**: MTD credits, limit, % used, £/$ equivalent, projected month-end, days remaining; buttons **Request top-up** / **Acknowledge**.
   - Reached 100% → the platform's **Stop usage** does the actual stopping (the flow never claims to be the enforcement point); flow marks status `Stopped`, notifies owner + budget owner, opens a card that leads to a pre-filled request.

3. **`Credit Guardrails - Request Intake Child`** *(card submit / MDA form)*
   - Validates, snapshots current limit + MTD, computes `cgk_tier` from `cgk_budgetpolicy`, sets status.

4. **`Credit Guardrails - Approval Router`**
   - **AutoApprove tier:** approve instantly, log, proceed to executor.
   - **Standard tier:** Power Automate **Approvals** to the `cgk_budgetowner` for the environment; fallback = requester's manager (Office 365 Users connector).
   - **Escalated tier:** Approvals to the CoE/finance group with burn-history summary attached to the approval card.
   - 48h SLA reminder; full decision audit on the request row.

5. **`Credit Guardrails - Allocation Executor Child`**
   - **Scope = EnvironmentAllocation → fully automated:** `PUT https://api.powerplatform.com/licensing/allocationsV2?api-version=2024-10-01`, entitlement **`MCSMessages`**, body per Microsoft's programmability tutorial (quantity = current allocation + approved increase; respect the `TenantPool` enforcement rule; handle `TenantPoolLockedByPolicy` by routing to the manual path with an explanatory card). Auth: Entra app registration (client credentials); client id/tenant id as env vars, **secret as a Dataverse secret environment variable backed by Azure Key Vault**. Never store secrets in the repo or deployment settings.
   - **Scope = AgentLimit → admin-assisted (no public API today; do NOT fabricate one):** post an action card to the admin Teams channel with the exact new limit and a deep link to PPAC → Licensing → Copilot Studio → Manage Agents; **Mark applied** button stamps `cgk_appliedon/by`, method `ManualPpac`. Architect as a strategy switch so the day Microsoft ships an agent-limit API, only this branch changes.
   - Notify requester on completion either way.

6. **`Credit Guardrails - Expiry And Digest`** *(scheduled, daily + month-start)*
   - Expire `ThisMonthOnly` raises (action card to re-lower in PPAC where manual), monthly digest to CoE: top consumers, repeat requesters, agents `Stopped`, approval SLA stats.

### 5.4 App surface
- Own **model-driven app "Credit Guardrails"** (avoids touching the kit's managed app): areas *Budgets* (views by status, forms with snapshot subgrid + request history), *Requests* (My requests / Pending my approval / All), *Configuration* (policy, budget owners).
- Dataverse-native **charts/dashboard**: credits by agent, burn trend, requests by status. (A Power BI credits→currency report is a stretch goal — see M7.)
- Optional custom page “Request top-up” wizard mirroring PowerShield’s guided-wizard UX.

### 5.5 Adaptive Cards (JSON files in `CreditGuardrails/cards/`, referenced by flows)
`threshold-warning.json`, `request-form.json`, `approval-request.json`, `decision-notification.json`, `admin-action-ppac.json`, `admin-onboard-agent.json`. Generate against the current Adaptive Cards schema used elsewhere in the kit (see `ADAPTIVE_CARDS_GALLERY.md` for house style).

### 5.6 Environment variables & connection references
- Env vars (`cgk_` prefix): `PPApiClientId`, `PPApiTenantId`, `PPApiSecret` (secret/Key Vault), `DefaultAgentLimit`, `AlertThresholdPct`, `AutoApproveMax`, `StandardTierMax`, `CreditUnitCost`, `AdminTeamsTeamId`, `AdminTeamsChannelId`, `ConsumptionCsvSiteUrl`, `ConsumptionCsvLibrary`.
- Connection references (kit naming style): `Credit Guardrails - Dataverse`, `- Teams`, `- Approvals`, `- Office 365 Users`, `- SharePoint` (CSV fallback), `- HTTP with Microsoft Entra ID` **or** a small **custom connector** for the Power Platform API licensing endpoints (preferred: typed actions `GetAvailability`, `PutAllocation`). All wired into deployment settings in `CreditGuardrails/config/`.

### 5.7 Security roles
`Credit Guardrails Administrator` (full), `Credit Guardrails Approver` (read budgets/snapshots, write decisions), `Credit Guardrails Maker` (read own budgets, create requests). Document in the kit's `SECURITY_ROLES.md` style.

### 5.8 Explicit non-goals (state in the PR)
- Not an enforcement engine — **PPAC Stop usage is the only hard stop**; this module observes, alerts, routes approvals, and automates what has an API.
- No per-user cost attribution (billing is agent/environment level by design).
- No scraping of undocumented PPAC endpoints.

---

## 6. Milestones for GitHub Copilot (each = one issue in the fork)

- **M0 — Recon & scaffold:** resolve every **[CONFIRM]**; scaffold `CreditGuardrails/` folder, `CREDIT_GUARDRAILS.md` skeleton, pipeline YAML copied/adapted from `CopilotStudioAccelerator` pattern. *Accept: folder builds nothing but structure matches repo conventions.*
- **M1 — Upstream issue:** draft + file the feature-request issue (template in §7); bring to Power CAT office hours. *Accept: issue filed with design summary + screenshots of this plan's architecture.*
- **M2 — Schema:** author tables in dev env (human/pac CLI); Copilot generates the data dictionary + sample data script. *Accept: solution exports cleanly with tables + roles.*
- **M3 — Flows:** build the six flows; Copilot generates the HTTP bodies (allocationsV2), expressions, and card payloads. *Accept: end-to-end demo on a test agent with a fake CSV: sync → 80% card → request → auto-approve → executor (manual path).*
- **M4 — API executor:** custom connector + client-credentials auth + `TenantPoolLockedByPolicy` handling. *Accept: environment allocation raised by an approved request in a demo tenant.*
- **M5 — App + cards polish:** model-driven app, views, dashboard, all six cards. *Accept: maker/approver/admin walkthrough recorded (gif/mp4 for the PR).*
- **M6 — Docs & config:** `CREDIT_GUARDRAILS.md` full doc (setup, connection refs, env vars, flow enablement order, limitations), README section, `RELEASE_NOTES.md` entry, deployment settings. *Accept: fresh-environment install from the exported solution using only the doc.*
- **M7 — Stretch:** Power BI credits→currency report; Insights Hub adapter if table names confirmed; Compliance Hub case integration (over-budget → compliance case).

**Guardrails for the coding agent:** never invent API endpoints or table names — every integration point is either cited above or marked [CONFIRM]; no secrets in the repo; feature-flag the executor (env var `ExecutorEnabled` default off) so the module is safe to install read-only; keep all copy en-GB in docs authored for this PR? **No** — match the repo's en-US docs convention.

---

## 7. The PR playbook

1. **Prep:** GitHub account ready to sign the **Microsoft CLA** (cla.microsoft.com — the CLA-bot prompts on your first PR; one-time across Microsoft repos).
2. **Issue first (required etiquette per README):** search existing issues; file *"Feature request: Credit Guardrails — agent credit budgets + top-up approval workflow"*. Body: problem (1 Sept 2026 dev/trial billing; no native request process — quote the MS Learn line), proposal (§5 summary + the Compliance Hub × PowerShield pitch), what you'll contribute (add-on folder, docs, demo), and **questions for maintainers**: (a) preferred solution-source format for contributions given `SolutionPackage/src` was removed, (b) add-on solution vs. core integration, (c) interest in Insights Hub adapter, (d) release-artefact placement. Ask for a slot at **office hours** (`OFFICEHOURS.md`).
3. **Fork & branch:** `feat/credit-guardrails`. Keep this plan at `docs/plans/` in the fork; assign milestone issues to GitHub Copilot coding agent referencing it.
4. **Build** per milestones; export managed + unmanaged solutions; place per maintainer guidance from step 2.
5. **Commits:** conventional style seen in-repo — `feat (credit-guardrails): add budget tables and consumption sync`, `docs: add CREDIT_GUARDRAILS.md`. Co-authorship with Copilot is accepted practice in this repo.
6. **PR:** title `feat: Credit Guardrails — agent credit budgets and top-up approvals`. Body: link the issue; summary; screenshots + demo gif; test evidence (M3/M4 acceptance runs); limitations (§5.8); docs added; checklist (CLA signed, Code of Conduct, no secrets, install tested from clean environment).
7. **Review reality:** Power CAT may prefer to adopt it into their backlog, co-build, or request restructuring — all are wins. The issue + spec + working demo is the currency; even if the PR lands differently than filed, the feature ships and the credit is yours.

---

## 8. Source references (for the PR/issue citations)

- MS Learn: *Manage costs for agents powered by the GitHub Copilot harness* (agent limits, Stop usage, no native request process, 1 Sept 2026 date)
- MS Learn: *Overview of billing for agents powered by the GitHub Copilot harness* (bills from build; credits cover LLM tokens, tools, harness)
- MS Learn: *Tutorial — Manage Copilot Credits allocations programmatically* (`licensing/allocationsV2`, `MCSMessages`, `TenantPool`, `TenantPoolLockedByPolicy`, api-version 2024-10-01, PowerShell/C#/Python samples)
- MS Learn: *Power Platform inventory sample queries* (count/list agents by harness; harness derived from `isCLIAgent`/`model`/`createdIn`)
- MS Learn: *Manage Copilot Credits and capacity for Copilot Studio* (Manage Agents statuses, turn off agent, allocation UX)
- Repo: `README.md`, `CONTRIBUTING.md`, `COMPLIANCE_HUB.md`, `POWER_SHIELD.md`, `AGENT_INSIGHTS_HUB.md`, `AGENT_INVENTORY.md`, `SETUP_WIZARD.md`, `OFFICEHOURS.md`, `CopilotStudioAccelerator/` structure

*Plan authored 30 Aug 2026. Repo facts verified against `main` on that date; re-verify [CONFIRM] items before building — this repo moves fast (950+ commits).*
