# Copilot coding agent instructions (FORK-ONLY — never include in upstream PRs)

This fork (`ogradyliam5/Power-CAT-Copilot-Studio-Kit`) hosts the **Credit Guardrails** contribution, built as a three-stage relay. See `docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md` on branch `feat/credit-guardrails`.

## Standing instruction

Use Microsoft's Power Platform Skills wherever a task touches Power Platform components — especially building flows (power-automate plugin / FlowAgent MCP) and app components (model-apps `/app-builder`). Do **not** hand-author Dataverse solution XML when a skill can build the real component. Follow Microsoft guidance throughout (ALM source control via pac, CLA + issue-first contribution, MCP security, no secrets in repos).

## Rules for the coding agent

1. **Base branch for all Credit Guardrails work is `feat/credit-guardrails`** — target PRs there, never at `main`.
2. Never invent API endpoints, table names, or PPAC capabilities — cite the v1 plan or mark `[CONFIRM]`. Use the Microsoft Learn Docs MCP server to verify billing/API facts.
3. PPAC **Stop usage** is the sole enforcement point; Credit Guardrails observes, alerts, routes, and automates only what has an API.
4. Power Platform components are built/modified through skills — no hand-edited `customizations.xml` surgery.
5. No secrets, tokens, connection IDs, or tenant identifiers in the repo. `cgk_PPApiSecret` is Key Vault-backed. Never request or use tenant credentials — `pac solution check` is run locally by the human, not in CI.
6. Keep the feature branch free of agent infrastructure (this file, `copilot-setup-steps.yml`); these must never appear in the upstream PR diff.
7. Conventional commit prefixes: `feat (credit-guardrails): …`, `docs: …`, `ci: …`.
