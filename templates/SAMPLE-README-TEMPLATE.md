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

![Screenshot](./screenshot.png)

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Copy the prompt in [PROMPT.md](./PROMPT.md) into the Code tab after `/app` | See [Run the reference source](#run-the-reference-source) |

## What it does

| Page | What you get |
|---|---|
| <Page> | <...> |

## Run the reference source

```bash
npm install
npm run dev -w samples/<persona>/<app>/app
```

The app starts with fictional sample data stored in your browser. Use **Reset sample data** in the app to start over.

## Connect real data

The reference app reads and writes through `app/src/data/`. To use real data:

1. Copy `app/` into its own folder and register it: `npx ms app init --display-name "<App name>"`.
2. Add the connectors: `npx ms app add data-source --connector <api-id> --as <table|action>`.
3. Ask Copilot Code to replace the mock provider, using the follow-up prompt in [PROMPT.md](./PROMPT.md#connect-real-data-optional).

See [Connect real data](../../../getting-started/03-connect-real-data.md) for the full walkthrough.

| Collection | Mock data | Real connector |
|---|---|---|
| <collection> | `mock-data.ts` | <connector (api-id)> |

## Learn more

- <related best practice>
- <related Learn article>
