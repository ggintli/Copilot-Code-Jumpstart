# Customer Feedback Analyzer
## Reusable build prompt

**Who this is for:** Product, customer success, marketing and support teams who collect feedback from surveys, emails and events, and need to turn it into themes.

**What you get:** Import feedback from a CSV, tag it automatically with transparent, editable theme rules, and explore sentiment and themes over time.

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

Build an app called **"Customer Feedback Analyzer"** for a product team that collects customer feedback from surveys, support tickets, emails and events. It helps us find the top themes and see whether sentiment is improving.

### Data
- **Feedback item:** id, date, source (Survey, Support, Email, Event, Review), customer segment (Enterprise, Mid-market, Small business), product area, rating (1–5, optional), text, themes (list), sentiment (Positive, Neutral, Negative), "tagged by" (Rules or a person's name).
- **Theme rule:** theme name, keywords and phrases, color, active.
- Start with realistic, **fictional** sample data: about 300 feedback items over the last 6 months, for a fictional product "Contoso Planner", across sources and segments, plus 8 theme rules (for example Performance, Pricing, Onboarding, Mobile, Integrations, Support quality, Reporting, Accessibility). Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Tagging (transparent, no AI calls)
- **Themes:** an item gets every active theme whose keywords appear in its text (case-insensitive, whole words or phrases).
- **Sentiment:** from the rating when present (4–5 Positive, 3 Neutral, 1–2 Negative); otherwise from a small, editable list of positive and negative words.
- People can override themes and sentiment on any item; overrides show "tagged by <name>" and are never changed by re-running rules.

### Pages
1. **Dashboard:** cards for total items, % negative, average rating, and items this month vs last month. Charts: sentiment over time (by month, stacked), top themes (bar, with negative share), and feedback by source. Filters for date range, source, segment and product area are kept in the URL and apply to every chart. Every chart has a text or table alternative.
2. **Explore:** searchable, filterable list of feedback items with theme chips and sentiment labels. Clicking a theme or chart bar opens Explore with that filter. Edit themes and sentiment inline.
3. **Import:** upload or paste a CSV, map its columns to the fields above, preview the first 20 rows, then import. Show how many rows were imported, skipped (with reasons) and tagged.
4. **Themes:** manage theme rules, show how many items each rule matches, and **preview** the effect of a change before saving. A "Re-run rules" button re-tags every item that isn't manually overridden.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons. Charts aren't the only way to read the data.
- Responsive layout. Format numbers and dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

> Read feedback items from the table "Feedback" in an Excel file in OneDrive or SharePoint that I'll pick, using the Excel Online (Business) connector, and keep theme rules in a second table "Themes" in the same file. Keep the same fields and UI. Show a clear message if the table is missing a column.

### Notes for whoever runs it
- Rule-based tagging is predictable and explainable. It's a good baseline before considering AI-based classification.
- Remove personal data (names, emails, phone numbers) from feedback text before importing.

### Make it yours
- "Add a 'Quotes' view that picks the 5 most representative comments per theme."
- "Compare two date ranges side by side."
- "Export a one-page summary per theme for a leadership readout."
