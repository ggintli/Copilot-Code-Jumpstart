---
title: Incident & Runbook Board
persona: azure-professionals
level: intermediate
data: mock-first
connectors: [Azure DevOps, SharePoint, Microsoft Teams]
status: preview
---

# Incident & Runbook Board

Coordinate incidents with timelines, linked runbook checklists and status-update drafts. Keep runbooks fresh with review reminders and track response metrics.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/azure-professionals/incident-runbook-board/app` |

## What it does

| Page | What you get |
|---|---|
| Board | Active incidents by status and severity |
| Incident detail | Timeline, runbook checklists, status-update draft, post-incident review |
| Runbooks | Searchable library with "Needs review" after 90 days |
| Metrics | Counts, mean time to acknowledge and resolve, top services |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Incidents, timeline | `app/src/data/` | Azure DevOps work items and comments (`shared_visualstudioteamservices`, action) |
| Runbooks | `app/src/data/` | SharePoint list `Runbooks` (`shared_sharepointonline`, table) |
| Status posts | copy to clipboard | Microsoft Teams (`shared_teams`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [Azure DevOps connector](https://learn.microsoft.com/en-us/connectors/visualstudioteamservices/)
- [Microsoft Teams connector](https://learn.microsoft.com/en-us/connectors/teams/)
- The official [TaskManager sample](https://github.com/microsoft/Copilot-Managed-Runtime/tree/main/samples/TaskManager) shows a full Azure DevOps integration.
