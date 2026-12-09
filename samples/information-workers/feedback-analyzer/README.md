---
title: Customer Feedback Analyzer
persona: information-workers
level: intermediate
data: mock-first
connectors: [Excel Online (Business)]
status: preview
---

# Customer Feedback Analyzer

Import customer feedback from CSV, tag themes and sentiment with transparent, editable rules, and explore trends with filters that apply everywhere.

## Two ways to use it

| | Recreate it with Copilot Code | Run the reference source |
|---|---|---|
| Best for | Learning, customizing, your own variant | Seeing the finished result, starting from working code |
| How | Paste the prompt in [PROMPT.md](PROMPT.md) into the Code tab after `/app` | `npm run dev -w samples/information-workers/feedback-analyzer/app` |

## What it does

| Page | What you get |
|---|---|
| Dashboard | Sentiment over time, top themes, sources; filters in the URL |
| Explore | Search and filter items; override themes and sentiment |
| Import | CSV upload with column mapping and preview |
| Themes | Keyword rules with match counts and a preview before saving |

## Connect real data

| Collection | Mock | Real connector (api-id) |
|---|---|---|
| Feedback items | `app/src/data/` | Excel table `Feedback` (`shared_excelonlinebusiness`, action) |
| Theme rules | `app/src/data/` | Excel table `Themes` (`shared_excelonlinebusiness`, action) |

Follow-up prompt: see [PROMPT.md](PROMPT.md#connect-real-data-optional).

## Learn more

- [Excel Online (Business) connector](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)
- [Prompting for apps](../../../best-practices/prompting-for-apps.md)
