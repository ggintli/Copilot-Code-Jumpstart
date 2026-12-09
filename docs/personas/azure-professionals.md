# Copilot Code for Azure professionals

You know infrastructure, identity and automation. Copilot Code lets you put a governed, shareable front end on top of them in an afternoon, without running any hosting yourself.

## Your path

1. **Learn the architecture:** [SDK, CLI, `ms.config.json`, generated code and the host](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/architecture).
2. **Try the CLI loop:** [Connect real data](../getting-started/03-connect-real-data.md) and [Publish and share](../getting-started/04-publish-and-share.md).
3. **Pick your source control model:** [Source control and lifecycle](../best-practices/git-and-lifecycle.md) (platform-managed or GitHub Enterprise Cloud).
4. **Add the coding-agent plugin:** [Copilot Managed Runtime plugin](https://github.com/microsoft/Copilot-Managed-Runtime/tree/main/plugins/copilot-managed-runtime).

## Apps for you

| App | What it helps with |
|---|---|
| [Azure Cost Explorer](../../samples/azure-professionals/azure-cost-explorer/) | Cost by service, resource group and tag; budgets; anomalies; untagged spend |
| [Tagging & Compliance Auditor](../../samples/azure-professionals/tagging-compliance-auditor/) | Tag compliance against your standard, with copy-ready fix commands |
| [Incident & Runbook Board](../../samples/azure-professionals/incident-runbook-board/) | Incidents, timelines, runbook checklists and response metrics |

## Patterns worth reusing

- **Import first, connect later:** the Azure samples accept CSV or JSON exports (Cost Management, Resource Graph), so they work before any connector is approved.
- **Read-only towards Azure:** the apps generate commands for review instead of changing resources.
- **Keep automation on the Azure side:** schedule exports and queries in Azure, and surface results in the app.

## Links

See [Helpful resources › Azure professionals](../helpful-resources.md#azure-professionals).
