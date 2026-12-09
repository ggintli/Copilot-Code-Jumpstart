---
title: Event & Training Registration
persona: citizen-developers
level: beginner
data: mock-first
connectors: [SharePoint, Office 365 Users, Office 365 Outlook]
status: preview
---

# Event & Training Registration

An event catalog with self-service registration, seat limits, automatic waitlist promotion, organizer check-in and CSV export.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/citizen-developers/event-registration/app` |

## What it does

| Page | What you get |
|---|---|
| Events | Cards with seats left, filters and search |
| Event detail | Register, join the waitlist or cancel |
| My registrations | Your events, with "Add to calendar" (.ics) |
| Organizer | Attendees, waitlist, check-in, CSV export, event editing |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Events | `app/src/data/` | SharePoint list `Events` (`shared_sharepointonline`, table) |
| Registrations | `app/src/data/` | SharePoint list `Event Registrations` (`shared_sharepointonline`, table) |
| Signed-in user | demo user | Office 365 Users (`shared_office365users`, action) |
| Confirmation email (optional) | none | Office 365 Outlook (`shared_office365`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [App quality checklist](../../../best-practices/app-quality-checklist.md)
- [Office 365 Outlook connector](https://learn.microsoft.com/en-us/connectors/office365/)
