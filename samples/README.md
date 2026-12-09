# Sample catalog

Every sample has a **prompt card** (`PROMPT.md`) you can paste into Copilot Code after `/app`. Most also include **reference source** (`app/`) that runs with fictional sample data. All are Copilot Managed Runtime apps.

| App | Persona | Level | Real-data connectors | Prompt card | Reference source |
|---|---|---|---|---|---|
| [Admin Mission Control](../tools/admin-mission-control/) | Admins | Advanced | Power Platform for Admins (V1/V2), Power Apps for Admins, Power Automate for Admins, Office 365 Users | ✅ | Planned (live data only) |
| [Copilot Adoption & License Insights](admins/adoption-license-insights/) | Admins | Intermediate | Usage report CSV, Office 365 Users | ✅ | Planned |
| [App & Agent Publishing Review Board](admins/publishing-review-board/) | Admins | Intermediate | SharePoint, Office 365 Users, Teams | ✅ | Planned |
| [Azure Cost Explorer](azure-professionals/azure-cost-explorer/) | Azure professionals | Intermediate | Cost Management CSV, Azure Resource Manager | ✅ | Planned |
| [Tagging & Compliance Auditor](azure-professionals/tagging-compliance-auditor/) | Azure professionals | Intermediate | Azure Resource Graph export, Azure Resource Manager | ✅ | Planned |
| [Incident & Runbook Board](azure-professionals/incident-runbook-board/) | Azure professionals | Intermediate | Azure DevOps, SharePoint, Teams | ✅ | Planned |
| [Team Project Tracker](citizen-developers/team-project-tracker/) | Citizen developers | Beginner | SharePoint, Office 365 Users | ✅ | Planned |
| [Event & Training Registration](citizen-developers/event-registration/) | Citizen developers | Beginner | SharePoint, Office 365 Users, Office 365 Outlook | ✅ | Planned |
| [Asset Check-in/out](citizen-developers/asset-checkout/) | Citizen developers | Intermediate | Dataverse or SharePoint, Office 365 Users | ✅ | Planned |
| [My Week](information-workers/my-week/) | Information workers | Beginner | Office 365 Outlook, Office 365 Users | ✅ | Planned |
| [Expense & Travel Request Calculator](information-workers/expense-travel-calculator/) | Information workers | Beginner | SharePoint, Office 365 Users, Office 365 Outlook | ✅ | Planned |
| [Customer Feedback Analyzer](information-workers/feedback-analyzer/) | Information workers | Intermediate | Excel Online (Business) | ✅ | Planned |

New here? Start with [Team Project Tracker](citizen-developers/team-project-tracker/) and the [getting-started guide](../docs/getting-started/).

## Build any sample in Copilot Code

Add this repository as a project in Copilot Code, start a session and ask, for example, **"Build the Asset Check-in/out sample."** Copilot follows the prompt card and builds the app in `my-apps/` (git-ignored), so your app stays separate from the jumpstart. You can also paste any `PROMPT.md` after `/app` in any Code session.

When reference source is added, run it from its folder: `cd samples/<persona>/<app>/app`, then `npm install` and `npm run dev`.

## Every sample follows the same pattern

- **Mock-first:** fictional data in browser storage, with a **Reset sample data** button.
- **One data module:** `app/src/data/` is the only place that reads or writes data.
- **Quality bar:** loading, empty and error states; labelled, keyboard-friendly controls; confirmations before destructive actions.
- **Standalone:** copy one `app/` folder anywhere and register it with `ms app init`.

Want to add one? See [CONTRIBUTING.md](../.github/CONTRIBUTING.md).
