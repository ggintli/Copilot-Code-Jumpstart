# App & Agent Publishing Review Board
## Reusable build prompt

**Who this is for:** Admins, Centers of Excellence and governance teams who review apps and agents before they're shared widely.

**What you get:** An intake form for makers, an automatic risk score from your own rules, a reviewer checklist, decisions with comments, and a full audit trail.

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

Build an app called **"App & Agent Publishing Review Board"** for a governance team. Makers submit an app or agent before sharing it beyond their team; reviewers assess risk with a checklist and decide.

### Data
- **Request:** id (REQ-0001…), type (App, Agent), name, description, business owner, backup owner, maker, environment name, data sources / connectors (multi-select from a list), data sensitivity (Public, General, Confidential, Highly confidential), audience (Team, Department, Organization), expected users, writes data (yes/no), external sharing (yes/no), status (Draft, Submitted, In review, Changes requested, Approved, Rejected), risk score, risk level (Low, Medium, High), assigned reviewer, decision comment, submitted at, decided at.
- **Risk rule:** condition (for example "data sensitivity is Highly confidential", "audience is Organization", "writes data", "no backup owner", "uses connector X"), points, active.
- **Checklist item:** text, required for risk levels, and per request: answer (Yes, No, N/A) and note.
- **Audit entry:** request, who, when, what changed.
- Start with realistic, **fictional** sample data: 20 requests in all statuses from makers at `contoso.example`, 8 risk rules, and a 10-item checklist (owner and backup owner confirmed, data sensitivity labelled, connectors allowed by data policy, accessibility checked, error handling tested, sharing scope justified, no secrets in code, support contact defined, retention considered, user guidance available). Treat "Avery Chen" as the signed-in user, with a **Reviewer view** toggle in Settings for demos. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **Submit:** a guided form in 3 steps (About, Data and audience, Owners). The risk score updates live and shows **which rules** add points. Save draft, then submit.
2. **My requests:** status, risk level and the latest reviewer comment.
3. **Queue** (reviewer view): requests by status and risk level, oldest first, with "days waiting". Assign to me. Filters kept in the URL.
4. **Review:** request details, risk breakdown, and the checklist (required items depend on risk level). Decide Approve, Request changes or Reject. A comment is required except for Approve; Approve is disabled until required checklist items are Yes or N/A.
5. **Dashboard:** requests per month, average days to decision, decisions by risk level, and top connectors requested.
6. **Rules:** edit risk rules and thresholds (Low < 30, Medium 30–59, High ≥ 60 by default), with a preview of how current requests would be rescored.

### Rules
- Every status change and edit is written to the audit trail and shown on the request.
- Submitted requests are read-only for the maker until changes are requested.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Format dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

> Replace the mock provider with SharePoint lists "Publishing Requests", "Risk Rules", "Review Checklist" and "Review Audit" on the site I'll give you. Use Office 365 Users for people pickers. When a decision is made, post a message to a Teams channel I choose with the Microsoft Teams connector. Show me the exact message and ask before posting.

### Notes for whoever runs it
- The reviewer toggle is a demo convenience. In production, use SharePoint permissions (for example a Reviewers group) to control who can change status.
- Keep the connector list in the form aligned with your actual data policies.

### Make it yours
- "Require a second reviewer for High risk."
- "Add a yearly re-certification reminder for approved apps."
- "Link each approved request to the app in the Microsoft 365 admin center inventory."
