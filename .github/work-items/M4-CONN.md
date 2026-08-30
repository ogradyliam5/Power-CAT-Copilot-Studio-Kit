---
title: "[M4-CONN] Wire custom connector into Allocation Executor flow + TenantPoolLockedByPolicy handling"
labels: credit-guardrails
---

**Base branch: `feat/credit-guardrails`** — target your PR there, NOT `main`. Shared Stage 2/3 task from `docs/plans/CREDIT_GUARDRAILS_AGENT_EXECUTION_PLAN.md`.

## Context
The custom connector in `CreditGuardrails/connector/` wraps exactly two Power Platform API operations (host `api.powerplatform.com`, api-version `2024-10-01`, entitlement `MCSMessages`):
- `GetAllocationAvailability` — `GET /licensing/allocationsV2/availability` with `$filter=environmentId eq '<id>' and EntitlementId in ('MCSMessages')`; response envelope `entitlementAllocationsAvailable[]` with `entitlementId` and `availableQuantity`.
- `PutAllocation` — `PUT /licensing/allocationsV2` with body `{ scope: { environmentId }, allocatedEntitlements: [ { entitlementId: "MCSMessages", allocation: { quantity }, enforcementRules: [ { ruleType: "TenantPool", enabled } ] } ] }`. PUT writes the **complete** configuration — read-before-write is mandatory.
Source of truth: Microsoft Learn tutorial "Manage Copilot credit allocations programmatically" — verify live via the Learn Docs MCP server.

## Scope
1. Verify connector definition ↔ Allocation Executor Child flow parameter alignment (once the flow lands from Stage 2 in `CreditGuardrails/SolutionPackage/src`).
2. Verify error-path handling: a `TenantPoolLockedByPolicy` (or any 4xx policy) response must route to the **manual PPAC path** (fulfillment method `ManualPpac`, card `CreditGuardrails/cards/admin-action-ppac.json`) — never retried blindly, never reported as applied.
3. Verify AgentLimit-scope requests never call the connector (no API exists) and always use the manual path.
4. Verify the executor is gated on `cgk_ExecutorEnabled` (default off) and reads current allocation before PUT.

## Guardrails
- Do not invent endpoints or response fields; verify against Microsoft Learn.
- No tenant credentials in CI. Flow changes route through Stage 2 skills (power-automate plugin), not hand-edited flow JSON — if a flow change is required, document it in this issue for the Stage 2 operator instead of editing solution XML.
