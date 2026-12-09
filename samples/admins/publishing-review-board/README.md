---
title: App & Agent Publishing Review Board
persona: admins
level: intermediate
data: mock-first
connectors: [SharePoint, Office 365 Users, Microsoft Teams]
status: preview
---

# App & Agent Publishing Review Board

An intake and review workflow for apps and agents before wide sharing: guided submission, a transparent risk score, a reviewer checklist, decisions and a full audit trail.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/admins/publishing-review-board/app` |

## What it does

| Page | What you get |
|---|---|
| Submit | 3-step form with a live risk score that explains itself |
| My requests | Status, risk and reviewer comments |
| Queue | Requests by status and risk, with days waiting |
| Review | Risk breakdown, checklist and decision |
| Dashboard | Throughput, time to decision and top connectors |
| Rules | Editable risk rules with a rescoring preview |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Requests, rules, checklist, audit | `app/src/data/` | SharePoint lists (`shared_sharepointonline`, table) |
| People | demo users | Office 365 Users (`shared_office365users`, action) |
| Decision notifications | none | Microsoft Teams (`shared_teams`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [Governance and security](../../../best-practices/governance-and-security.md)
- [Data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)
