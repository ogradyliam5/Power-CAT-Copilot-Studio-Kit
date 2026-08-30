---
title: "[M6-DOCS] Docs completeness pass against install-from-clean test"
labels: credit-guardrails
---

**Base branch: `feat/credit-guardrails`** — target your PR there, NOT `main`. Stage 3 task from `docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`.

## Scope
1. **Install-from-clean test (desk check):** can a stranger install Credit Guardrails from `CREDIT_GUARDRAILS.md` alone? Walk every setup step against the actual solution contents in `CreditGuardrails/SolutionPackage/src`; fix gaps (connection reference names, env var list, flow names, enablement order Grandchild→Child→parent, role names).
2. **Resolve `[CONFIRM]` markers** wherever v1 (`docs/plans/CREDIT_GUARDRAILS_IMPLEMENTATION_PLAN.md`) or the Stage 2 export now provides the authoritative answer (env var list §5.6, limitations §5.8, kit publisher prefix, Insights Hub table names).
3. **Link check** across `CREDIT_GUARDRAILS.md`, `CreditGuardrails/README.md`, `CreditGuardrails/connector/README.md`, README blurb.
4. **RELEASE_NOTES.md:** insert the pending entry (deferred from Stage 1 to avoid full-file transcription over the API). Add under a new `## Unreleased` section placed directly after the top NOTE block and before `## Release history`:\n\n   ```markdown\n   ## Unreleased\n\n   ### Credit Guardrails (proposed contribution)\n   - **Credit Guardrails** — per-agent Copilot Credit budgets, Teams threshold alerts, tiered top-up approvals, and API-automated environment allocation (`licensing/allocationsV2`). Enforcement remains with PPAC "Stop usage". See [Credit Guardrails](./CREDIT_GUARDRAILS.md).\n   ```\n   Match existing formatting exactly; change nothing else in the file.

## Acceptance criteria
- No dangling links, no stale `[CONFIRM]` that has an available answer, RELEASE_NOTES entry present and correctly formatted.
