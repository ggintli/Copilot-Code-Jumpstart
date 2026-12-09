# 1. Build your first app

You'll recreate a sample app from its prompt card. No code, no setup.

## Before you start

- Access to the **Code** tab in Microsoft Copilot.
- An environment where you can create Copilot Managed Runtime apps. Many tenants give each maker a personal developer environment; ask your admin if you're not sure.

## Steps

**Easiest: use this repo as a Copilot Code project.** In the **Code** tab, add this GitHub repository as a project, start a session and ask **"Build the Team Project Tracker sample."** Copilot reads the prompt card and does the rest. Ask **"Which samples are there?"** to browse.

**Or paste a prompt card anywhere:**

1. Pick a sample from the [catalog](../../samples/README.md). A good first one is [Team Project Tracker](../../samples/citizen-developers/team-project-tracker/).
2. Open its `PROMPT.md` and copy everything between **Prompt (copy from here)** and **(end of prompt)**.
3. Open the **Code** tab in Microsoft Copilot and type `/app`.
4. Paste the prompt and send it.
5. Read the plan Copilot proposes. If something is missing, say so now. It's cheaper than changing it later.
6. Let Copilot build. When it's done, the app opens in the preview with sample data.

## What just happened?

- Copilot created a React + TypeScript web app in the Copilot Managed Runtime format.
- The app uses **fictional sample data** stored in your browser, so nothing touches your real data yet.
- All data access sits in one place (`src/data/`), so moving to real data later is a small, safe change.

## Cloud or local session?

Copilot Code offers both. A **cloud session** is closest to a maker experience: nothing to install. A **local session** gives you the project files on your machine for a more code-oriented workflow. Both produce the same kind of app. See [Four ways to create an app](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/overview#four-ways-to-create-an-app).

## Next

[2. Iterate and preview →](02-iterate-and-preview.md)
