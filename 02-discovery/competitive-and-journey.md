# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A dispatcher at a mid-size 3PL who reassigns routes in real time to keep drivers on the right path.
- **Goal, what is this user ultimately trying to achieve?:** Get a route change to the right driver immediately, and trust that the board shows what is actually happening.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** After reassigning a route, the driver doesn't see it for 10-15 minutes, by which point they have already driven the wrong way, so the team falls back on a WhatsApp group as "the real system." There is no push notification on route change (BUG-2044, Critical).
- **External tools, the outside platforms or tools the user is forced to use:** WhatsApp group
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Re-send the route change in the WhatsApp group. After reassigning in Velocity, the dispatcher repeats the change in chat because the app takes 8-15 minutes to deliver it and sends no push notification. Documented: UXR-02, BUG-2044.

2. Wait for the driver to confirm in chat. Velocity gives no signal that the driver has seen the change, so the dispatcher relies on a reply to know the driver is on the right path. Inferred from BUG-2044.

3. Collect status updates from drivers by message or text. Drivers bypass the three-tap "mark delivered" flow and text instead (UXR-01), so completion information reaches the dispatcher outside the app. Partly documented (UXR-01 describes the driver side); the dispatcher's handling is inferred.

4. Cross-check the board against what drivers report. The dashboard lags 20-60 minutes and shows delivered stops as "in progress" (BUG-2072, UXR-09), so the dispatcher has to verify before trusting it. Distrust is documented; the cross-checking behavior is inferred.

5. Reconcile the two sources by hand. When chat and board disagree, the dispatcher decides which one is right and updates the picture manually. Inferred; no source describes this.
- **Core frustration, the exact moment the process feels most “broken”:** The dispatcher does their job correctly in Velocity, and the system still fails to deliver the result. A reassignment is made, but the driver doesn't see it for 10-15 minutes, with no push notification and no confirmation of receipt. The tool they are supposed to rely on can't be trusted to carry out the one action it exists for.

The moment the process feels most broken: The moment the dispatcher realizes the driver has already driven the wrong way, after the reassignment was made.
- **The evidence, a specific quote or behavior from the research that proves this:** Primary quote (UXR-02, Fleet dispatcher, mid-size 3PL):

"I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** ../../Journey_map.png
