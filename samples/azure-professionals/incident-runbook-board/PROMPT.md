# Incident & Runbook Board
## Reusable build prompt

**Who this is for:** Operations, SRE and IT support teams who coordinate incidents and want runbooks next to the incident, not in a forgotten wiki.

**What you get:** An incident board with timelines, linked runbook checklists, status-update drafts, a runbook library with review reminders, and response metrics.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- Nothing else. The app starts with sample data.

---

## Prompt (copy from here)

Build an app called **"Incident & Runbook Board"** for an operations team that handles a few incidents a week across 8 services. It keeps incidents, timelines and runbooks together.

### Data
- **Incident:** id (INC-1001…), title, severity (Sev 1–4), affected service, status (Investigating, Mitigating, Monitoring, Resolved), incident commander, opened at, acknowledged at, mitigated at, resolved at, customer impact summary, linked runbooks.
- **Timeline entry:** incident, time, author, type (Note, Status change, Action, Communication), text.
- **Runbook:** title, service, owner, steps (ordered list of text with optional command snippets), last reviewed date.
- **Runbook run:** incident, runbook, completed step numbers, who completed each step and when.
- Start with realistic, **fictional** sample data: 8 services, 12 runbooks (3 not reviewed for more than 90 days), 3 active incidents (one Sev 1) and 25 resolved incidents over 3 months, with timelines, people at `contoso.example`. Treat "Avery Chen" as the signed-in user. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **Board:** active incidents as cards in columns by status, ordered by severity. Each card shows id, title, severity badge (with text, not color only), service, commander and time since opened. Change status with a menu; every change adds a timeline entry.
2. **Incident detail:** header with severity, status, commander and timestamps. Tabs:
   - **Timeline:** newest first; add notes and actions.
   - **Runbooks:** linked runbooks as checklists with progress ("4 of 9 steps"); check steps off (recorded with name and time); copy command snippets with one click.
   - **Status update:** a draft stakeholder update generated from the incident (impact, current status, next update time) that I can edit and copy.
   - **Review** (when resolved): what happened, root cause, what went well, follow-up actions with owners.
3. **Runbooks:** library with search and filter by service; "Needs review" label when last reviewed is more than 90 days ago; create and edit runbooks with reorderable steps (buttons, not only drag and drop).
4. **Metrics:** for a date range: incident count by severity and service, mean time to acknowledge and mean time to resolve (with the formula shown), and the services with the most incidents. Every chart has a table alternative.

### Rules
- Resolving an incident asks for a resolution summary.
- Sev 1 incidents need a commander before leaving Investigating.
- Deleting anything asks for confirmation; incidents can't be deleted once resolved (archive instead).

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Show times in the user's time zone, and relative times ("2 h 14 min ago") with the exact time on hover/focus.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

> Store incidents as Azure DevOps work items in the project I'll give you (type "Issue" with tag "incident"), with timeline entries as work item comments, using the Azure DevOps connector. Keep runbooks in a SharePoint list "Runbooks". Add a "Post to Teams" button on the Status update tab that posts the update to a channel I choose with the Microsoft Teams connector. Show me the exact message and ask before posting.

### Notes for whoever runs it
- This is a coordination board, not a monitoring or paging system. Keep alerting in your monitoring tools.
- Post status updates only after review; the draft is a starting point.

### Make it yours
- "Add an on-call schedule per service."
- "Link each incident to the deployment or change that preceded it."
- "Generate a monthly reliability report per service."
