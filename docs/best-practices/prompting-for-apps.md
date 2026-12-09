# Prompting for apps

A good app prompt reads like a short spec: who it's for, what data it uses, which pages it has, what actions people take, and how good it must be. The prompt cards in this repo all follow that shape. Start from the [template](../../.github/templates/PROMPT-CARD-TEMPLATE.md).

## The five parts of a great app prompt

| Part | Why it matters | Example |
|---|---|---|
| **Audience and job** | Sets tone, density and defaults | "for team leads who track 5–20 small projects" |
| **Data** | Prevents invented fields and broken relations | "A task has title, owner, due date, status (Not started, In progress, Blocked, Done)" |
| **Pages** | Gives Copilot a navigation plan | "1. Board 2. My tasks 3. Project detail" |
| **Actions and rules** | Makes behavior explicit | "Blocked tasks need a reason. Ask before deleting." |
| **Quality bar** | Raises the floor for every page | "Loading, empty and error states; keyboard accessible" |

## Habits that save time

- **Start with sample data.** Ask for realistic, fictional data so you can judge the UX before connecting anything real.
- **Ask for one data module.** "Put all data access behind `src/data/`" keeps real-data changes small and safe later.
- **Name the facts Copilot can't know.** API quirks, limits and field meanings belong in the prompt. The [Admin Mission Control](../../tools/admin-mission-control/) card is a good example.
- **Say what not to do.** "No sample data", "No deletes", "Don't publish until I say 'publish'".
- **Ask for honesty in the UI.** "When something isn't available, say why instead of showing empty data."
- **Iterate in small steps.** One change per message is easier to check and undo.
- **Review the plan.** Copilot proposes a plan before building, and that's the cheapest moment to fix a misunderstanding.

## Reusable quality-bar block

Paste this at the end of any prompt:

```text
### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons.
- Responsive layout. Format numbers with thousands separators and dates in the user's locale.
- Ask for confirmation before deleting or overwriting anything.
- Don't publish until I say "publish".
```

## Avoid

- Pasting secrets, keys or personal data into a prompt.
- Asking the app to call arbitrary external URLs. The runtime's content security policy blocks unapproved network requests; use connectors instead.
- Huge prompts that mix five apps. Build the core, then extend.
