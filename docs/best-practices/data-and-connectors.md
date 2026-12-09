# Data and connectors

## How data flows in a Copilot Managed Runtime app

```mermaid
flowchart LR
  UI[Your UI] --> Data[src/data/ provider]
  Data -->|default| Mock[(Sample data in the browser)]
  Data -->|after ms app add data-source| Gen[generated/ typed clients]
  Gen --> Proxy[Governed connector proxy]
  Proxy --> SP[(SharePoint)]
  Proxy --> DV[(Dataverse)]
  Proxy --> O365[(Outlook, Users, Teams...)]
```

- Apps reach data through **connectors**. `ms app add data-source` generates typed models and services into `generated/`, and your code calls those. See the [architecture overview](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/architecture).
- The SDK can reach a large catalog of connectors, such as Microsoft Graph, SQL and SharePoint ([SDK overview](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/)). Browse them in the [connector reference](https://learn.microsoft.com/en-us/connectors/connector-reference/).
- Each person normally signs in with their **own** connection, so the app can only see what that person can see.

## Choosing where app data lives

| Need | Good fit | Notes |
|---|---|---|
| Try the UX, demos, personal tools | Browser storage (the samples' default) | Private to one browser; nothing is shared |
| Simple team lists (requests, assets, tasks) | SharePoint list | Familiar to business users; permissions via the site |
| Relational business data, security roles | Dataverse | Strong model and security; needs the right licenses |
| App-owned relational database | Fabric backend (preview) | `ms app add backend --provider fabric`; see [Fabric integration](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/backend-integration/fabric-integration) |
| Existing systems | The system's connector (Azure DevOps, Excel, Outlook...) | Check the connector's operations with `ms connector list-actions` |

## The mock-first pattern used in this repo

1. Define the data shape once (`src/data/types.ts`).
2. Implement a **mock provider** with fictional seed data in browser storage.
3. Build and polish the UI against it.
4. Add the connector, then implement a **connector provider** with the same interface.
5. Switch providers in one place. The UI doesn't change.

## Connector policies

Admins control which connectors, and which of their actions, apps can use through Power Platform [data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention) in [managed environments](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-overview). If an action you need is blocked:

- Don't try to work around it (for example with direct HTTP calls). The runtime blocks unapproved network requests anyway.
- Ask your admin to allow the action, or use an environment whose policy allows it.
- Design the UI to explain clearly when a connector isn't available.

## Tips

- Keep secrets out of `VITE_*` variables: they're compiled into the browser bundle.
- Page through large lists, and cache read results briefly instead of refetching on every render.
- Never put a write inside an automatic-retry query. Use an explicit, confirmed action.
