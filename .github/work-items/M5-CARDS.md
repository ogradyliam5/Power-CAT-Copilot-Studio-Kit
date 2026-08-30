---
title: "[M5-CARDS] Card ↔ flow payload consistency check"
labels: credit-guardrails
---

**Base branch: `feat/credit-guardrails`** — target your PR there, NOT `main`. Stage 3 task from `docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`.

## Scope
The six canonical card payloads live in `CreditGuardrails/cards/`:
`threshold-warning.json`, `request-form.json`, `approval-request.json`, `decision-notification.json`, `admin-action-ppac.json`, `admin-onboard-agent.json`.

1. Cross-check every `${placeholder}` binding in the cards against the payload schemas of the flows in `CreditGuardrails/SolutionPackage/src` (once Stage 2 lands): every placeholder must be supplied by the sending flow; every `Action.Submit` `data.action` value must be handled by a flow trigger/branch.
2. Verify deep links: both admin cards must link `https://admin.powerplatform.microsoft.com` (PPAC → Manage → Licensing → Copilot Studio → Manage Agents); record-URL placeholders (`${budgetRecordUrl}`, `${requestRecordUrl}`) must be populated by flows.
3. Copy review: en-US, kit house style per `ADAPTIVE_CARDS_GALLERY.md`; the threshold and admin cards must retain the statement that enforcement lives exclusively in PPAC ("Stop usage").
4. Fix inconsistencies on the cards side where the card is wrong; where the flow is wrong, document for the Stage 2 operator (flows change via skills, not hand-edits).

## Acceptance criteria
- Zero unbound placeholders, zero unhandled submit actions, links verified, copy consistent.
