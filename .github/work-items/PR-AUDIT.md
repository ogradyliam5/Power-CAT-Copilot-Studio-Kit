---
title: "[PR-AUDIT] Final diff audit + upstream PR preparation"
labels: credit-guardrails
---

**Base branch: `feat/credit-guardrails`** — all fixes target that branch. Stage 3 final task from `docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`.

## Upstream issue
Link the upstream feature-request issue here once filed on `microsoft/Power-CAT-Copilot-Studio-Kit` (T9 — human-approved text; draft at `.github/work-items/UPSTREAM-ISSUE-DRAFT.md` on fork main): **[PENDING — pin URL here]**

## Scope
1. **Diff audit:** `git diff <upstream-sync SHA 610fc178adac866e49dd020834408b40cdc54608>...feat/credit-guardrails` must contain ONLY:
   - `CreditGuardrails/**`
   - `CREDIT_GUARDRAILS.md`
   - `docs/plans/**`
   - the `README.md` and `RELEASE_NOTES.md` edits
   Agent infrastructure (`.github/workflows/copilot-setup-steps.yml`, `.github/copilot-instructions.md`, `.github/work-items/**`) must be ABSENT. Remove anything else.
2. **Secret scan** the full changeset — no tokens, client IDs, connection IDs, tenant IDs, or tenant payloads.
3. **CLA reminder** in the PR body; Code of Conduct acknowledged.
4. **Prepare (do not submit) the upstream PR** `ogradyliam5:feat/credit-guardrails` → `microsoft:main`:
   - Title: `feat: Credit Guardrails — agent credit budgets and top-up approvals`
   - Body: link to the upstream issue; summary; demo media from `media/` (Stage 2/P6); test evidence (M3-VAL report, Solution Checker report committed by the human); limitations (v1 §5.8); checklist: CLA, Code of Conduct, no secrets, clean-environment install tested.
   - **The human (Liam) submits the upstream PR** — prepare everything as a ready-to-paste body committed to this issue as a comment or `docs/plans/UPSTREAM_PR_BODY.md` on the feature branch is NOT allowed (agent-infra-free rule) — post it in this issue instead.
