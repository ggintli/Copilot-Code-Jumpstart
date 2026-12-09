# 3. Connect real data

Every sample starts with sample data. When you're ready, swap one collection at a time for a real **connector**. Connector calls go through the governed Copilot Managed Runtime proxy, and each person signs in with their own account, so they only see what they already have access to.

## Option A: ask Copilot Code (recommended)

In the same Code session, paste the follow-up prompt from the sample's **Connect real data** section, for example:

> Replace the mock provider for **tasks** with a SharePoint list called "Project Tasks" on the site I'll give you. Keep the same fields. Show a clear message if the connection fails or I don't have access.

Copilot adds the connector, generates the typed client, and updates `src/data/`. You'll be asked to sign in and approve the connection.

## Option B: use the `ms` CLI with the reference source

Requires Node.js 24.11 or later and access to a Copilot Managed Runtime-enabled tenant.

1. **Move your app into its own folder, outside this repo.** `ms app init` turns that folder into your app's own Git repository, so it shouldn't sit inside the jumpstart checkout. If Copilot built it in `my-apps/<name>/`, ask Copilot Code to create a new project from that folder, or copy it out yourself:
   ```bash
   cp -r my-apps/team-project-tracker ../team-project-tracker   # PowerShell: Copy-Item -Recurse
   cd ../team-project-tracker
   npm install
   ```
2. **Sign in:** `npx ms auth login`
3. **Register the app.** This creates `ms.config.json` and the app's platform-managed Git repository:
   ```bash
   npx ms app init --display-name "Project Tracker"
   ```
4. **Find the connector and its operations:**
   ```bash
   npx ms connector list
   npx ms connector list-actions --help
   ```
5. **Add the connector.** This generates typed models and services into `generated/`:
   ```bash
   npx ms app add data-source --connector shared_sharepointonline --as table
   ```
6. **Write a connector provider** in `src/data/` that implements the same interface as the mock provider, and switch to it. Each sample's README lists which connector maps to which collection.
7. **Run it with live connectors:** `npx ms app dev`

> Don't edit `ms.config.json` by hand. The CLI and SDK own it. See the [architecture overview](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/architecture).

## Option C: use the Copilot Managed Runtime plugin

The official plugin adds skills such as `/add-sharepoint`, `/add-dataverse`, `/add-excel`, `/add-office365`, `/add-office365-users`, `/add-teams`, `/add-onedrive` and `/add-azuredevops` to GitHub Copilot CLI and other agents:

```text
/plugin marketplace add microsoft/Copilot-Managed-Runtime
/plugin install copilot-managed-runtime@Copilot-Managed-Runtime
```

See the [plugin README](https://github.com/microsoft/Copilot-Managed-Runtime/tree/main/plugins/copilot-managed-runtime).

## When a connector is blocked

Your admin's data policies decide which connectors and actions apps can use. If the CLI reports actions skipped because of your organization's connector policy, ask your admin to allow them or use another environment. See [Data and connectors](../best-practices/data-and-connectors.md).

## Need a database instead?

For app-owned data (requests, bookings, notes), consider the Fabric backend (preview): `ms app add backend --provider fabric`. See [Fabric integration](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/backend-integration/fabric-integration).

## Next

[4. Publish and share →](04-publish-and-share.md)
