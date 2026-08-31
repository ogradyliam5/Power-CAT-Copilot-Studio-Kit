# Credit Guardrails custom connector — Power Platform API (licensing/allocationsV2)

This connector wraps **only** the two Power Platform API licensing operations the Allocation Executor Child flow needs:

| Operation | Route | Purpose |
|---|---|---|
| `GetAllocationAvailability` | `GET /licensing/allocationsV2/availability?api-version=2024-10-01&$filter=environmentId eq '<id>' and EntitlementId in ('MCSMessages')` | How many Copilot Credits are available to allocate |
| `PutAllocation` | `PUT /licensing/allocationsV2?api-version=2024-10-01` | Write an environment's allocation + enforcement rules (e.g. `TenantPool`) |

- Host: `api.powerplatform.com` · API version: `2024-10-01` · Entitlement: `MCSMessages` (Copilot Credits)
- Auth: OAuth 2.0 / Microsoft Entra ID, resource `https://api.powerplatform.com`. Requires an app registration configured for Power Platform API and an identity permitted to manage licensing and capacity (Power Platform Administrator / Global Administrator or equivalent).
- Source of truth: Microsoft Learn tutorial *"Manage Copilot credit allocations programmatically"* (`power-platform/admin/programmability-tutorial-manage-copilot-credit-allocations`). Re-verify routes against the live docs before changing anything.
- **Important:** `PUT` writes the **complete intended configuration** — read the current allocation first and preserve values that should remain.
- **Error paths:** a policy error such as `TenantPoolLockedByPolicy` must route the request to the **manual PPAC fulfillment path** (`ManualPpac`, `cards/admin-action-ppac.json`). Agent-level limits (AgentLimit scope) have **no API** and always use the manual path.
- Replace `<ENTRA-APP-CLIENT-ID>` in `apiProperties.json` at deploy time. **Never commit a real client ID/secret.**

Deploy with pac CLI:

```bash
pac connector create --api-definition-file apiDefinition.swagger.json --api-properties-file apiProperties.json
```
