# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Driver
- **Goal , what this user is ultimately trying to achieve:** Get a route change to the right driver immediately, and trust that the board shows what is actually happening.
- **Friction / moment of misery , the specific pain blocking their goal:** After reassigning a route, the driver doesn't see it for 10-15 minutes, by which point they have already driven the wrong way, so the team falls back on a WhatsApp group as "the real system." There is no push notification on route change (BUG-2044, Critical).
- **Current workaround , the external tool or manual process they rely on (M2):** WhatsApp group
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Dispatchers and drivers are moving urgent work to WhatsApp, texts and paper because Velocity makes time-critical actions too slow and too unreliable.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Velocity restores speed to daily logistics operations, reducing user frustration and helping retain customers before simpler competitors become the default choice.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** In a way, Yes
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Scheduling

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Dispatchers rely on WhatsApp and phone calls because they cannot trust RouteLogic's real-time updates.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Assign Routes via Optimizer (time take is double the benchmark)
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role - A dispatcher at a mid-size 3PL who reassigns routes in real time to keep drivers on the right path.
Goal - Get a route change to the right driver immediately, and trust that the board shows what is actually happening.
Friction - After reassigning a route, the driver doesn't see it for 10-15 minutes, by which point they have already driven the wrong way, so the team falls back on a WhatsApp group as "the real system." There is no push notification on route change (BUG-2044, Critical).
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** After reassigning a route, the driver doesn't see it for 10-15 minutes, by which point they have already driven the wrong way, so the team falls back on a WhatsApp group as "the real system." . There is no push notification on route change (BUG-2044, Critical).
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Velocity becomes the place where route changes and delivery status actually happen again, so dispatchers stop treating WhatsApp as "the real system" (UXR-02). The aim is to protect accounts at renewal risk, not to win new features.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Percentage of route reassignments acknowledged by the driver in-app within a target time window.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Time and taps to complete core driver actions (Start Route, Mark Delivered) must not increase.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Run a 4-8 week pilot at 1-3 at-risk accounts after a 2-4 week baseline, and scale only if the in-app acknowledgement rate rises, core-action taps and time don't increase, and dispatchers report relying less on WhatsApp; pivot if delivery improves but behavior doesn't, and pause if the primary metric stays flat or the guardrail breaks (all thresholds are placeholders for you to set).
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on coordinator interviews confirming reliance on WhatsApp due to 8–15-minute route synchronisation delays, route assignment taking 8.2 minutes against a 4-minute benchmark, and 31 minutes lost daily to manual workarounds, I believe that simplifying core dispatch workflows and enabling reliable, real-time synchronisation for Fleet Dispatchers will result in increased frontline adoption, reduced dependency on external tools and improved customer retention, as measured by a 30% reduction in average end-to-end route reassignment time.
