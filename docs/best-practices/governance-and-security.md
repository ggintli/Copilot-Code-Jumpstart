# Governance and security

Copilot Code gives makers speed. Copilot Managed Runtime gives IT control. This guide helps admins and Azure professionals set up the guardrails once, so people can build with confidence.

## What the platform does for you

Every app built with Copilot Code, Copilot Cowork, Copilot Studio or the SDK runs in Copilot Managed Runtime and inherits your tenant's governance from the start ([overview](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/overview)):

| Control | What it means |
|---|---|
| Microsoft Entra sign-in | Apps load only for signed-in, authorized users. No custom auth code. |
| Runtime governance | The host applies Conditional Access, data policies, sharing limits and more ([architecture](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/architecture)). |
| Governed connectors | Connector calls go through the platform; data policies decide which connectors and actions are allowed. |
| Content security policy | Browser network requests are restricted, so apps can't call arbitrary external endpoints. |
| Central inventory | Every app appears in the **Microsoft 365 admin center > Apps > All apps**, with health and usage. |

## Admin rollout checklist

- [ ] **Decide who builds where.** Personal developer environments for makers, and shared environments for team apps.
- [ ] **Use managed environments and environment groups** so rules are inherited, not set one by one. See [Managed environments overview](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-overview).
- [ ] **Review data policies.** Group connectors into business and non-business, and block what you don't want. See [Data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention).
- [ ] **Set sharing rules.** Decide whether apps can be shared organization-wide and whether guest sharing is allowed.
- [ ] **Decide on the Fabric backend (preview).** It is controlled by the **Allow Backend as a Service (Fabric) for Copilot Managed Runtime** rule in the Microsoft 365 admin center. See [Fabric integration](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/backend-integration/fabric-integration).
- [ ] **Plan spend.** Set up Copilot Credits cost management. See [Licensing and cost](licensing-and-cost.md).
- [ ] **Watch the inventory.** Review new apps, owners and connectors regularly. The [Admin Mission Control](../../tools/admin-mission-control/) prompt builds a dashboard for this.
- [ ] **Publish a short internal guide** for makers: where to build, what's allowed, who to ask. The [getting-started guides](../getting-started/) are a good base.

## For Azure professionals

- Prefer a **platform-managed repository** for simple apps, and **GitHub Enterprise Cloud** when you need your own reviews, branch policies and CI. See [Source control and lifecycle](git-and-lifecycle.md).
- Treat connectors as your integration surface. Don't embed service credentials in the app.
- Keep Azure-side automation (for example cost exports or Resource Graph queries) on the Azure side, and surface the results through a connector.

## For makers

- Sharing an app doesn't share data access; each person uses their own permissions.
- Never paste secrets into prompts or code.
- If a connector action is blocked, ask your admin rather than working around it.
