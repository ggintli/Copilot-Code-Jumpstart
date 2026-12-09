---
title: Copilot Adoption & License Insights
persona: admins
level: intermediate
data: mock-first
connectors: [CSV import from the Microsoft Copilot usage report, Office 365 Users (optional)]
status: preview
---

# Copilot Adoption & License Insights

Turn the Microsoft Copilot usage report into adoption by department, idle licenses to review and champions to invite, without changing anything in your tenant.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/admins/adoption-license-insights/app` |

## What it does

| Page | What you get |
|---|---|
| Overview | Licensed vs active, active rate by department and app |
| Departments | Active rate and change vs the previous import |
| Idle licenses | Licensed users inactive for N days, with CSV export |
| Champions | The most consistently active users per department |
| Import | Usage report CSV plus an optional users CSV |

## Connect real data

| Collection | Mock | Real source |
|---|---|---|
| Usage records | `app/src/data/` | [Microsoft Copilot usage report](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage) export (Import page) |
| User profiles | `app/src/data/` | Users CSV, or Office 365 Users (`shared_office365users`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Responsible use

This app is for adoption and license allocation, not for judging individuals. Respect concealed names, and share it only with people entitled to see usage data.

## Learn more

- [Microsoft Copilot adoption](https://adoption.microsoft.com/en-us/copilot/)
- [Governance and security](../../../best-practices/governance-and-security.md)
