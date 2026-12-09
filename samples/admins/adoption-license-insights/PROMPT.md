# Copilot Adoption & License Insights
## Reusable build prompt

**Who this is for:** Microsoft 365 admins, adoption leads and change managers who need to show where Copilot is used, where licenses sit idle, and where to focus enablement.

**What you get:** An adoption dashboard built from the usage report you export from the Microsoft 365 admin center: active rates by department, idle licenses to review, and adoption champions.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- For real data: a role that can view usage reports in the Microsoft 365 admin center, so you can export the Microsoft Copilot usage report.

---

## Prompt (copy from here)

Build an app called **"Copilot Adoption & License Insights"** for a Microsoft 365 admin and an adoption lead. It turns the Microsoft Copilot usage report export into a clear view of adoption by department, idle licenses and champions.

### Data
- **User usage record** (one row per user, from the usage report export): user principal name or a concealed ID, display name (optional), last activity date overall and per app (Teams, Outlook, Word, Excel, PowerPoint, OneNote, Loop, Copilot Chat), report refresh date, report period (7, 30, 90 or 180 days).
- **User profile** (to group results): department, country, job title, manager.
- **License assignment:** user, has Microsoft 365 Copilot license (yes/no), assigned date.
- Start with realistic, **fictional** sample data: 600 users at `contoso.example` in 8 departments and 4 countries, 400 licensed, with a mix of daily, occasional and inactive users, for a 90-day period. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real data later without changing the UI.

### Pages
1. **Overview:** cards for licensed users, active users (any Copilot activity in the period), active rate, and licensed users with no activity in 30+ days. Active rate by department (bar) and by app (bar). A "Report period / refresh date" label is always visible.
2. **Departments:** table with department, licensed, active, active rate, most-used app, and change vs a previously imported report if one exists. Sortable; filters kept in the URL.
3. **Idle licenses:** licensed users with no activity in N days (default 30, adjustable), with department, assigned date and last activity. Users assigned in the last 14 days are flagged "New, give them time". Export as CSV for a reassignment review.
4. **Champions:** the most consistently active users per department (active in the most weeks), to invite into an adoption champions program. Export as CSV.
5. **Import:** upload the usage report CSV and, optionally, a users CSV with department and country. Map columns, preview, and import. Keep the last two imports to compare.

### Rules and honesty
- If names in the report are concealed (pseudonymous IDs), keep them concealed and say so on every page. Never try to re-identify users.
- Say clearly that this is about **adoption and license allocation**, not individual performance.
- Users missing from the profile file appear under "Unknown department", never dropped.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons. Every chart has a table alternative.
- Responsive layout. Format numbers with thousands separators and dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

1. In the Microsoft 365 admin center, open the [Microsoft Copilot usage report](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage) and export it.
2. Use the app's **Import** page.

To fill departments automatically instead of uploading a users file:

> For users in the imported report, look up department, country and job title with the Office 365 Users connector, in batches, and cache the results for the session. Skip concealed IDs.

### Notes for whoever runs it
- Usage reports can contain personal data. Store imports only where your privacy policies allow, and share the app only with people entitled to see this data.
- Your tenant may conceal user names in reports. That's a privacy setting; respect it.

### Make it yours
- "Add a 'Before/after' view comparing two imports around a training campaign."
- "Draft a friendly, personalized tips email for idle users, and show it before sending."
- "Group results by manager to brief leaders on their team's adoption."
