# Getting started

Four short steps take you from zero to a shared app. Each step works whether you start from a prompt card or from the reference source.

| Step | You will | Time to read |
|---|---|---|
| [1. Build your first app](01-first-app.md) | Paste a prompt card into Copilot Code and get a working app | 5 min |
| [2. Iterate and preview](02-iterate-and-preview.md) | Change the app by chatting, and check it in the preview | 5 min |
| [3. Connect real data](03-connect-real-data.md) | Swap sample data for SharePoint, Dataverse, Outlook and more | 10 min |
| [4. Publish and share](04-publish-and-share.md) | Deploy the app and share it with your team | 5 min |

## How it fits together

```mermaid
flowchart LR
  A[Prompt card<br/>or reference source] --> B[Copilot Code<br/>builds and previews]
  B --> C[Copilot Managed Runtime<br/>hosts the app]
  C --> D[People open it<br/>with their Microsoft 365 account]
  C --> E[Admins govern it<br/>in the Microsoft 365 admin center]
```

Every app you build in Copilot Code is a **Copilot Managed Runtime** app. It runs in a Microsoft-hosted environment, signs people in with Microsoft Entra, follows your tenant's governance policies, and appears in the admin inventory. See [What is Copilot Managed Runtime](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/overview).
