# AGENTS.md

Guidance for AI coding agents (Copilot Code, GitHub Copilot, and others) working in this repository.

## What this repo is

A public jumpstart for **Copilot Code**: prompt cards and reference apps in the **Copilot Managed Runtime** app format, plus best practices, links and admin tools. Content is organized by persona: `admins`, `azure-professionals`, `citizen-developers`, `information-workers`.

## Helping a user in a Copilot Code session

Most people open this repo as a project in Copilot Code to **build** something, not to edit the repo. Match the request to a skill in `.github/skills/`:

| The user wants to… | Skill |
|---|---|
| See which samples exist, or build/try one ("Build the My Week sample") | `build-sample` |
| Use real data in an app they built ("Connect it to SharePoint") | `connect-real-data` |
| Turn an idea or app into a prompt card, or contribute a sample | `create-prompt-card` |

- Build user apps in `my-apps/<name>/` (git-ignored) or through Code's `/app` flow. Never inside `samples/` or `tools/`.
- Answer questions about Copilot Code, governance or connectors from `docs/` first (getting started, best practices, personas and `docs/helpful-resources.md`), and link to those pages.
- Keep the user in control: show plans for bigger changes, confirm before anything that publishes, shares or writes to real data.

## Layout

- `samples/<persona>/<app>/README.md`: overview with YAML front matter (title, persona, level, data, connectors, status).
- `samples/<persona>/<app>/PROMPT.md`: the prompt card. Pasting the prompt into Copilot Code (`/app`) must reproduce the app.
- `samples/<persona>/<app>/app/`: reference source (being added). React + TypeScript + Vite, the Copilot Managed Runtime SDK (`@microsoft/cmr-apps`) and the Vite plugin (`@microsoft/cmr-apps-vite-plugin`).
- `tools/`: admin and pro helper tools (prompt cards first; source optional).
- `docs/`: getting started, best practices, persona guides and helpful resources.
- `.github/`: community files (contributing, support, security, code of conduct), `skills/` for Copilot Code sessions, `templates/` for new samples, and `assets/` for README images.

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

Each sample app is self-contained, with no root `package.json`. Run commands from the app's folder:

```bash
cd samples/<persona>/<app>/app
npm install
npm run dev      # runs the sample with mock data
npm run build    # type-check and production build
```
