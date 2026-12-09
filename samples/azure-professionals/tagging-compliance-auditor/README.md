---
title: Tagging & Compliance Auditor
persona: azure-professionals
level: intermediate
data: mock-first
connectors: [Azure Resource Graph export, Azure Resource Manager (optional)]
status: preview
---

# Tagging & Compliance Auditor

Check Azure resource tags against your tagging standard, build fix lists per owner, and generate ready-to-review Azure CLI and PowerShell commands. Read-only towards Azure.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/azure-professionals/tagging-compliance-auditor/app` |

## What it does

| Page | What you get |
|---|---|
| Overview | Compliance % overall, by subscription and by rule, plus the trend |
| Findings | Non-compliant resources with the exact reason, grouped by owner |
| Fix commands | Copy-ready `az tag update` and `Update-AzTag` commands (never run by the app) |
| Rules | Required tags, allowed values, patterns, with a preview before saving |
| Import | Paste Azure Resource Graph results |

## Connect real data

```bash
az graph query -q "resources | project id, name, type, subscriptionId, resourceGroup, location, tags" --first 1000 -o json
```

| Collection | Mock | Real source |
|---|---|---|
| Resources | `app/src/data/` | [Azure Resource Graph](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview) query output (Import page), or [Azure Resource Manager](https://learn.microsoft.com/en-us/connectors/arm/) (`shared_arm`) |
| Rules, snapshots | `app/src/data/` | Browser storage, or a SharePoint list for a shared team view |

## Learn more

- [Use tags to organize Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
- [Azure Review Checklists](https://github.com/Azure/review-checklists)
