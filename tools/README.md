# Tools

Helper tools for admins and pros. They use **live tenant data**, unlike the samples, and need the right admin roles.

| Tool | For | What it does | Status |
|---|---|---|---|
| [Admin Mission Control](admin-mission-control/) | Global Admins, Power Platform Admins | One dashboard for Copilot Managed Runtime apps, environments, Copilot Credits, storage, connections and data policies, with safe, reversible admin actions | Prompt card (reference source coming) |

## Safety rules for every tool

- Read-only by default. Every write is **reversible**, **confirmed in the UI** and **read back** after saving.
- No deletes and no irreversible actions.
- Data is shown with the signed-in admin's own permissions. Sharing a tool doesn't give anyone else access to tenant data.
- Test write actions on non-production items first.
