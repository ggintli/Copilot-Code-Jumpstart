---
title: Expense & Travel Request Calculator
persona: information-workers
level: beginner
data: mock-first
connectors: [SharePoint, Office 365 Users, Office 365 Outlook]
status: preview
---

# Expense & Travel Request Calculator

Estimate a trip's cost, see policy warnings as you type, and route the request for approval with a full history.

> The travel policy in this sample is **fictional**. Replace it with your own before use.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/information-workers/expense-travel-calculator/app` |

## What it does

| Page | What you get |
|---|---|
| New request | Live totals, automatic per-diem and hotel caps, policy warnings |
| My requests | Status and history of your requests |
| Approvals | Approve, request changes or reject, with comments |
| Policy | Tiers, caps, rates and city list |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Requests | `app/src/data/` | SharePoint list `Travel Requests` (`shared_sharepointonline`, table) |
| Policy | `app/src/data/` | SharePoint list `Travel Policy` (`shared_sharepointonline`, table) |
| Manager lookup | demo data | Office 365 Users (`shared_office365users`, action) |
| Approval email | none | Office 365 Outlook (`shared_office365`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [App quality checklist](../../../best-practices/app-quality-checklist.md)
