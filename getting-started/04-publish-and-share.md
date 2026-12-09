# 4. Publish and share

## From Copilot Code

Say **"publish"** in the session. Copilot builds and deploys the app to Copilot Managed Runtime, then gives you a link. Ask it to share the app with specific people or groups, or to create a share link.

The prompt cards in this repo end with *"Don't publish until I say 'publish'"* so nothing goes live by accident.

## From the `ms` CLI

From your app's own folder (after [step 3](03-connect-real-data.md)):

```bash
git add -A && git commit -m "First version" && git push
npx ms app build          # platform build for the pushed commit
npx ms app build-status
npx ms app deploy         # promote the green build to the live app
npx ms app share --help   # grant access to users or groups
npx ms app share link create
```

See the [CLI command reference](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/ms-cli-command-reference).

## What people see

- People open apps they can access from the **Copilot Managed Runtime portal**, signing in with their Microsoft 365 account.
- Sharing the app does **not** share data access. Each person uses their own connections and permissions.
- Your tenant's sharing rules apply. For example, your admin may limit sharing to the organization.

## What admins see

Admins see every Copilot Managed Runtime app, whichever tool built it, in the **Microsoft 365 admin center > Apps > All apps**, along with governance defaults and health. See [Governance and security](../best-practices/governance-and-security.md).

## Before you share widely

Run through the [app quality checklist](../best-practices/app-quality-checklist.md).
