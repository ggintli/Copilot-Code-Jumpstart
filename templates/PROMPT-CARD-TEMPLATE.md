# <App name>
## Reusable build prompt

**Who this is for:** <persona and role, for example "Team leads who track small projects in spreadsheets">.

**What you get:** <one or two sentences describing the finished app and the problem it solves>.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- <licenses or roles, if any>
- <environment, for example "A developer environment for Copilot Managed Runtime apps">
- <connectors, only if the prompt uses live data>

---

## Prompt (copy from here)

Build an app called **"<App name>"** for <audience>. <One paragraph: the job the app does.>

### Data
<Describe the entities and fields. For mock-first samples, include the rules below.>

- Start with realistic, **fictional** sample data (people at `contoso.example`). Seed it on first run and keep changes in browser storage, so the app works with no setup.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **<Page>:** <what it shows, filters, actions>.
2. **<Page>:** <...>

### Actions
- <Action>: <what it does, validation, confirmation>.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Format numbers with thousands separators and dates in the user's locale.
- Ask for confirmation before deleting or overwriting anything.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)
<Which connector replaces which mock collection, and a follow-up prompt to paste, for example:>

> Replace the mock provider for <collection> with the <connector> connector. Keep the same fields. Show a clear message if the connection fails.

### Notes for whoever runs it
- <known limits, permissions, things to test first>

### Make it yours
- <two or three variations people can ask for>
