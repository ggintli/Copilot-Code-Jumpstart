# Tagging & Compliance Auditor
## Reusable build prompt

**Who this is for:** Cloud platform teams and governance owners who define a tagging standard and need resource owners to follow it.

**What you get:** A compliance dashboard for Azure resource tags against your own policy, with per-owner fix lists and ready-to-review Azure CLI and PowerShell commands. The app never changes Azure itself.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- For real data: Reader access to your subscriptions, to run an Azure Resource Graph query.

---

## Prompt (copy from here)

Build an app called **"Tagging & Compliance Auditor"** for a cloud platform team. We have a tagging standard; the app shows which Azure resources don't follow it and helps owners fix them.

### Data
- **Resource:** resource ID, name, type, subscription, resource group, location, tags (key/value map).
- **Tag rule:** tag key, required (yes/no), allowed values (optional list), pattern (optional regular expression, for example `^[0-9]{4}$` for costCenter), applies to resource types (all by default), description.
- **Snapshot:** date, compliance % overall and per subscription (saved each time data is imported).
- Start with realistic, **fictional** sample data: about 400 resources across 3 subscriptions and 20 resource groups, and 5 rules (costCenter required with a 4-digit pattern, environment required with values prod/test/dev, owner required as an email at `contoso.example`, application optional, dataClassification required for storage accounts and databases). Make about 30% of resources non-compliant in varied ways (missing, wrong case, invalid value). Include 6 weekly snapshots trending upward. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real data later without changing the UI.

### Pages
1. **Overview:** overall compliance %, compliant vs non-compliant counts, compliance by subscription and by rule, and the trend from snapshots. Every chart has a table alternative.
2. **Findings:** a table of non-compliant resources with resource name, type, resource group, owner tag and each failed rule with the reason ("costCenter: '12A4' doesn't match ^[0-9]{4}$"). Filters for subscription, resource group, rule and owner are kept in the URL. Group by owner to build fix lists.
3. **Fix commands:** for the current filter, generate commands to fix tags. Show Azure CLI (`az tag update --resource-id <id> --operation Merge --tags key=value`) and PowerShell (`Update-AzTag -ResourceId <id> -Tag @{key='value'} -Operation Merge`). Placeholders like `<choose-value>` are used where the right value can't be known. A **Copy** button copies them. The app **never runs** them.
4. **Rules:** create and edit tag rules, and preview how many resources would pass or fail before saving.
5. **Import:** paste or upload the JSON or CSV output of the Azure Resource Graph query shown on the page (`resources | project id, name, type, subscriptionId, resourceGroup, location, tags`). Show rows imported and skipped, then save a snapshot.

### Rules
- Tag keys match case-insensitively, but report wrong-case keys as a separate, lower-severity finding ("Environment should be environment").
- The app is read-only towards Azure.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Format numbers and dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

Run this in Azure Cloud Shell or with the Azure CLI, then paste the result into the **Import** page:

```bash
az graph query -q "resources | project id, name, type, subscriptionId, resourceGroup, location, tags" --first 1000 -o json
```

For live reads, ask:

> Add a live data provider that lists resources and their tags through the Azure Resource Manager connector for subscriptions I pick, using my own permissions. Keep the import as a fallback.

### Notes for whoever runs it
- Review generated fix commands before running them, and run them with your own Azure permissions.
- Azure Policy can enforce or inherit tags automatically; this app is for visibility and cleanup.

### Make it yours
- "Email each owner their fix list, and show me each email before sending."
- "Add an exceptions list with an expiry date per resource."
- "Track compliance per team over time as a leaderboard."
