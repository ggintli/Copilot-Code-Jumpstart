# My Week
## Reusable build prompt

**Who this is for:** Anyone with a busy calendar who wants to walk into every meeting prepared and never lose an action item.

**What you get:** A weekly agenda with prep notes, checklists, attendee context and an action-item tracker, plus a one-click weekly summary.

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

Build an app called **"My Week"** for a busy employee who has 15–30 meetings a week. It helps me prepare for meetings and keep track of what I promised.

### Data
- **Meeting:** subject, start, end, organizer, attendees (name, email, job title), location or online link, agenda text, is recurring.
- **Prep note:** meeting, my notes (rich text: bold, bullets), checklist items (text, done), prep status (Not started, In progress, Ready).
- **Action item:** title, owner (me or an attendee), due date, source meeting, done, done date.
- Start with realistic, **fictional** sample data for the current week (Monday to Friday): about 20 meetings, attendees at `contoso.example`, a few prep notes and 12 action items (3 overdue). Treat "Avery Chen" as the signed-in user. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **This week:** an agenda grouped by day, highlighting today. Each meeting shows time, subject, organizer, attendee count and a prep-status badge. A header strip shows "Meetings this week", "Hours in meetings", "Prepped" and "Open actions". Back-to-back meetings with no break are flagged with text, not only color.
2. **Meeting prep:** for one meeting, show the agenda, attendees with job titles, my notes editor, my checklist, and "Action items from this meeting". I can add an action item for me or an attendee. Notes save automatically, with a visible "Saved" indicator.
3. **Action items:** a table with filters Mine / Others / All and Open / Done, kept in the URL. Overdue items show at the top with an "Overdue" label. Check off items inline.
4. **Weekly summary:** a generated text summary of my week (meetings attended, decisions noted in my notes, actions completed, actions still open by owner) with a **Copy** button, ready to paste into an email or Teams.

### Rules
- Prep status changes to Ready automatically when every checklist item is done, but I can override it.
- Deleting a note, checklist item or action item asks for confirmation.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Format dates and times in the user's locale and time zone.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

> Replace the mock meetings with my real calendar for the current week using the Office 365 Outlook connector, and look up attendee job titles with the Office 365 Users connector. Keep prep notes and action items in browser storage for now. Show a clear message if I haven't approved the connections yet.

### Notes for whoever runs it
- Each person sees only their own calendar through their own connection.
- In browser storage, prep notes stay on one device. To keep them everywhere, ask Copilot to store notes and actions in a SharePoint list or OneDrive file.

### Make it yours
- "Add a 'Focus time' view that finds free 2-hour blocks this week."
- "Draft a follow-up email for a meeting with my action items, and show it before sending."
- "Show which recurring meetings I've declined most often."
