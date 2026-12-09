# App quality checklist

Use this before you share an app beyond yourself. Every sample in this repo meets it.

## Works for real people

- [ ] Every page has a **loading**, **empty** and **error** state, and none of them is a blank screen.
- [ ] Errors say what happened and what to do next, with technical details in an expandable section, not a raw error blob.
- [ ] When data isn't available (permissions, API limits), the UI **says why** instead of showing zeros.
- [ ] Destructive or overwriting actions ask for confirmation.
- [ ] Writes are **read back** after saving, and a mismatch is shown as a failure.

## Accessible

- [ ] Every input has a visible label.
- [ ] Icon-only buttons have screen-reader text.
- [ ] Everything works with the keyboard alone, with a visible focus indicator.
- [ ] Dialogs trap focus and close with Esc.
- [ ] Status isn't shown by color alone; add a text label too.
- [ ] Text contrast is readable in light and dark themes.

## Clear

- [ ] Numbers use thousands separators; sizes show units; dates use the user's locale.
- [ ] People are shown by display name, not by ID.
- [ ] Filters are kept in the URL so views can be shared.
- [ ] Tables have headers and can be sorted where it helps.

## Safe

- [ ] No secrets, keys, tenant IDs or environment IDs in code or prompts.
- [ ] Data comes through connectors, not hard-coded external URLs.
- [ ] Data access lives in one module (`src/data/`).
- [ ] Sample data is fictional.
- [ ] Sharing the app doesn't imply sharing data access; the README explains which permissions people need.
