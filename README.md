# Copilot Code Jumpstart

**Ready-to-use prompts, sample apps, best practices and admin tools for building apps with Copilot Code.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Copilot Code is the coding workspace in the Microsoft Copilot app. Describe an app, and Copilot builds it as a **Copilot Managed Runtime** app: hosted by Microsoft, signed in with Microsoft Entra, governed by your tenant's policies, and visible to admins. This repo helps you go from idea to a shared app faster, whatever your role.

## Quickstart (2 minutes)

1. Open a prompt card, for example [Team Project Tracker](samples/citizen-developers/team-project-tracker/PROMPT.md).
2. Copy the prompt.
3. Open the **Code** tab in Microsoft Copilot, type `/app` and paste it.
4. Watch Copilot build a working app with sample data, then keep improving it by chatting.

Prefer code? Run any reference app locally:

```bash
npm install
npm run dev -w samples/citizen-developers/team-project-tracker/app
```

## Choose your path

| I am… | Start here | Try first |
|---|---|---|
| 🛡️ **An admin** | [Admins guide](personas/admins.md) | [Admin Mission Control](tools/admin-mission-control/) |
| ☁️ **An Azure professional** | [Azure professionals guide](personas/azure-professionals.md) | [Azure Cost Explorer](samples/azure-professionals/azure-cost-explorer/) |
| 🧩 **A citizen developer** | [Citizen developers guide](personas/citizen-developers.md) | [Team Project Tracker](samples/citizen-developers/team-project-tracker/) |
| 💼 **An information worker** | [Information workers guide](personas/information-workers.md) | [My Week](samples/information-workers/my-week/) |

## What's inside

| Folder | What you'll find |
|---|---|
| [`getting-started/`](getting-started/) | Four short steps: first app, iterate, connect real data, publish and share |
| [`samples/`](samples/) | 11 sample apps by persona. Each has a prompt card (`PROMPT.md`) and reference source (`app/`) |
| [`tools/`](tools/) | Admin helper tools, starting with **Admin Mission Control** |
| [`best-practices/`](best-practices/) | Prompting, quality, data and connectors, governance, lifecycle, licensing |
| [`links/`](links/helpful-links.md) | Curated public links by persona |
| [`templates/`](templates/) | Prompt card and sample README templates for your own apps |

See the full [sample catalog](samples/README.md).

## How every sample works

```mermaid
flowchart LR
  P[PROMPT.md<br/>prompt card] -->|paste after /app| C[Copilot Code]
  S[app/<br/>reference source] -->|npm run dev| L[Local preview]
  C --> M[(Sample data<br/>in the browser)]
  L --> M
  M -.->|when ready| R[(Real data via connectors<br/>SharePoint, Dataverse, Outlook...)]
```

- **Mock-first:** every sample runs with fictional data and no setup.
- **One data module:** switching to real connectors changes one folder (`src/data/`), not the UI.
- **Built-in quality:** loading, empty and error states, accessible controls, and confirmations for risky actions.
- **Standalone:** copy any `app/` folder and register it in your tenant with `ms app init`.

## Contributing

New sample, better prompt, broken link? Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). AI agents working in this repo should read [AGENTS.md](AGENTS.md).

## Support

Provided as-is, without warranty or SLA. Test in a non-production environment first. See [SUPPORT.md](SUPPORT.md). For platform issues, use [microsoft/Copilot-Managed-Runtime](https://github.com/microsoft/Copilot-Managed-Runtime/issues).

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](CODE_OF_CONDUCT.md).

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.
