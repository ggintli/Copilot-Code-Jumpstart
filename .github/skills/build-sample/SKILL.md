---
name: build-sample
description: Build one of the Copilot Code Jumpstart sample apps from its prompt card, with sample data and a live preview. Use when the user asks to "build", "create", "try" or "show me" a sample or app from this repo (for example "Build the Team Project Tracker sample" or "Which samples are there for admins?").
---

# Build a jumpstart sample

## 1. Find the sample

- The catalog is `samples/README.md`. Persona pages are in `docs/personas/`. The Admin Mission Control tool is in `tools/admin-mission-control/`.
- If the user asks which samples exist, answer from the catalog: name, who it's for and one line about what it does. Then ask which one to build.
- If the request is ambiguous, offer the two or three closest matches as choices.

## 2. Read the prompt card

- Open the sample's `PROMPT.md`. The spec is everything between `## Prompt (copy from here)` and `## (end of prompt)`.
- Read **Before you start** and tell the user anything they need first (for example admin roles or a developer environment). Admin Mission Control uses live tenant data only and needs Global Admin or Power Platform Admin rights; confirm before building it.
- Treat the prompt as the specification. Don't drop requirements, and don't add features it doesn't ask for.

## 3. Build it in its own folder

- If Code's app-building flow (`/app`) is available in this session, use it with the prompt card as the request.
- Otherwise build the app in `my-apps/<sample-folder-name>/` at the repository root. That folder is git-ignored, so the user's app never ends up in the jumpstart's own commits.
- **Never** write into `samples/`, `tools/` or other repo content while building an app for a user.
- Use the Copilot Managed Runtime app format: React + TypeScript + Vite with `@microsoft/cmr-apps` and the `@microsoft/cmr-apps-vite-plugin` Vite plugin, like the official template at https://github.com/microsoft/Copilot-Managed-Runtime/tree/main/templates/vite8.
- Follow the prompt card's data rules: fictional sample data (`contoso.example`), stored in the browser, with all data access in `src/data/` and a **Reset sample data** button.
- Don't create `ms.config.json` or run `ms app init` inside this repository. To publish or connect real data, first move the app into its own project (see the `connect-real-data` skill).

## 4. Preview and hand over

- Start the dev server and open the app in the preview.
- Check the quality bar from the prompt card: loading, empty and error states, labelled controls, keyboard navigation.
- Tell the user what was built, then suggest two or three ideas from the card's **Make it yours** section, and that they can connect real data (see the `connect-real-data` skill).
- Don't publish until the user says "publish".
