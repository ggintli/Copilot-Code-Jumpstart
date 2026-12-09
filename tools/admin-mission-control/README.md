---
title: Copilot Managed Runtime – Admin Mission Control
persona: admins
level: advanced
data: live-only
connectors: [Power Platform for Admins, Power Platform for Admins V2, Power Apps for Admins, Power Automate for Admins, Office 365 Users]
status: prompt-only
---

# Copilot Managed Runtime – Admin Mission Control

**One place for admins to see and safely manage every Copilot Managed Runtime app in the tenant**: inventory, environments, Copilot Credits, storage, connections and data policies. It also includes a small set of reversible admin actions.

This is the starter **admin helper tool** for the jumpstart. Admins build it in their own tenant from the prompt card, so it always reflects live data and their own permissions.

## Use it

1. Read the prerequisites in [PROMPT.md](PROMPT.md). You need Global Admin or Power Platform Admin rights.
2. Open the **Code** tab in Microsoft Copilot, type `/app`, and paste the prompt.
3. Approve each admin connector when Copilot asks.

## What you get

| Page | Highlights |
|---|---|
| Overview | Health cards, recently changed apps, "needs attention" list, storage and tenant inventory |
| Managed apps | Every Managed, App Builder and Code app with connectors, Copilot Credits, storage and owner |
| App detail | Connections per connector with data-policy group, access list, storage, packages and credits |
| Copilot Credits | Tenant entitlement and per-environment allocation and consumption |
| Storage | Tenant capacity, license entitlements and per-environment usage |
| Environments | Counts of apps, agents and flows per environment, with detail tabs |
| Governance | Data policies, Advisor recommendations and a connector data-group lookup |

## Admin actions (all reversible, confirmed and read back)

| Action | Where |
|---|---|
| Quarantine / release a Copilot Studio agent | Environment detail › Agents |
| Reassign an agent's owner | Environment detail › Agents |
| Share a connection or remove a role assignment | App detail › Connections |
| Change an environment's Copilot Credits allocation, tenant-pool rule and alert threshold | Copilot Credits |
| Move a connector between data groups in a data policy | App detail and Governance |

## Design principles worth copying

This prompt is also a good example of [prompting for apps](../../docs/best-practices/prompting-for-apps.md):

- **Live data only.** Every number comes from a verified read.
- **Honest UI.** When an API doesn't expose something (for example per-app credit use or the exact connection bound to an app), the app says so instead of showing zero.
- **Known API facts in the prompt.** Endpoints, filters and quirks are spelled out, so Copilot doesn't guess.
- **Safe writes.** Confirm, write once without retry, read back, then show the result.

## Reference source

Not included yet. It will be added from a working tenant build. Until then, the prompt card is the source of truth.

## Learn more

- [Governance and security](../../docs/best-practices/governance-and-security.md)
- [Data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)
- [Usage-based billing and Copilot Credits](https://learn.microsoft.com/en-us/microsoft-365/copilot/usage-based-billing-overview-copilot-credits)
