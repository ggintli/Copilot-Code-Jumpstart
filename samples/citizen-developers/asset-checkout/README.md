---
title: Asset Check-in/out
persona: citizen-developers
level: intermediate
data: mock-first
connectors: [Microsoft Dataverse, SharePoint, Office 365 Users]
status: preview
---

# Asset Check-in/out

An equipment register with scan-to-find (barcode or QR), check-out and check-in, overdue tracking and per-asset history. Built mobile-first for use at the shelf.

## Use it

| Where you are | What to do |
|---|---|
| Copilot Code, with this repo as a project | Ask: **"Build the Asset Check-in/out sample."** |
| Copilot Code, anywhere else | Paste the prompt from [PROMPT.md](PROMPT.md) after `/app` |
| Your own machine | Reference source is coming. Until then, use the prompt card. |

## What it does

| Page | What you get |
|---|---|
| Scan | Camera scan with a manual fallback that always works |
| Assets | Filterable register with status and borrower |
| Asset detail | Check out, check in, repair, retire; loan history |
| Overdue | Late loans with a copy-ready reminder |
| Dashboard | Status counts, utilization, most borrowed |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Assets | `app/src/data/` | Dataverse table `Asset` (`shared_commondataserviceforapps`, table) or SharePoint list |
| Loans | `app/src/data/` | Dataverse table `Asset Loan` or SharePoint list |
| Signed-in user | demo user | Office 365 Users (`shared_office365users`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [Data and connectors](../../../docs/best-practices/data-and-connectors.md): choosing SharePoint vs Dataverse
- [Microsoft Dataverse connector](https://learn.microsoft.com/en-us/connectors/commondataserviceforapps/)
