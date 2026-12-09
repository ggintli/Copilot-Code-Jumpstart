---
title: <App name>
persona: <admins | azure-professionals | citizen-developers | information-workers>
level: <beginner | intermediate | advanced>
data: <mock-first | live-only>
connectors: [<connector names used by the optional real-data step>]
status: <preview | prompt-only | archived>
---

# <App name>

<One-sentence description of the problem it solves and for whom.>

![Screenshot](screenshot.png)

## Use it

| Where you are | What to do |
|---|---|
| Copilot Code, with this repo as a project | Ask: **"Build the <App name> sample."** |
| Copilot Code, anywhere else | Paste the prompt from [PROMPT.md](PROMPT.md) after `/app` |
| Your own machine | In `samples/<persona>/<app>/app`: `npm install`, then `npm run dev` (when `app/` exists) |

## What it does

| Page | What you get |
|---|---|
| <Page> | <...> |

## Connect real data

The reference app reads and writes through `app/src/data/`. To use real data:

1. Copy `app/` into its own folder and register it: `npx ms app init --display-name "<App name>"`.
2. Add the connectors: `npx ms app add data-source --connector <api-id> --as <table|action>`.
3. Ask Copilot Code to replace the mock provider, using the follow-up prompt in [PROMPT.md](PROMPT.md#connect-real-data-optional).

See [Connect real data](../../../docs/getting-started/03-connect-real-data.md) for the full walkthrough.

| Collection | Mock data | Real connector |
|---|---|---|
| <collection> | `mock-data.ts` | <connector (api-id)> |

## Learn more

- <related best practice>
- <related Learn article>
