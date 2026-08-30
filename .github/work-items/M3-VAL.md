---
title: "[M3-VAL] Validate Credit Guardrails solution package round-trip and lint all JSON/YAML artifacts"
labels: credit-guardrails
---

**Base branch: `feat/credit-guardrails`** — target your PR there, NOT `main`.

Stage 3 task from `docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`. Environment: pac CLI is preinstalled via `copilot-setup-steps.yml`; the Microsoft Learn Docs MCP server is available for doc lookups.

## Scope (offline-safe only)
1. **Solution round-trip:** run `pac solution pack` on `CreditGuardrails/SolutionPackage/src` then `pac solution unpack` the result to a temp dir; diff against the committed source and report/fix any drift. (Skip gracefully with a clear report if `SolutionPackage/src` is not yet populated by Stage 2.)
2. **JSON lint:** all files under `CreditGuardrails/cards/`, `CreditGuardrails/connector/`, `CreditGuardrails/config/` must parse as valid JSON.
3. **YAML lint:** `CreditGuardrails/deploy-validation-CreditGuardrails.yml`.
4. **Adaptive Card schema validation:** validate the six card payloads in `CreditGuardrails/cards/` against the Adaptive Card 1.5 schema (http://adaptivecards.io/schemas/adaptive-card.json).
5. Produce a short validation report as `CreditGuardrails/VALIDATION.md`.

## Hard boundary — no tenant credentials
`pac solution check` (Solution Checker) requires tenant auth. **Do NOT request or use tenant credentials.** The human runs Solution Checker locally in Stage 2/P5 and commits the report. Only run offline pac commands.

## Acceptance criteria
- Round-trip is clean (or a clear drift report is committed and drift fixed).
- All JSON/YAML parses; all six cards pass schema validation.
- No secrets, connection IDs, or tenant identifiers introduced.
