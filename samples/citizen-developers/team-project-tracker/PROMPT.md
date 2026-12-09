# Team Project Tracker
## Reusable build prompt

**Who this is for:** Team leads and project coordinators who track a handful of small projects in spreadsheets or email.

**What you get:** A board and task tracker with projects, owners, due dates, blockers and progress, ready to move to a SharePoint list when your team adopts it.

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

Build an app called **"Team Project Tracker"** for a team lead who runs 5–20 small projects with a team of up to 15 people. It replaces a spreadsheet: everyone should see what's due, what's blocked and who owns what.

### Data
- **Project:** name, description, owner, status (On track, At risk, Off track), start date, due date.
- **Task:** project, title, owner, priority (Low, Medium, High), due date, status (Not started, In progress, Blocked, Done), blocked reason, created date.
- **Person:** display name, email, job title.
- Start with realistic, **fictional** sample data: 4 projects, about 30 tasks and 8 people at `contoso.example`. Include some overdue and some blocked tasks. Treat "Avery Chen" as the signed-in user. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **Board:** columns by task status. Cards show title, project, owner, due date and priority. Overdue dates are red **with** an "Overdue" label. Move a card by drag and drop **or** with a "Move to…" menu, so it works with the keyboard. Filters for project, owner and priority are kept in the URL.
2. **My tasks:** tasks owned by the signed-in user, grouped as Overdue, This week, Later and Done (collapsed).
3. **Projects:** table with name, owner, status badge, % of tasks done, open, blocked and overdue counts, and due date. Sortable. Rows open the project.
4. **Project detail:** header with status and progress bar, then the task table with inline status change. "Add task" opens a side panel.

### Rules
- Moving a task to **Blocked** requires a blocked reason.
- A project's status is set by its owner, but show a hint "3 tasks overdue, consider At risk" when it looks off.
- Deleting a task or project asks for confirmation. Deleting a project also deletes its tasks; say how many.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Format dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

Create two SharePoint lists, **Projects** and **Project Tasks**, with the same columns. Then paste:

> Replace the mock provider for projects and tasks with the SharePoint lists "Projects" and "Project Tasks" on the site I'll give you. Use a Person column for owners and the Office 365 Users connector for names and photos. Keep the same fields and UI. Show a clear message if I don't have access to the site.

### Notes for whoever runs it
- Everyone who uses the shared version needs edit access to the SharePoint lists.
- Drag and drop is a convenience; the "Move to…" menu is the accessible path.

### Make it yours
- "Add a Timeline page that shows projects as bars across the next 8 weeks."
- "Send me a Teams message every Monday with my overdue tasks." (needs the Teams connector)
- "Add task comments with @mentions."
