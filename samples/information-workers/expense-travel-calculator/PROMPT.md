# Expense & Travel Request Calculator
## Reusable build prompt

**Who this is for:** Employees who plan business trips, and the managers who approve them.

**What you get:** A trip cost calculator that checks your plan against policy as you type, then submits it for approval with a clear audit trail.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- Nothing else. The app starts with sample data and a **sample** policy.

---

## Prompt (copy from here)

Build an app called **"Expense & Travel Request Calculator"** for employees who plan business trips and the managers who approve them. It estimates trip cost, checks it against the travel policy as I type, and routes the request for approval.

### Data
- **Policy** (one record, editable by a policy owner): currency, per-diem meal allowance per city tier (Tier 1, Tier 2, Tier 3), hotel nightly cap per tier, mileage rate per km, economy-class rule for flights under 6 hours, advance-booking rule (flights booked at least 14 days ahead), and a list of cities with their tier. Mark every number clearly as **sample values**.
- **Request:** traveler, manager, purpose, destination city, start and end dates, cost lines (Airfare, Hotel nights × rate, Meals per diem × days, Mileage km, Ground transport, Other with description), total, policy exceptions with justification, status (Draft, Submitted, Approved, Changes requested, Rejected), approver comment, history (who, what, when).
- Start with realistic, **fictional** sample data: a sample policy in one currency (configurable in Settings), 25 cities across tiers, and 10 requests in different statuses for people at `contoso.example`. Treat "Avery Chen" as the signed-in user, and add an **Approver view** toggle in Settings for demos. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **New request:** a form with live totals on the side. As I enter dates and the destination, meals and hotel caps fill in automatically from the policy. Every line that breaks a policy rule shows a warning with the rule ("Hotel 210 > cap 180 for Tier 1") and needs a short justification before I can submit. Save as draft any time.
2. **My requests:** table with destination, dates, total, status and last update. Open a request to see its history.
3. **Approvals** (approver view): requests waiting for me, sorted by travel date. Approve, Request changes or Reject, each with a comment (required for the last two).
4. **Policy:** read-only for everyone; editable in a form when the approver view is on. Show "last changed by/when".

### Rules
- Totals use the policy currency and round to 2 decimals. Show the per-line calculation on hover/focus ("3 nights × 150").
- Submitting locks the request; "Changes requested" unlocks it for the traveler.
- Every status change is recorded in history.
- Changing the policy never changes already-submitted requests; they keep the policy values they were calculated with.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons. Warnings are announced to screen readers.
- Responsive layout. Format money and dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

> Replace the mock provider with SharePoint lists "Travel Requests" and "Travel Policy" on the site I'll give you. Use Office 365 Users to find my manager as the default approver. When a request is submitted, send the approver an email with the Office 365 Outlook connector. Show me the exact email and ask before sending.

### Notes for whoever runs it
- The policy numbers in the sample are **fictional**. Replace them with your organization's policy before anyone relies on the totals.
- Hiding the approver view is a UI convenience, not a security boundary. Use list permissions so only approvers can change status.

### Make it yours
- "Add a currency converter with a rate I enter manually per request."
- "Add an expense claim after the trip that compares actual and estimated cost."
- "Export approved requests for finance as CSV."
