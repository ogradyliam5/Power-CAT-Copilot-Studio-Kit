---
title: "Feature request: Credit Guardrails — agent credit budgets, threshold alerts and top-up approvals"
repo: microsoft/Power-CAT-Copilot-Studio-Kit
status: DRAFT — requires Liam's explicit approval before filing (T9 human gate)
---

## Problem
Copilot Credits are now the common currency for every Copilot Studio harness, and consumption can start before an agent ever reaches production (e.g. maker-time consumption in the GitHub Copilot harness). PPAC gives admins allocation, overage rules, and "Stop usage", and the kit's Agent Insights Hub reports consumption — but there is nothing in between: no per-agent budgets, no owner alerts before capacity is exhausted, and no auditable approval trail for granting more credits. Organizations discover overruns after the fact.

## Proposal
A new kit module, **Credit Guardrails**, that closes the loop between the kit's consumption data and PPAC's controls:
- Per-agent credit budgets (Dataverse: Agent Budget, Credit Snapshot, Credit Request, Budget Policy, Budget Owner; model-driven app; three security roles).
- Scheduled Consumption Sync from Insights Hub data (CSV fallback), with new-agent detection and onboarding cards.
- Teams adaptive-card alerts at 80% / 100% of budget — **enforcement stays with PPAC "Stop usage"; the module observes and routes, it never stops an agent**.
- Top-up requests with auto/standard/escalated approval tiers (Approvals connector, manager fallback via Office 365 Users).
- An Allocation Executor (feature-flagged off by default) that applies approved environment allocations via the Power Platform API `licensing/allocationsV2` (`MCSMessages`, api-version `2024-10-01`); anything without an API (agent-level limits, `TenantPoolLockedByPolicy`) routes to a manual-PPAC admin card.

## Why it fits the kit
Compliance Hub governs agent configuration; PowerShield governs connector access through approval-based DLP workflows. Credit Guardrails applies the same pattern — policy + approval workflow + audit — to **spend**. It reuses kit conventions (Insights Hub data, adaptive cards, child-flow naming, Setup Wizard-style configuration) and Microsoft's own guidance end to end (built with the official Power Platform Skills; ALM via pac; no secrets; Key Vault-backed secret env var).

## Questions for the maintainers
1. Do you want this as a separate solution (`CreditGuardrailsForCopilotAgentKit`, publisher prefix `cgk`) or folded into the main kit solution with the kit's publisher/prefix?
2. Which Insights Hub / Agent Inventory tables should we treat as the stable contract for per-agent consumption, and is a CSV fallback acceptable where Insights Hub isn't configured?
3. Where should the managed solution zip live for releases — attached to the kit's GitHub release like the other solutions?
4. Any constraints on shipping a custom connector for the Power Platform API licensing endpoints inside the kit (vs. documenting an HTTP-with-Entra-ID connection)?

We'd love to bring this to office hours for a walkthrough (demo recording will be attached to the PR). Draft implementation is underway on our fork (`ogradyliam5/Power-CAT-Copilot-Studio-Kit`, branch `feat/credit-guardrails`) — happy to adjust direction based on your answers before opening the PR.
