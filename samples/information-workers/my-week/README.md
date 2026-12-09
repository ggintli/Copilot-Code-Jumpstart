---
title: My Week
persona: information-workers
level: beginner
data: mock-first
connectors: [Office 365 Outlook, Office 365 Users]
status: preview
---

# My Week

A weekly agenda with meeting prep notes, checklists, attendee context and action items, plus a copy-ready weekly summary.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/information-workers/my-week/app` |

## What it does

| Page | What you get |
|---|---|
| This week | Agenda by day, prep status and meeting load |
| Meeting prep | Agenda, attendees, notes, checklist, actions |
| Action items | Mine and others, with overdue items first |
| Weekly summary | Text summary with a Copy button |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Meetings | `app/src/data/` | Office 365 Outlook (`shared_office365`, action) |
| Attendee details | `app/src/data/` | Office 365 Users (`shared_office365users`, action) |
| Prep notes, action items | browser storage | Keep in browser, or SharePoint / OneDrive |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [Office 365 Outlook connector](https://learn.microsoft.com/en-us/connectors/office365/)
- [Office 365 Users connector](https://learn.microsoft.com/en-us/connectors/office365users/)
