---
title: Azure Cost Explorer
persona: azure-professionals
level: intermediate
data: mock-first
connectors: [CSV import from Cost Management, Azure Resource Manager (optional)]
status: preview
---

# Azure Cost Explorer

A shareable Azure cost dashboard for team leads: breakdowns by service, resource group and tag, budgets with alerts, anomaly detection and untagged spend.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/azure-professionals/azure-cost-explorer/app` |

## What it does

| Page | What you get |
|---|---|
| Overview | Month-to-date, change vs last month, simple forecast, budgets at risk |
| Breakdown | Group by service, resource group, subscription, location or tag; drill down |
| Budgets | Progress with exact numbers and text status labels |
| Anomalies | Spikes above 2 standard deviations, with the resources behind them |
| Untagged spend | Spend missing required tags, with CSV export |
| Import | Upload a Cost Management CSV export |

## Connect real data

| Collection | Mock | Real source |
|---|---|---|
| Cost records | `app/src/data/` | CSV from a [Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management) export (Import page), or [Azure Resource Manager](https://learn.microsoft.com/en-us/connectors/arm/) (`shared_arm`) |
| Budgets | `app/src/data/` | Browser storage, or a SharePoint list for a shared team view |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [Use tags to organize Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
