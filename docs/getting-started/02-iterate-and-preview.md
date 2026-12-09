# 2. Iterate and preview

The fastest way to a great app is many small, specific requests in the same session.

## Good follow-up requests

| Instead of | Try |
|---|---|
| "Make it better" | "On the Tasks page, add a filter for owner and remember it in the URL." |
| "Fix the bug" | "Saving a task with no due date shows a blank error. Show 'Due date is required' under the field instead." |
| "Make it look nicer" | "Use a compact table with sticky headers, and show overdue dates in red with an 'Overdue' label." |

## Check your work in the preview

- Click through every page, including empty states: delete all sample items and check what you see.
- Use only the keyboard: Tab through the page and make sure you can reach and use every control.
- Make the window narrow to check the mobile layout.
- Use **Reset sample data** (every sample in this repo has one) to start over.

## Keep control

- Ask Copilot to **explain** a change before making a large one: "What would you change to add approvals? Don't change code yet."
- Ask for **one thing at a time** when something breaks.
- If a change goes wrong, ask Copilot to undo it, or start a new session from the prompt card.

## Working with the reference source instead

From the sample's `app/` folder:

```bash
cd samples/<persona>/<app>/app
npm install
npm run dev
```

Open the printed `Local:` URL. Edit files under `app/src/` and the page reloads.

## Next

[3. Connect real data →](03-connect-real-data.md)
