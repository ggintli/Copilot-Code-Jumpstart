---
name: create-prompt-card
description: Turn an app idea, or an app the user already built, into a reusable prompt card and sample entry for the Copilot Code Jumpstart. Use when the user asks to "write a prompt card", "turn my idea/app into a prompt", "add a sample to this repo" or "contribute a sample".
---

# Create a prompt card

## 1. Gather the essentials

Ask only for what's missing, one question at a time:

- **Persona:** admins, azure-professionals, citizen-developers or information-workers.
- **Audience and job:** who uses it, and what problem it solves.
- **Data:** entities and fields, and which connector a real version would use.
- **Pages and actions:** what people see and do, plus rules such as validation and confirmations.

If the user already built the app, read its source to fill these in, and describe what it does rather than how it's coded.

## 2. Write the card

- Copy `.github/templates/PROMPT-CARD-TEMPLATE.md` to `samples/<persona>/<kebab-name>/PROMPT.md` and fill every section.
- Keep the standard data rules: fictional data at `contoso.example`, browser storage, all data access in `src/data/`, a **Reset sample data** button.
- Keep the standard quality bar block and the line "Don't publish until I say 'publish'."
- Spell out facts Copilot can't guess (API limits, field meanings), and say what not to do.
- Use plain, friendly English with short sentences.

## 3. Write the sample README

- Copy `.github/templates/SAMPLE-README-TEMPLATE.md` to `samples/<persona>/<kebab-name>/README.md` and fill in the front matter (`status: prompt-only` until reference source exists).
- Add the sample to the table in `samples/README.md` and to its page in `docs/personas/`.

## 4. Check before finishing

- No customer names, internal links, tenant/environment/app IDs or secrets. Link only to public sources.
- Offer to test the card: build it with the `build-sample` skill and compare the result with the card.
- Point the user to `CONTRIBUTING.md` for opening a pull request.
