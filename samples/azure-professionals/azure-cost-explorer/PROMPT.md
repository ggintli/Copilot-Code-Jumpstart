# Azure Cost Explorer
## Reusable build prompt

**Who this is for:** Cloud engineers, FinOps practitioners and team leads who need a simple, shareable view of Azure spend by team.

**What you get:** A cost dashboard with breakdowns by service, resource group and tag, budgets with alerts, simple anomaly detection and an "untagged spend" view, all from a Cost Management export.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- For real data: read access to Cost Management for your subscriptions, so you can export cost data as CSV.

---

## Prompt (copy from here)

Build an app called **"Azure Cost Explorer"** for a platform team that wants every team lead to understand their Azure spend without access to the Azure portal.

### Data
- **Cost record** (daily, one row per resource per day): date, subscription name, resource group, service name, resource name, resource ID, location, tags (costCenter, environment, owner, application), cost, currency.
- **Budget:** name, scope (subscription, resource group or tag value such as `costCenter=1234`), monthly amount, alert thresholds (default 80% and 100%).
- Start with realistic, **fictional** sample data: 90 days of daily costs for 3 subscriptions, 12 resource groups and about 15 services, with weekday/weekend patterns, two cost spikes, and about 10% of spend untagged. Use one currency. Add 5 budgets (one over, one near threshold). Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real data later without changing the UI.

### Pages
1. **Overview:** cards for month-to-date cost, same period last month (with % change), simple end-of-month forecast (average daily cost × days in month, labelled "simple forecast"), and budgets at risk. A daily cost chart for the last 90 days and a top-5 services bar chart.
2. **Breakdown:** pick a grouping (service, resource group, subscription, location or a tag key) and a date range. Show a sortable table with cost, % of total and change vs the previous period, and drill down into the resources behind a row. Grouping and filters are kept in the URL.
3. **Budgets:** progress bars per budget with the exact numbers ("1,234 / 2,000 · 62%"). Green below 80%, amber 80–100%, red above 100%, always with a text label. Create and edit budgets.
4. **Anomalies:** days where a service's cost is more than 2 standard deviations above its 14-day average, with the size of the jump and the resources that drove it.
5. **Untagged spend:** cost from resources missing any of the tags costCenter, environment or owner, grouped by resource group, with a CSV export for follow-up.
6. **Import:** upload a CSV from a Cost Management export, map its columns to the fields above, preview, and replace or append data. Show rows imported and skipped with reasons.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons. Every chart has a table alternative.
- Responsive layout. Format money with the currency and thousands separators, and dates in the user's locale.
- The app is read-only towards Azure. It never changes Azure resources.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

**Simplest:** schedule a Cost Management export to CSV, download it, and use the app's **Import** page. No connector needed.

**Live:** keep the import, and add live reads through the Azure Resource Manager connector:

> Add a live data provider that reads cost data through the Azure Resource Manager connector for the subscriptions I choose, using my own permissions. Keep CSV import as a fallback. Check which operations the connector exposes before you start, and tell me if the Cost Management query isn't available.

### Notes for whoever runs it
- Exported cost data can be sensitive. In browser storage, imported data stays on your device. If you move it to shared storage, everyone with access to that storage can see it.
- Check the export's currency and whether it shows actual or amortized cost before comparing to invoices.

### Make it yours
- "Add a showback report per cost center as a printable page."
- "Compare this month to the same month last year."
- "Suggest which resource groups to review first, ranked by cost growth."
