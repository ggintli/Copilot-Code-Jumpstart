# AGENTS.md

Guidance for AI coding agents (Copilot Code, GitHub Copilot, and others) working in this repository.

## What this repo is

A public jumpstart for **Copilot Code**: prompt cards and reference apps in the **Copilot Managed Runtime** app format, plus best practices, links and admin tools. Content is organized by persona: `admins`, `azure-professionals`, `citizen-developers`, `information-workers`.

## Layout

- `samples/<persona>/<app>/README.md`: overview with YAML front matter (title, persona, level, data, connectors, status).
- `samples/<persona>/<app>/PROMPT.md`: the prompt card. Pasting the prompt into Copilot Code (`/app`) must reproduce the app.
- `samples/<persona>/<app>/app/`: reference source. React + TypeScript + Vite, the Copilot Managed Runtime SDK (`@microsoft/cmr-apps`) and the Vite plugin (`@microsoft/cmr-apps-vite-plugin`).
- `tools/`: admin and pro helper tools (prompt cards first; source optional).
- `getting-started/`, `best-practices/`, `links/`, `personas/`, `templates/`: documentation.

## Rules

- Each `app/` must be **standalone**: no imports from other samples or from the repo root. People copy one sample into its own folder and run `ms app init` there.
- Never create or commit `ms.config.json`, `generated/`, `.ms/` or `.env.local`. The `ms` CLI owns them in the user's own copy.
- Default to **mock data**. All data access goes through `src/data/`. The `mock` provider is the default; connector providers are added by the user after `ms app add data-source`.
- Use fictional data only (`contoso.example`). No real names, customers, tenants or IDs.
- Accessibility is required: labelled controls, keyboard navigation, visible focus, and loading, empty and error states.
- Do not add a Content-Security-Policy meta tag; the Copilot Managed Runtime host enforces CSP.
- Link only to public sources. Verify links before adding them.
- Keep docs in plain, friendly English with short sentences and tables for comparisons.

## Commands

```bash
npm install                                   # installs every sample (npm workspaces)
npm run build                                 # builds every sample
npm run dev -w samples/<persona>/<app>/app    # runs one sample with mock data
```
