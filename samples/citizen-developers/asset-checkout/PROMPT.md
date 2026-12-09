# Asset Check-in/out
## Reusable build prompt

**Who this is for:** Facilities, IT support, labs and field teams who lend out laptops, tools, cameras or other equipment.

**What you get:** An asset register with scan-to-find, check-out and check-in, overdue tracking and full history per asset.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- A device with a camera to try scanning (optional; manual entry always works).

---

## Prompt (copy from here)

Build an app called **"Asset Check-in/out"** for a team that lends equipment (laptops, cameras, tools) to colleagues and needs to know where everything is.

### Data
- **Asset:** asset tag (for example `CT-00042`, also printed as a barcode or QR code), name, category (Laptop, Camera, Tool, AV, Other), location, condition (Good, Fair, Needs repair), status (Available, Checked out, In repair, Retired), notes.
- **Loan:** asset, borrower name and email, checked out at, due back date, returned at, condition on return, notes.
- Start with realistic, **fictional** sample data: about 40 assets across categories and 3 locations, with 10 open loans (3 overdue) and loan history, borrowers at `contoso.example`. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **Scan:** a large "Scan asset" button that opens the camera and reads a barcode or QR code (use the browser's built-in barcode detection where available). There's always a **manual asset tag field** as a fallback, with a clear message when the camera isn't available or permission is denied. A found asset opens its detail page.
2. **Assets:** table with tag, name, category, location, status badge, borrower and due date. Filters for category, location and status are kept in the URL. Search by tag or name.
3. **Asset detail:** facts, current loan, and buttons **Check out**, **Check in**, **Send to repair**, **Retire**, depending on status. Full loan history below.
4. **Overdue:** open loans past their due date, oldest first, with days overdue and a "Copy reminder" button that copies a friendly reminder message.
5. **Dashboard:** counts by status, utilization by category and the most-borrowed assets.

### Rules
- Check out needs a borrower and a due date (default 7 days, max 30).
- Check in records the condition on return; "Needs repair" moves the asset to In repair.
- An asset can only have one open loan.
- Retiring an asset asks for confirmation and is blocked while it's checked out.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons. Scanning is never the only path.
- Mobile-first layout, since people use it at the shelf. Format dates in the user's locale.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

> Replace the mock provider with Dataverse tables "Asset" and "Asset Loan" in my environment, with the same fields. Create the tables if they don't exist. Use the signed-in user from Office 365 Users as the person checking assets out. Keep the same UI.

Prefer SharePoint? Use lists **Assets** and **Asset Loans** instead.

### Notes for whoever runs it
- Camera access depends on the browser, the device and the hosting environment. The manual tag field always works.
- Print labels with any barcode or QR generator, encoding the asset tag only (no personal data).

### Make it yours
- "Add reservations so people can book an asset for future dates."
- "Add a maintenance schedule per asset with reminders."
- "Let borrowers check out multiple assets in one go."
