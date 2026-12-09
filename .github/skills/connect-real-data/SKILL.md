---
name: connect-real-data
description: Replace a jumpstart app's sample data with real data through Copilot Managed Runtime connectors (SharePoint, Dataverse, Excel, Outlook, Office 365 Users, Teams, Azure DevOps) or a CSV/JSON import. Use when the user asks to "connect", "use my real data", "hook up SharePoint" or similar for an app built from this repo.
---

# Connect real data

## 1. Know what to connect

- Open the sample's `README.md` (**Connect real data** table) and `PROMPT.md` (**Connect real data (optional)** section). They say which connector replaces which collection.
- Confirm the target with the user: the SharePoint site and list names, the Dataverse environment, the Excel file, and so on.
- Some samples (Azure Cost Explorer, Tagging & Compliance Auditor, Adoption & License Insights) are designed to work with an **import** first. Suggest that when the user has no connector access yet.

## 2. Register the app if needed

Connectors need a registered app, and `ms app init` turns the app's folder into its own Git repository. So first move the app **out of this jumpstart checkout**: offer to create a new Code project from `my-apps/<name>/`, or copy the folder next to the repo. Never run `ms app init` inside `samples/`, `tools/` or anywhere else in this repository.

From the app's own folder:

```bash
npx ms auth login
npx ms app init --display-name "<App name>"
```

`ms app init` creates `ms.config.json` and the app's platform-managed Git repository. Don't edit `ms.config.json` by hand, and never copy it, `generated/` or `.ms/` into this jumpstart repository.

## 3. Add one connector at a time

```bash
npx ms connector list
npx ms connector list-actions --help
npx ms app add data-source --connector <api-id> --as <table|action>
```

Common api-ids: `shared_sharepointonline`, `shared_commondataserviceforapps`, `shared_excelonlinebusiness`, `shared_office365`, `shared_office365users`, `shared_teams`, `shared_visualstudioteamservices`, `shared_arm`.

If the CLI reports actions skipped because of the organization's connector policy, stop and tell the user to ask their admin. Don't work around data policies with direct HTTP calls; the runtime blocks them anyway.

## 4. Swap the provider

- Write a connector provider in `src/data/` with the **same interface** as the mock provider, using the generated clients in `generated/`. Keep the UI unchanged.
- Keep the mock provider so the app still runs in demo mode.
- Show a clear message when the connection fails or the user lacks access.
- Any write must be confirmed in the UI, sent once without automatic retry, and read back after saving.
- Test with `npx ms app dev`, which runs the app with live connectors.

Reference: https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/ms-cli-command-reference
