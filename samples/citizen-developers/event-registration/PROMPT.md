# Event & Training Registration
## Reusable build prompt

**Who this is for:** HR, L&D, community and office teams who run trainings, workshops and events with limited seats.

**What you get:** An event catalog with self-service registration, automatic waitlists, organizer check-in and attendee export.

**How to use it:**
1. Open the **Code** tab in Microsoft Copilot.
2. Type `/app`.
3. Paste everything in the "Prompt" section below.
4. Review Copilot's plan, then let it build. Preview the app and iterate in the same session.

**Before you start, you need:**
- An environment where you can create Copilot Managed Runtime apps.
- Nothing else. The app starts with sample data.

---

## Prompt (copy from here)

Build an app called **"Event & Training Registration"** for an internal team that runs trainings, workshops and webinars with limited seats. Employees browse and register; organizers manage attendees.

### Data
- **Event:** title, type (Training, Workshop, Webinar, Social), description, start and end date/time, location or "Online", capacity, organizer, tags, status (Open, Closed, Cancelled).
- **Registration:** event, attendee name and email, status (Registered, Waitlisted, Cancelled, Attended), registered at, waitlist position.
- Start with realistic, **fictional** sample data: 8 upcoming events (two of them full, with waitlists) and 2 past events, organized by people at `contoso.example`. Treat "Avery Chen" as the signed-in user, and add an **Organizer view** toggle in Settings for demos. Seed it on first run and keep changes in browser storage, so the app works with no setup. Add a **Reset sample data** button in Settings.
- Put all data access behind one module (`src/data/`) with a mock provider, so I can switch to real connectors later without changing the UI.

### Pages
1. **Events:** cards with title, type, date, location, organizer and **seats left** ("3 of 20 seats left" or "Full, join waitlist"). Filters for type, month and "has seats" are kept in the URL. Search by title or tag.
2. **Event detail:** full description, schedule, and a Register / Join waitlist / Cancel button that reflects my current status and waitlist position.
3. **My registrations:** upcoming and past events with status. "Add to calendar" downloads an `.ics` file.
4. **Organizer** (when the organizer toggle is on): pick an event and see attendees and waitlist; mark attendance (check-in); export attendees as CSV; create and edit events.

### Rules
- Registering for a full event puts me on the waitlist. When someone cancels, the first person on the waitlist is **promoted automatically**, and the organizer view shows it in an activity list.
- I can't register twice for the same event.
- Capacity can't be reduced below the number already registered without confirmation; say how many people would move to the waitlist.
- Cancelling an event asks for confirmation and marks all registrations as Cancelled.

### Quality bar
- Every page has loading, empty and error states.
- Accessible: labelled controls, keyboard navigation, visible focus, screen-reader text for icon-only buttons. Seat counts are announced to screen readers when they change.
- Responsive layout. Format dates and times in the user's locale and time zone.
- Don't publish until I say "publish".

## (end of prompt)

---

### Connect real data (optional)

Create SharePoint lists **Events** and **Event Registrations**. Then paste:

> Replace the mock provider with the SharePoint lists "Events" and "Event Registrations" on the site I'll give you. Use the signed-in user from Office 365 Users instead of the demo user, and show the Organizer view only to people in the event's Organizer column. Keep the same fields and UI.

Optional: *"When I register, send me a confirmation email with the Office 365 Outlook connector. Show me the exact email and ask before sending."*

### Notes for whoever runs it
- Hiding the Organizer view is a UI convenience, not a security boundary. Use SharePoint permissions to control who can edit events.
- Waitlist promotion happens in the app. With shared data, two people cancelling at the same moment can race; re-read the event before promoting.

### Make it yours
- "Add a feedback form that opens after an event I attended."
- "Add a recurring-series option for weekly trainings."
- "Show a QR code on my registration that the organizer can scan at check-in."
