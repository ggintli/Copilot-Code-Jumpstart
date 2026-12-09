---
title: Team Project Tracker
persona: citizen-developers
level: beginner
data: mock-first
connectors: [SharePoint, Office 365 Users]
status: preview
---

# Team Project Tracker

A board and task tracker for team leads who run small projects in spreadsheets: owners, due dates, blockers and progress in one place.

**A great first app.** It uses every pattern in this repo without any setup.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/citizen-developers/team-project-tracker/app` |

## What it does

| Page | What you get |
|---|---|
| Board | Tasks by status; drag and drop or keyboard "Move to…"; filters in the URL |
| My tasks | Your tasks grouped as Overdue, This week, Later, Done |
| Projects | Progress, blocked and overdue counts per project |
| Project detail | Status, progress bar and the project's task table |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Projects | `app/src/data/` | SharePoint list `Projects` (`shared_sharepointonline`, table) |
| Tasks | `app/src/data/` | SharePoint list `Project Tasks` (`shared_sharepointonline`, table) |
| People | `app/src/data/` | Office 365 Users (`shared_office365users`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional). Full walkthrough: [Connect real data](../../../getting-started/03-connect-real-data.md).

## Learn more

- [Prompting for apps](../../../best-practices/prompting-for-apps.md)
- [SharePoint connector](https://learn.microsoft.com/en-us/connectors/sharepointonline/)
