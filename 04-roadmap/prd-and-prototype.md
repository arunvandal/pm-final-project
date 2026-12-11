# B6 - Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Dispatcher or Coordinator

## 1. The Big Picture
- **Vision:** When a dispatcher reassigns a route, the driver sees it within moments and the dispatcher knows it, so Velocity, not WhatsApp, becomes the place where urgent work gets done.
- **Press release:** Today, a dispatcher does everything right and still loses. They reassign the route, and the driver doesn't see it for ten or fifteen minutes. By then the truck is headed the wrong way, nothing in Velocity warned anyone, and the team has learned to treat a WhatsApp group as "the real system." Driver Alert Notifications go after that exact moment. The change reaches the driver as a push alert, opens straight onto the updated route, and is acknowledged automatically, with no extra taps for the driver. The dispatcher no longer has to guess, re-send or wait on a chat reply, because the app itself shows whether the driver has seen the change.

That is what turns Velocity back into the place where urgent work happens. The wrong-way drive stops being the moment the dispatcher finds out something failed, and the second message in WhatsApp stops being necessary. Success shows up as a rising share of reassignments acknowledged in-app within the target window, with core driver actions no slower. One caution: this fixes the reassignment half of the dispatcher's trust problem. The dashboard still lags 20-60 minutes (BUG-2072), so some dispatchers may keep cross-checking until that is addressed too.
- **Success metric:** Percentage of route reassignments acknowledged by the driver in-app within the target time window.
- **Guardrail:** Time and taps to complete core driver actions (Start Route, Mark Delivered) must not increase.

## 2. The Details
### User stories
- 1.As a dispatcher, I want the driver to get a push alert when I reassign their route, so that they act on the change before driving the wrong way.
- 2.As a driver, I want the alert to open straight onto my updated route, so that I see what changed without extra taps.
- 3.As a dispatcher, I want to see whether the driver has acknowledged the change, so that I don't need to confirm it in WhatsApp.
- 4.As a driver, I want my acknowledgement recorded automatically when I open the alert or route, so that I never have to press anything extra.
- 5.As a CS lead, I want sent, delivered and acknowledged timestamps for every reassignment, so that I can measure the acknowledgement rate across the 3 pilot accounts.
- 6.As a dispatcher, I want to be flagged when a change isn't acknowledged within the set time, so that I can follow up on the missed ones.
- 7.As a driver, I want the alert to say in one line what changed, so that I know why it matters before I open it.
- 8.As a rural driver, I want a missed alert delivered when I regain signal, so that I still get the change after a coverage gap (UXR-06).
### Screens to build
- 1. Entry point: route change alert (driver)
- What it is: The push notification on the lock screen or in the app, with a one-line summary of what changed.
- What it must do: Tapping it opens the updated route directly.
- Why it matters: It fixes the missing push (BUG-2044) and starts the acknowledgement clock.
- 2. Feature core: updated route (driver)
- What it is: The driver's existing route screen, showing the new route with the changed stops marked.
- What it must do: Record acknowledgement the moment it opens, with no button or extra tap.
- Why it matters: It's the primary metric's trigger, and it protects the guardrail because it adds no steps to Start Route or Mark Delivered.
- 3. Success: acknowledgement status (dispatcher)
- What it is: The reassigned route in the dispatcher's view, with a clear status of sent, delivered or acknowledged, and the time.
- What it must do: Show the dispatcher the driver has seen the change.
- Why it matters: This is the "I can stop checking WhatsApp" moment, and the only place the loop closes for the persona.
### Functional requirements
- 1.Alert trigger: 100% of route reassignments generate a push notification to the assigned driver, including when the app is in the background or closed.
- 2.Alert speed: The notification is sent within 10 seconds of the dispatcher saving the reassignment. The current baseline is 8-15 minutes.
- 3.Tap-through: Tapping the alert opens the updated route in one tap, with no intermediate screens.
- 4.Automatic acknowledgement: The system records acknowledgement when the driver opens the alert or the updated route, with zero additional taps or buttons.
- 5.Event logging: Every reassignment records three timestamps (sent, delivered, acknowledged), stored per account and exportable for the CS lead.
- 6.Dispatcher status: The reassigned route shows one of three states (sent, delivered, acknowledged) with the time, and updates within 10 seconds of each event.
- 7.Guardrail: Taps and time for Start Route and Mark Delivered are no higher than the pre-launch baseline. Mark Delivered stays at or below 3 taps (BUG-2055).
- 8.Stability: The notification flow adds no new crashes on routes with 40+ stops (BUG-2031), measured as crash-free route sessions against the pre-launch baseline.
### Smart behaviors (Situation → Outcome)
- 1.If the dispatcher saves a reassignment, then the driver gets a push alert within [X seconds].
- 2.If the app is closed or in the background, then the alert is still delivered and shown on the lock screen.
- 3.If the driver taps the alert, then the updated route opens directly, with no extra screens.
- 4.If the driver opens the alert or the updated route, then acknowledgement is recorded automatically with no extra tap.
- 5.If acknowledgement is recorded, then the dispatcher's view updates from "delivered" to "acknowledged" with the time.
- 6.If the reassignment is saved, then sent, delivered and acknowledged timestamps are logged for the account.
### Technical constraints
- 1.No new messaging or chat system. Notifications are one-way alerts, not a WhatsApp replacement.
- 2.No reply, confirm or "got it" buttons. Acknowledgement is automatic, so the driver adds no taps.
- 3.No new screens beyond the three. Reuse the existing driver route screen and the dispatcher's reassignment view.
- 4.No changes to Start Route or Mark Delivered. These flows are frozen for the pilot, since they carry the guardrail.
- 5.No custom push infrastructure. Use the platform's standard push service rather than building delivery from scratch.
- 6.No reworked sync or dashboard engine. Status lag (BUG-2072) is a separate problem. Only the acknowledgement status on a reassigned route is in scope.
- 7.No notification settings, rules, quiet hours or priority logic.
- 8.No compliance flag alerts or any other alert type. Route changes only.
- 9.No analytics dashboard. Log the three timestamps and export them. The CS lead can work from a simple extract.
- 10.No AI or prediction. Nothing in this feature needs it.
- 11.No offline caching rebuild. Rural catch-up delivery is a Could-have, and the offline fix (BUG-2050) is separate.
- 12.No platform expansion. Cover the operating systems the pilot drivers actually use, not everything.

## 3. The Logistics
### Features out
- 1.Compliance flag alerts: they don't affect the primary metric, so route changes are the only alert type in the pilot.
- 2.Reply or confirm buttons: drivers must press them, which adds taps and breaks the guardrail.
- In-app chat or messaging to replace WhatsApp: it's a much larger build and moves toward the feature bloat drivers already complain about (UXR-04, UXR-11).
- 3.Dashboard status lag fix (BUG-2072): it's a separate issue, even though it's the other half of the dispatcher's trust problem.
- 4.Configurable notification rules, AI prioritization and analytics views: none of them move the acknowledgement rate.
### Edge cases & safety guard
- 1.No signal: the alert is queued and delivered when signal returns, and the dispatcher sees "sent" rather than "delivered" until then. Rural coverage gaps are documented (UXR-06), but catch-up delivery is a Could-have, so confirm it's in the pilot.
- 2.Notifications turned off on the device: the route stays at "sent" on the dispatcher's view, which signals the dispatcher to follow up manually.
- 3.App crashes or is closed on tap: the app opens on the updated route, not a blank screen. Crashes on long stop lists are already Critical (BUG-2031), so test this path.
- 4.Multiple reassignments before the driver opens the app: the driver sees the latest route, and earlier alerts don't show stale versions.
- 5.Alert opened but not read: acknowledgement records on open, so it can't prove the driver understood. Report it as "opened", not "read".
- 6.Route changes while the driver is mid-stop: the alert shouldn't interrupt Mark Delivered in progress. Confirm with design how it's displayed.
- 7.Reassignment to the wrong driver, then corrected: the first driver shouldn't be left with a live route they no longer own. Confirm the reversal behavior.
- 8.Delivery failure from the push service: log it and show "sent, not delivered" rather than silently showing success. The 35% silent failure on photo uploads (BUG-2061) is a reminder of what happens when failures are hidden.
- 9.Driver on a shared or changed device: the alert must go to the assigned driver only. Confirm how the pilot accounts handle shared devices.
### Decision log
- Decision 1: Acknowledgement is automatic, with no driver confirm button.
- Choice: Record acknowledgement when the driver opens the alert or route, rather than asking for a tap.
- Why: A confirm button adds a step to the driver app and breaks the guardrail. All seven drivers in the focus group said core-action speed matters more than new features (UXR-12), and feature accumulation is already a complaint (UXR-11).
- Trade-off: "Opened" doesn't prove "read", so the primary metric is a proxy. Report it as "opened".
- Decision 2: Route-change alerts only, with no chat, no compliance alerts and no status-lag fix.
- Choice: Build one alert type, one acknowledgement write and three timestamps. Everything else stays on the Won't-have list.
- Why: With 2 engineers and 4 weeks, anything beyond the Must-haves puts the pilot at risk. A chat replacement or compliance alerts wouldn't move the primary metric either.
- Trade-off: The dashboard still lags 20-60 minutes (BUG-2072), so some dispatchers may keep cross-checking and the WhatsApp group may not disappear fully. That risk is accepted for the pilot and should be tracked in the dispatcher interviews.
### Evals
- 1. Accuracy: the alert reaches the right driver and the status is truthful
- Target: 90% of reassignments produce a push to the correct driver, and 100% of "acknowledged" statuses correspond to a real open event.
- How to check: Compare reassignment logs against push-service delivery records and acknowledgement timestamps. Spot-check a sample of "acknowledged" entries against device logs.
- Why it matters: A false "acknowledged" recreates the dispatcher's distrust of the board (UXR-09).
- 2. Time-on-task: faster delivery, no slower for drivers
- Target (speed): Median time from reassignment saved to driver acknowledgement is under 1 min, against the current 8-15 minute delivery delay. This is the primary metric's time window.
- Target (guardrail): Time and taps for Start Route and Mark Delivered are no higher than the pre-launch baseline, and Mark Delivered stays at 3 taps or fewer.
- How to check: Use the three logged timestamps for speed, and timed task runs or app event data for the guardrail, before and during the pilot.
- 3. Safety: nothing breaks and nothing is hidden
- Target: [0] new crashes on routes with 40+ stops (BUG-2031). [0] cases of a route reassignment failing to save because the notification step failed. [100%] of failed sends visible to the dispatcher as a status.
- How to check: Compare crash-free route sessions against the pre-launch baseline, and run failure tests such as push service down, no signal and notifications off.
- Why it matters: These are the "must never" rules from the edge case list.

## MoSCoW scope
- **Must:** 1.Push alert on every route reassignment, including when the app is in the background. This is the documented gap (BUG-2044) and the cause of the WhatsApp fallback; 2.Tap-through lands on the updated route. It must not add screens, which protects the guardrail.; 3.Acknowledgement recorded automatically when the driver opens the notification or route, with zero extra taps. Without this you have no primary metric.; 4.Timestamps for sent, delivered and acknowledged. You need them to measure the baseline and the pilot result.; 5.Acknowledged / not yet acknowledged status visible to the dispatcher, in its simplest form on the reassigned route. Without it, dispatchers still can't tell whether the driver saw the change, so they'll keep using WhatsApp.
- **Should:** 1. Re-alert or flag to the dispatcher if there's no acknowledgement after a set time. This closes the loop on the cases where the first alert is missed. The time is a placeholder for you to set.; 2. A one-line summary of what changed in the alert, so the driver knows why it matters before opening it.
- **Could:** 1.Delivery when a driver regains signal, which helps rural routes (UXR-06). Standard push services often queue messages, so this may come partly for free, but the research doesn't confirm it.; 2.Alert history inside the app.
- **Won't (now):** Compliance flag alerts. They're in the feature description, but they don't affect your primary metric. Leave them out of the pilot.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
