# Contributing

Thank you for helping other people get more out of Copilot Code! Contributions of new sample apps, prompt cards, tools, best practices and links are all welcome.

## What we accept

| Contribution | Where it goes | Must include |
|---|---|---|
| Sample app | `samples/<persona>/<app-name>/` | `README.md`, `PROMPT.md`, and `app/` reference source |
| Prompt card only (idea stage) | `samples/<persona>/<app-name>/` | `README.md` with `status: prompt-only`, plus `PROMPT.md` |
| Admin or pro tool | `tools/<tool-name>/` | `README.md` and `PROMPT.md`; source optional |
| Best practice | `docs/best-practices/` | Public sources and links for every factual claim |
| Link | `docs/helpful-resources.md` | A public, working URL and the persona it helps |

Personas are `admins`, `azure-professionals`, `citizen-developers` and `information-workers`.

## How to add a sample

> **Tip:** open this repo as a project in Copilot Code and ask *"Turn my app idea into a prompt card for this repo."* The `create-prompt-card` skill in `.github/skills/` walks through the steps below for you.

1. Copy [`.github/templates/SAMPLE-README-TEMPLATE.md`](templates/SAMPLE-README-TEMPLATE.md) to `samples/<persona>/<app-name>/README.md` and fill in the front matter.
2. Copy [`.github/templates/PROMPT-CARD-TEMPLATE.md`](templates/PROMPT-CARD-TEMPLATE.md) to `PROMPT.md` and write the prompt.
3. Build the app **in Copilot Code from your own prompt card**, then copy the result into `app/`. If the prompt doesn't reproduce the app, improve the prompt.
4. Make sure `npm run build` passes in your `app/` folder and that the app runs with mock data on a fresh clone. Don't add `ms.config.json` or `generated/`.
5. Add the sample to the catalog table in [`samples/README.md`](../samples/README.md) and to its persona page in [`docs/personas/`](../docs/personas/).
6. Open a pull request using the template.

## Quality bar for every sample

- Runs on a fresh clone with **mock data** and no tenant setup.
- Keeps data access behind `src/data/`, so switching to real connectors changes one place.
- Has loading, empty and error states. Labels every control. Supports keyboard navigation.
- Uses fictional data only (`contoso.example`, `fabrikam.example`).
- Contains no secrets, tenant/environment/app IDs or customer names.
- Writes, if any, are confirmed in the UI, reversible and read back after saving.

## Public-content rules

This is a public repository. Only link to public sources (Microsoft Learn, public GitHub, public blogs). Do not include internal links, customer names, NDA material, internal roadmaps or unreleased numbers.

## Contributor License Agreement

Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit [https://cla.opensource.microsoft.com](https://cla.opensource.microsoft.com). When you submit a pull request, a CLA bot will determine whether you need to provide a CLA and decorate the PR appropriately.

This project has adopted the [Microsoft Open Source Code of Conduct](CODE_OF_CONDUCT.md).
