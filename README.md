<p align="center">
  <img src=".github/assets/header.svg" alt="Copilot Code Jumpstart" width="100%">
</p>

<p align="center">
  <b>Describe an app. Copilot Code builds it. Your tenant governs it.</b><br>
  Sample apps, best practices, admin tools and helpful resources: everything you can build with Copilot Code.
</p>

<p align="center">
  <a href="#use-it-in-copilot-code">Quickstart</a> ·
  <a href="samples/README.md">Samples</a> ·
  <a href="docs/getting-started/">Getting started</a> ·
  <a href="docs/best-practices/">Best practices</a> ·
  <a href="tools/">Admin tools</a> ·
  <a href="docs/helpful-resources.md">Helpful resources</a>
</p>

---

## Use it in Copilot Code

1. In the **Code** tab of Microsoft Copilot, add this repository as a project.
2. Start a session and ask for an app, for example: **"Build the Team Project Tracker sample."**
3. Copilot reads the sample's prompt card, builds the app with sample data and opens a preview. Keep chatting to make it yours.

No project needed: you can also copy any `PROMPT.md` into the Code tab after `/app`.

### Things to ask

| Ask Copilot | What happens |
|---|---|
| "Which samples are there for admins?" | Lists the samples for that persona |
| "Build the My Week sample." | Builds the app from its prompt card, with sample data |
| "Connect it to my SharePoint list." | Swaps sample data for a real connector, one collection at a time |
| "Turn my idea into a prompt card." | Writes a reusable prompt card from the repo template |

## Samples

| | App | What it does |
|---|---|---|
| 🛡️ Admins | [Admin Mission Control](tools/admin-mission-control/) | Live inventory, Copilot Credits, storage and data policies for every managed app |
| | [Adoption & License Insights](samples/admins/adoption-license-insights/) | Adoption by department, idle licenses and champions |
| | [Publishing Review Board](samples/admins/publishing-review-board/) | Risk-scored review before apps and agents are shared widely |
| ☁️ Azure pros | [Azure Cost Explorer](samples/azure-professionals/azure-cost-explorer/) | Cost by service and tag, budgets, anomalies, untagged spend |
| | [Tagging & Compliance Auditor](samples/azure-professionals/tagging-compliance-auditor/) | Tag compliance with copy-ready fix commands |
| | [Incident & Runbook Board](samples/azure-professionals/incident-runbook-board/) | Incidents, timelines, runbook checklists and metrics |
| 🧩 Makers | [Team Project Tracker](samples/citizen-developers/team-project-tracker/) | Board, owners, blockers and progress |
| | [Event & Training Registration](samples/citizen-developers/event-registration/) | Seats, waitlists, check-in and export |
| | [Asset Check-in/out](samples/citizen-developers/asset-checkout/) | Lend equipment with barcode scan and overdue tracking |
| 💼 Everyone | [My Week](samples/information-workers/my-week/) | Meeting prep, action items and a weekly summary |
| | [Expense & Travel Calculator](samples/information-workers/expense-travel-calculator/) | Trip cost against policy, with approval |
| | [Customer Feedback Analyzer](samples/information-workers/feedback-analyzer/) | Themes and sentiment from feedback CSVs |

Every sample starts with fictional data, so it works with no setup. When you're ready, connect real data through governed connectors such as SharePoint, Dataverse and Outlook.

## Learn

| Guide | For |
|---|---|
| [Copilot Code overview](https://learn.microsoft.com/en-us/copilot/code/overview) | What Copilot Code is, and local vs cloud sessions |
| [Getting started](docs/getting-started/) | Your first app, iterating, real data, publishing |
| [Your role](docs/personas/) | [Admins](docs/personas/admins.md) · [Azure pros](docs/personas/azure-professionals.md) · [Makers](docs/personas/citizen-developers.md) · [Information workers](docs/personas/information-workers.md) |
| [Best practices](docs/best-practices/) | Prompting, quality, connectors, governance, lifecycle, cost |
| [Helpful resources](docs/helpful-resources.md) | Curated Microsoft Learn and GitHub resources by role |

## Contributing

New sample, better prompt, broken link? Contributions are welcome. See [CONTRIBUTING.md](.github/CONTRIBUTING.md). AI agents working in this repo should read [AGENTS.md](AGENTS.md). You can ask Copilot Code to do most of the work: *"Turn my app into a prompt card for this repo."*

## Support

Provided as-is, without warranty or SLA. Test in a non-production environment first. See [SUPPORT.md](.github/SUPPORT.md). For platform issues, use [microsoft/Copilot-Managed-Runtime](https://github.com/microsoft/Copilot-Managed-Runtime/issues).

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](.github/CODE_OF_CONDUCT.md).

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.
