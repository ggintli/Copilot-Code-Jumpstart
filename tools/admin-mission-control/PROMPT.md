# Copilot Managed Runtime – Admin Mission Control
## Reusable build prompt

**Who this is for:** Global Admins or Power Platform Admins who want to build the same app in their own tenant.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. When Copilot asks, approve the admin connections. You need an account with tenant admin rights.

**Before you start, you need:**
- An account with Global Admin or Power Platform Admin rights. Without them, most tenant-wide reads return 403.
- A developer environment for App Builder. Copilot creates the app there.
- Permission to create connections to these admin connectors:
  - Power Platform for Admins
  - Power Platform for Admins V2
  - Power Apps for Admins
  - Power Automate for Admins
  - Office 365 Users

---

## Prompt (copy from here)

Build an App Builder (Managed) app called **"Copilot Managed Runtime – Admin Mission Control"** for Global Admins. It must show **live tenant data only**. Use no sample data.

### Data sources

Bind these connectors and verify a live read from each one before calling anything working:

| Connector | Used for |
|---|---|
| Power Platform for Admins (BAP, api-version 2020-10-01) | Environments, environment capacity (Database / File / Log / FinOps, rated consumption, add-ons), tenant capacity and license entitlements, DLP policies |
| Power Platform for Admins V2 (2022-03-01-preview; inventory 2024-10-01) | **Resource inventory (QueryResources)**, Copilot Credits / licensing, Copilot Studio agent controls, Advisor recommendations, storage warnings, connector metadata, DLP policy V2 read/update |
| Power Apps for Admins (2016-11-01) | Connections, connection role assignments, custom connectors |
| Power Automate for Admins | Flow details |
| Office 365 Users | Owner names, people picker (SearchUserV2) |

**Important technical facts. Follow them exactly.**

**Managed Apps**
- Managed Apps are the new Copilot Managed Runtime apps, not classic Power Apps. The classic admin endpoints and V2 Get_AdminApp return 404 for them. Read them **only from the inventory API** (QueryResources):
  - `type = microsoft.powerapps/apps` with `subType = microsoftApp` (Managed app) or `appBuilderApp`;
  - `microsoft.powerapps/codeapps` (`byocApp`) for Code apps.
- Also read these inventory types:
  - `canvasapps`;
  - `modeldrivenapps`;
  - `microsoft.copilotstudio/agents`;
  - `microsoft.powerautomate/cloudflows`;
  - `agentflows`.
- To filter by environment, add an `extend` clause with `environmentId = tostring(properties.environmentId)`, then a `where … in~` clause.
- To get counts, use `summarize` by `[environmentId, type, subType]`.
- The default environment id is `Default-<tenantGuid>`. Compare environment ids case-insensitively.
- Managed-app properties to show: npmPackages, hasCustomMiddleTier, createdBy, lastModifiedBy, created and modified dates.
- Agent properties to show:
  - model and orchestration;
  - component counts (knowledge, topics, tools, connected agents);
  - distinct flows;
  - channels;
  - authentication;
  - sharedWithViewers.
- Flow properties to show: status, trigger name, trigger type.
- The inventory does **not** report connector usage for Code apps. Show "Not reported", not 0.
- Inventory changes appear within about 15 minutes.
- The exact connection bound to a Managed app is not exposed. Show **the connections of the same connectors in the same environment**, and say so in the UI.

**Copilot Credits**
- Tenant level: GetEntitlement("MCSMessages") gives entitled, allocated, consumed (month to date) and available credits.
- Per environment: GetManyEnvironmentEntitlements, one call per environment, at most 6 in parallel. Filtering on entitlementId fails, so filter on the client.
- Other currencies: ListCurrencyReports.
- Per-app credit consumption is **not** available, because the resource-level endpoints return 403. Show credits per environment and say that in the UI.
- `availableQuantity` is the prepaid credits **not yet allocated** to any environment, not what is left after consumption. Label it "Not yet allocated".
- Consumption is counted per calendar month.
- Prepaid credits are consumed by Copilot Studio agents, agent flows, AI prompts in Power Apps and Power Automate (when no AI Builder credits are left) and building apps in Copilot Studio. **Running** Copilot Managed Runtime apps is covered by a Power Apps Premium license or else billed to a Microsoft 365 admin center spending policy. That spend is **not** in the Power Platform report; say so on the Credits page.
- TenantPool rule: when on, an environment keeps running on unallocated tenant credits after its allocation is used up. When off, it is capped at its allocation unless pay-as-you-go is set up. Environments without any allocation configuration draw from the tenant by default. If an environment group rule controls it, the update fails with `TenantPoolLockedByPolicy`; show a clear message.

**Storage**
- Tenant capacity has 16 capacity types with entitlements and paid/trial license seats.
- Environment capacity comes from BAP with `$expand=properties.capacity,properties.addons`.
- Warning thresholds come from ListStorageWarnings.
- Developer, trial, Teams and support environments **don't count** toward tenant capacity. Never show their use as "% of tenant"; mark them "doesn't count toward tenant capacity". The default environment includes 3 GB database, 3 GB file and 1 GB log.
- Capacity is measured about once a day. Above 100%, the tenant is restricted: creating, copying and restoring environments is blocked.

### Layout and navigation

- Use a left sidebar with these items:
  - Overview
  - Managed apps
  - Copilot Credits
  - Storage
  - Environments
  - Governance
- Detail routes are hidden from the nav:
  - `/managed-apps/:appId`
  - `/environments/:envId`
- Every page is **full width**. Do not use a centred max-width container.
- Each page has a page header, panels with titles, and loading, empty and error states.
- Tables use proper headers and are keyboard accessible.
- Filters are stored in URL parameters.

### Pages

1. **Overview** (top to bottom):
   - A health card row: Managed apps, environments, Copilot Credits used %, storage used %, policies.
   - **Recently changed Managed apps.** A compact table with:
     - app name (links to the detail page);
     - environment;
     - connector **count**;
     - Copilot Credits bar;
     - environment storage;
     - modified date.
   - **Needs attention**, next to the recent apps table: broken connections, storage warnings, credit thresholds, Advisor recommendations.
   - A combined **Storage** panel.
   - A **Tenant inventory** reference: counts per resource type.

2. **Managed apps** (full-width table):
   - Filters: kind (Managed / App Builder / Code app), search and environment.
   - Columns:
     - name;
     - kind;
     - environment;
     - **Connectors**, shown as a number, with the connector names in a tooltip;
     - **Copilot Credits** as a CreditBar;
     - **Storage** of the environment;
     - owner;
     - modified date.
   - Each row links to the detail page.

3. **Managed app detail** (`/managed-apps/:appId`), with these tabs:
   - **Overview:** facts (id, environment link, kind, owner, created/modified, custom middle tier).
   - **Connections:** a card per connector with:
     - icon, tier and publisher from GetConnectorById;
     - DLP group badge;
     - the connections in that environment (status, owner, created, shared with);
     - an expandable access list from the connection role assignments.
   - **Storage:** the environment's Database / File / Log capacity as usage meters.
   - **Packages:** the npm packages.
   - A **Copilot Credits** panel for the environment.
   - **Connection error formatting:** never show the raw error blob. Show a one-line summary and an "Error details" expander with:
     - cause;
     - timestamp;
     - correlation id;
     - a suggested fix;
     - the full message in monospace.

4. **Copilot Credits:**
   - Tenant MCSMessages entitlement cards (entitled, allocated, consumed, available).
   - A per-environment table: environment (link), allocated, consumed, a CreditBar, and Managed and Code app counts.
   - An other-currencies table.
   - **CreditBar:** a 0–100% bar with the exact number next to it ("1,234 / 10,000 · 12%"). The base is the environment allocation, or the tenant prepaid amount if there is no allocation. Colours: green under 60%, amber 60–90%, red 90% and above.

5. **Storage:**
   - Tenant capacity cards.
   - A license entitlement breakdown.
   - Warning thresholds.
   - A per-environment table: Database / File / Log usage, plus Apps, Agents and Flows counts. Environment names link to `/environments/:id?tab=storage`.

6. **Environments:**
   - Table with type, region, state and counts (Managed apps, All apps, Agents, Flows). Rows link to the detail page.
   - **Environment detail** has tiles and these tabs:
     - **Apps, agents & flows:** item-level tables. Agents show model, orchestration, knowledge/topics/tools/connected agents, channels and auth. Flows show status and trigger.
     - **Storage & credits**
     - **Connections:** with a "Not connected" filter.
     - **Custom connectors**
     - **Data policies**

7. **Governance:**
   - A DLP policies table.
   - Advisor recommendations. Clicking one opens a side sheet listing the affected resources (GetRecommendationResources).
   - A **Connector data groups** tool: search a connector and see its group in each policy.

### Admin actions (reversible only)

Rules for every action:
- Use a mutation with no automatic retry. Never put a write in a query hook.
- Ask for confirmation in an in-app dialog before the write.
- **Read the change back** after the write. If the read-back doesn't match, show it as a failure.
- Show a toast with the result.
- Refresh the affected queries.

Actions:
1. **Agents** (environment detail, agents table, row menu):
   - Quarantine or release with SetBotAsQuarantined / SetBotAsUnquarantined; read back with GetBotQuarantineStatus. Quarantine blocks end users on every channel; makers can still test the agent in Copilot Studio. Classic chatbots return 405.
   - **Reassign owner** using a people picker (Office 365 Users) and ReassignCopilotAgent with `{NewOwnerAadUserId}`. The new owner gets maker permissions in the environment, and the old owner loses access.
2. **Connections** (access list):
   - Share with a user as CanView, CanViewWithShare or CanEdit, without notification.
   - Remove a role assignment.
   - Both use Edit_AdminConnectionRoleAssignment with `{put:[…]}` or `{delete:[{id}]}`; read back the role assignments.
3. **Copilot Credits settings** (per environment, "Edit credits"):
   - Change the MCSMessages allocation.
   - Turn the "use tenant pool" rule on or off.
   - Turn the alert threshold on or off and set it (default 80%).
   - Use UpdateAllocationsByEnvironment (PATCH). Keep the other currencies, and any other Copilot Credits enforcement rules, unchanged. Read back with GetAllocationsByEnvironment.
4. **DLP data group move** (app detail connector card menu, and the Governance tool):
   - Move a connector between Business, Non-business and Blocked in a chosen policy.
   - Get the policy with GetPolicyV2, move the entry between `connectorGroups`, then send the **whole** policy object back with UpdatePolicyV2 (including the etag) so no other settings are lost. Read back.
   - Warn in the confirmation that flows which now break the policy are suspended within minutes and must be turned on again by their makers.
   - Disable "Blocked" for connectors in ListUnblockableConnectors.
5. **Advisor:** read-only drill-down only. The tenant is scanned weekly, with full details only for Managed Environments; say so in the panel. The connector doesn't expose the action names or schemas needed to run a fix, so say so.

No deletes and no irreversible actions.

### Quality bar

- Everything shown must come from a verified live read.
- When something is not available (per-app credits, the exact connection bound to an app), the UI says why instead of showing empty data.
- Format numbers with thousands separators. Show sizes in MB or GB, and in KB for values under 1 MB.
- Show owners by display name, not GUID.
- Accessible: labelled controls, sr-only text for icon-only values, keyboard-navigable menus and dialogs.
- Don't publish changes after the first version until I say "publish".

## (end of prompt)

---

### Notes for whoever runs it
- Expect Copilot to ask you to sign in and consent for each admin connector. Data is shown with **your** admin permissions. Sharing the app doesn't give others access to the data: each user needs their own admin rights.
- Test the write actions on a non-production item first. Quarantine then release a test agent; this is fully reversible.
- Per-app Copilot Credits and Advisor "run fix" depend on APIs the connectors don't expose today. Re-check them if the connectors are updated.
