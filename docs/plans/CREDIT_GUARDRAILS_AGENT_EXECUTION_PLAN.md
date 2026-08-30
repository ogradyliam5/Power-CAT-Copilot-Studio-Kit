# Credit Guardrails — Agent Execution Plan

> **Supersedes the "how to build" sections of** `CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md` (v1) — the v1 **feature spec (§5) stays authoritative** for schema, flows, cards, env vars and security roles. This v2 is the execution runbook.
> **Fork:** `ogradyliam5/Power-CAT-Copilot-Studio-Kit` → upstream `microsoft/Power-CAT-Copilot-Studio-Kit`.
> **Operating model — a three-stage relay:**
> 1. **Stage 1 — Liam's agent + GitHub MCP server** (remote API, no local shell): all repo scaffolding, docs, cards, config, issues, draft PRs on the fork.
> 2. **Stage 2 — Power Platform build via Microsoft's official Power Platform Skills** (`aka.ms/ppskills`), run locally in GitHub Copilot CLI or Claude Code against Liam's developer environment: tables, model-driven app, security roles via **`model-apps` `/app-builder`**; all six cloud flows via the **`power-automate` plugin (FlowAgent MCP server)**; export + unpack with **pac CLI**.
> 3. **Stage 3 — GitHub Copilot coding agent** (cloud): everything that needs commands/CI — validation, packing round-trips, pipeline, doc polish, review-feedback fixes — then the upstream PR.
>
> **Standing instruction to every agent in this relay:** *use Microsoft's Power Platform Skills wherever a task touches Power Platform components — especially building flows (power-automate plugin / FlowAgent MCP) and app components (model-apps `/app-builder`). Do not hand-author Dataverse solution XML when a skill can build the real component.* Follow Microsoft guidance throughout (ALM source control via pac, CLA + issue-first contribution, MCP security, no secrets in repos).

---

## Verified toolchain (recon 30 Aug 2026 — all real, all current)

| Tool | What it gives us | Source |
|---|---|---|
| **GitHub MCP Server** (official, `github/github-mcp-server`) | Remote server (`https://api.githubcopilot.com/mcp/`); toolsets incl. `repos` (create branch, get/create/update files, push multiple files in one commit), `issues`, `pull_requests`, `actions` | github.com/github/github-mcp-server; docs.github.com toolsets reference |
| **Power Platform Skills marketplace** (official, `microsoft/power-platform-skills`) | Claude Code / GitHub Copilot CLI plugins: **`model-apps`** (`/app-builder` builds tables, relationships, forms, views, charts, security roles, app + sitemap from natural language; deploys via pac CLI + headless cds-maker-sdk), **`power-automate`** (build/edit/run/debug cloud flows via **FlowAgent MCP server**; Node 18+, `az login`), plus canvas-apps, code-apps, power-pages. Installer also installs pac CLI and enables auto-update | github.com/microsoft/power-platform-skills (aka.ms/ppskills) |
| **Copilot coding agent config** | `.github/workflows/copilot-setup-steps.yml` (preinstall tools in the agent's cloud environment; job must be named `copilot-setup-steps`; lives on the **default branch**), repo-level **MCP server configuration** for the coding agent, custom agent profiles, AGENTS.md/copilot-instructions support | docs.github.com: "Configure MCP servers for your repository", "Custom agents configuration"; github.blog onboarding guide |
| **Microsoft Learn Docs MCP server** | `https://learn.microsoft.com/api/mcp` — lets any stage consult official docs live (billing rates, allocationsV2 API) | learn.microsoft.com |

Liam's existing FlowStudio MCP pattern remains a **permitted alternative** for Stage 2 flow work, but the default is the official `power-automate` plugin — this contribution must showcase Microsoft's own guidance end to end.

---

## Stage 0 — One-time prerequisites (human, ~30 min)

1. **PAT for the GitHub MCP server:** fine-grained, scoped to `ogradyliam5/Power-CAT-Copilot-Studio-Kit` only. Permissions: Contents R/W, Issues R/W, Pull requests R/W, Workflows R/W (needed to push `copilot-setup-steps.yml`). For the one upstream action (filing the feature-request issue on the Microsoft repo), public-repo issue creation is covered by the same account.
2. **Copilot subscription with coding agent enabled** on the fork (Pro/Pro+/Business).
3. **Power Platform developer environment** (Liam already has one) + entitlement to create solutions; the Entra app registration for the allocationsV2 executor (from v1 plan §5.3.5) can wait until Stage 2 testing.
4. **Install Power Platform Skills locally:** `curl -fsSL https://raw.githubusercontent.com/microsoft/power-platform-skills/main/scripts/install.js | node` (installs pac CLI, registers the marketplace, installs plugins, enables auto-update). Or manually inside a Copilot CLI / Claude Code session: `/plugin marketplace add microsoft/power-platform-skills` then `/plugin install model-apps@power-platform-skills` and `/plugin install power-automate@power-platform-skills`.
5. **Reduce approval friction safely** (per the marketplace README): `copilot --allow-tool 'write' --allow-tool 'shell(pac *)' --allow-tool 'shell(npm run *)'` — do **not** use allow-all outside a sandbox. Optional CI hygiene: set `POWER_PLATFORM_SKILLS_TELEMETRY_<PLUGIN>_OPTOUT` env vars.

### Branch strategy (critical for a clean upstream PR)
- **`main` (fork default):** stays synced with upstream **plus** fork-only agent infrastructure: `.github/workflows/copilot-setup-steps.yml`, optional `.github/copilot-instructions.md`, coding-agent MCP config (set via repo settings). **These files must never reach the upstream PR.**
- **`feat/credit-guardrails`:** created from the **upstream-sync commit SHA** (before any agent-infra commits). Contains **only** contribution files. Before the upstream PR, Stage 3 runs a final diff audit: the changeset must contain only `CreditGuardrails/**`, `CREDIT_GUARDRAILS.md`, `docs/plans/**`, and the `README.md`/`RELEASE_NOTES.md` edits.
- Coding-agent issues must state: *base branch = `feat/credit-guardrails`* so its PRs merge there, not to main.

---

## Stage 1 — Liam's agent + GitHub MCP server (everything file-shaped, remote)

Execute in order. Each task names the MCP capability; batch multi-file work into **one commit per task** using the multi-file push tool. Conventional commit prefixes as seen in both Microsoft repos (`feat (credit-guardrails): …`, `docs: …`, `ci: …`).

**T1 — Branches.** Sync fork `main` with upstream; record upstream HEAD SHA; create `feat/credit-guardrails` from that SHA. *(repos: create branch)*

**T2 — Plans into the repo.** Push both plan files to `docs/plans/` on the feature branch: `CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md` (v1) + this file. Commit: `docs: add Credit Guardrails design and execution plans`.

**T3 — Component scaffold.** Push to the feature branch:
- `CreditGuardrails/README.md` — component overview, install order, links to v1 §5.
- `CreditGuardrails/SolutionPackage/.gitkeep` — filled by Stage 2.
- `CreditGuardrails/config/deploymentSettings.template.json` — every connection reference (`Credit Guardrails - Dataverse | Teams | Approvals | Office 365 Users | SharePoint | HTTP with Microsoft Entra ID`) and every `cgk_` environment variable from v1 §5.6, placeholder values only. **No secrets — ever.** `PPApiSecret` documented as Key-Vault-backed secret env var.
- `CreditGuardrails/deploy-validation-CreditGuardrails.yml` — pipeline adapted from `CopilotStudioAccelerator/deploy-*.yml` pattern (pack solution, run checks).
Commit: `feat (credit-guardrails): scaffold component folder, config and pipeline`.

**T4 — Adaptive Cards.** Author all six card payloads from v1 §5.5 into `CreditGuardrails/cards/`: `threshold-warning.json`, `request-form.json`, `approval-request.json`, `decision-notification.json`, `admin-action-ppac.json`, `admin-onboard-agent.json`. Match the house style in `ADAPTIVE_CARDS_GALLERY.md`; include the PPAC deep link (`https://admin.powerplatform.microsoft.com` → Licensing → Copilot Studio → Manage Agents) in the two admin cards. Commit: `feat (credit-guardrails): add adaptive card payloads`.

**T5 — Custom connector definition.** Author `CreditGuardrails/connector/` — `apiDefinition.swagger.json` + `apiProperties.json` for the Power Platform API licensing endpoints only: `GET /licensing/allocationsV2/availability` and `PUT /licensing/allocationsV2` (api-version `2024-10-01`, entitlement `MCSMessages`, host `api.powerplatform.com`, OAuth 2.0 / Entra). Source of truth: Microsoft's programmability tutorial (verify live via the Learn Docs MCP server). Commit: `feat (credit-guardrails): add Power Platform API custom connector definition`.

**T6 — Docs.** Full `CREDIT_GUARDRAILS.md` at repo root (kit house style: overview, prerequisites, setup incl. connection refs + env vars + flow enablement order using the kit's Grandchild→Child convention, usage walkthroughs per persona, limitations from v1 §5.8). Append feature blurb to `README.md` and entry to `RELEASE_NOTES.md`. Commit: `docs: add Credit Guardrails documentation`.

**T7 — Fork-only agent infrastructure → `main` (NOT the feature branch).**
- `.github/workflows/copilot-setup-steps.yml` (pac CLI via dotnet tool, Node 20).
- Coding-agent MCP configuration (repo settings → Copilot → coding agent): add the **Microsoft Learn Docs MCP server** (`https://learn.microsoft.com/api/mcp`, no auth) so Stage 3 can consult billing/API docs live.
- Optional `.github/copilot-instructions.md` (fork main only): the standing instruction block from the top of this file.
Commit to `main`: `ci: add Copilot coding agent environment setup (fork-only)`.

**T8 — Work items.** Create issues on the fork *(issues: create)*, each self-contained (coding agent receives the issue text as its prompt — paste the relevant v1/v2 sections in, don't just link):
- `#M3-VAL` Validate solution package round-trip (Stage 3, assign to Copilot later)
- `#M4-CONN` Wire custom connector into executor flow + TenantPoolLockedByPolicy handling (Stage 2/3 shared)
- `#M5-CARDS` Card ↔ flow payload consistency check (Stage 3)
- `#M6-DOCS` Docs completeness pass against install-from-clean test (Stage 3)
- `#PR-AUDIT` Final diff audit + upstream PR preparation (Stage 3)
Label all `credit-guardrails`; every body states **base branch: `feat/credit-guardrails`**.

**T9 — Upstream feature-request issue.** Draft per v1 §7.2 (problem, proposal, Compliance Hub × PowerShield pitch, the four maintainer questions, office-hours ask). **Gate: Liam reviews and explicitly approves the text**, then the agent files it on `microsoft/Power-CAT-Copilot-Studio-Kit` *(issues: create)* and pins the returned URL into `#PR-AUDIT`.

**T10 — Draft tracking PR on the fork** (`feat/credit-guardrails` → fork `main`, marked **draft**, title `feat: Credit Guardrails — tracking PR (do not merge)`) so every Stage 2/3 commit is visible in one review surface. The real upstream PR comes last. *(pull_requests: create)*

**Stage 1 exit criteria:** feature branch contains plans, scaffold, cards, connector, docs; fork main carries agent infra; issues + upstream issue filed; draft tracking PR open. **No Dataverse solution source yet.**

---

## Stage 2 — Power Platform build via official Skills (local agent session, Liam's dev environment)

Run in GitHub Copilot CLI or Claude Code with the marketplace plugins installed, signed into the dev environment (`pac auth create`, `az login` for FlowAgent). **This stage uses skills — not hand-written XML.**

**P1 — Solution shell.** `pac solution init --publisher-name CreditGuardrails --publisher-prefix cgk` → create solution `CreditGuardrailsForCopilotAgentKit` in the dev environment (unmanaged for dev). Confirm the kit's own publisher prefix on the installed kit and record it in the PR notes ([CONFIRM] from v1 — do not reuse the kit's prefix; `cgk_` is ours).

**P2 — Tables, roles, app: `model-apps` `/app-builder`.** One intent prompt, then iterate:
> *Build a model-driven app called "Credit Guardrails" in solution CreditGuardrailsForCopilotAgentKit, prefix cgk. Tables: Agent Budget, Credit Snapshot, Credit Request, Budget Policy, Budget Owner — columns, types, choices and relationships exactly as specified in docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md §5.2 (paste the five schema tables into the prompt). Forms: Agent Budget main form with Credit Snapshot subgrid and Credit Request related view; Credit Request main form with audit section. Views: budgets by status (Within/Nearing/Over/Stopped/Unmonitored), My Requests, Pending My Approval, All Requests. Charts: credits by agent, requests by status. Security roles: Credit Guardrails Administrator (full), Approver (read budgets/snapshots, write request decisions), Maker (read own budgets, create requests). App sitemap areas: Budgets, Requests, Configuration.*
Validate output in the maker portal; iterate with `/app-builder` rather than manual edits so the skill remains the system of record.

**P3 — Flows: `power-automate` plugin (FlowAgent MCP).** Build the six flows from v1 §5.3, one prompt each, inside the solution context; kit naming convention (`…Child` where triggered by another flow). Order: 1 Consumption Sync (scheduled; Insights-Hub adapter [CONFIRM table names on installed kit] + CSV fallback; new-agent detection + onboarding card) → 2 Threshold Watcher Child (80% card, 100% confirm-stop; **enforcement stays with PPAC Stop usage — the flow never claims to stop anything**) → 3 Request Intake Child → 4 Approval Router (auto/standard/escalated tiers per Budget Policy; Approvals connector; manager fallback via Office 365 Users) → 5 Allocation Executor Child (custom connector from T5 for EnvironmentAllocation scope; `TenantPoolLockedByPolicy` → manual path; AgentLimit scope → `admin-action-ppac.json` card, method ManualPpac) → 6 Expiry And Digest. Use the plugin's run/debug loop on each flow against a test agent budget row before moving on. FlowStudio MCP may substitute here if preferred, but the PR narrative cites the official plugin.

**P4 — Wire cards + env vars.** Point flow card actions at the JSON payloads from T4 (paste payloads into the Teams actions; keep `CreditGuardrails/cards/` as the canonical source). Create all `cgk_` environment variables incl. the Key-Vault-backed `PPApiSecret`; executor behind `ExecutorEnabled` default **off**.

**P5 — Export + source control (pac, per Microsoft ALM guidance).** `pac solution sync`/`export` (both managed + unmanaged) → `pac solution unpack` into `CreditGuardrails/SolutionPackage/src` → commit to `feat/credit-guardrails` (local git push, or hand the tree to the Stage-1 agent to push via MCP). Commit: `feat (credit-guardrails): add solution source (tables, app, flows, roles)`. Managed zip goes to the release location the maintainers name in the T9 issue answers — not scattered through the repo.

**P6 — End-to-end demo evidence.** Scripted walkthrough on a test GitHub-harness agent: sync → 80% card → request → auto-approve tier → executor (manual path) → applied + audit row. Screen-record; commit gif/mp4 to `media/` on the feature branch for the PR body.

**Stage 2 exit criteria:** solution source in repo; all six flows tested in dev; demo evidence captured.

---

## Stage 3 — GitHub Copilot coding agent (cloud finish)

Assign the T8 issues to Copilot on the fork one at a time; its environment comes from T7 (pac CLI preinstalled; Learn Docs MCP available).

- `#M3-VAL`: `pac solution pack`/`unpack` round-trip on `SolutionPackage/src` (offline-safe); JSON/YAML lint on cards, config, pipeline; Adaptive Card schema validation; report drift. **Honest boundary:** `pac solution check` (Solution Checker) needs tenant auth — the cloud agent must NOT receive tenant credentials; Liam runs it locally in Stage 2/P5 and commits the report instead.
- `#M4-CONN`: verify connector definition ↔ executor flow parameter alignment; error-path handling incl. `TenantPoolLockedByPolicy`.
- `#M5-CARDS`: card payload ↔ flow schema consistency; deep links; en-US copy per repo convention.
- `#M6-DOCS`: docs pass — can a stranger install from `CREDIT_GUARDRAILS.md` alone? Fix gaps; check links; RELEASE_NOTES formatting.
- `#PR-AUDIT`: final diff audit (contribution files only — agent-infra must be absent), CLA reminder, then prepare the **upstream PR** `ogradyliam5:feat/credit-guardrails` → `microsoft:main`: title `feat: Credit Guardrails — agent credit budgets and top-up approvals`; body links the upstream issue (T9), summary, demo media, test evidence, limitations (v1 §5.8), checklist (CLA, Code of Conduct, no secrets, clean-environment install tested). **Liam presses the button on the upstream PR** — the agent prepares everything but the human submits, per contribution etiquette.
- After maintainer review: feed each review comment back to the coding agent as a follow-up on the relevant issue; Power Platform component changes route back through **Stage 2 skills**, never hand-edited XML.

---

## Microsoft-guidance compliance map

| Guidance | Where honoured |
|---|---|
| Power Platform ALM: source-controlled unpacked solutions, pac CLI, managed for release | P5, pipeline in T3 |
| Build Power Platform components with official skills/MCP (aka.ms/ppskills) | P2 (model-apps `/app-builder`), P3 (power-automate FlowAgent MCP) — the standing instruction |
| Kit repo conventions: issue-first, CLA bot, doc style, flow enablement order, commit style | T6, T8, T9, Stage 3 PR |
| MCP security: official servers only, least-privilege fine-grained PAT, no tenant creds to cloud agents, human review of agent commits | Stage 0, T7, #M3-VAL boundary, T9/PR human gates |
| Billing/API facts from official docs only (allocationsV2, MCSMessages, Stop usage, 1 Sep 2026) | T5, P3.5, Learn Docs MCP in T7 |
| No secrets in repo; Key-Vault-backed secret env vars; executor feature-flagged off | T3, P4 |

## Guardrails for every agent in the relay
1. Never invent API endpoints, table names, or PPAC capabilities — v1 citations or `[CONFIRM]` markers only.
2. PPAC **Stop usage** is the sole enforcement point; this module observes, alerts, routes, automates-what-has-an-API.
3. Power Platform components are built and modified through skills (model-apps, power-automate) — no hand-authored customizations.xml surgery.
4. Human gates: T9 upstream issue text, the upstream PR submission, any credential-touching step.
5. Keep the feature branch free of agent infrastructure; audit the diff before the upstream PR.

*v2 authored 30 Aug 2026. Toolchain facts verified same day against github/github-mcp-server, microsoft/power-platform-skills, GitHub Docs, and Microsoft Learn.*

> **[CONFIRM — Stage 1 note, 30 Aug 2026]** `CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md` (v1) was not available to the Stage 1 agent session and still needs to be committed to `docs/plans/`. All v1 §5 references in Stage 1 artifacts (schema details, env var list, card payload fields, limitations) were authored from this v2 runbook and are marked `[CONFIRM]` where v1 is authoritative.
