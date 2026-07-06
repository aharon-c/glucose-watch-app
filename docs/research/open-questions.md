# Open questions / further investigation

Things flagged during research that need real answers before they can be load-bearing in the plan. Ordered by how much they'd change the plan if the answer comes back differently.

**Status at a glance:** #1, #2, #3, #5 resolved. #4 de-prioritized (no longer the primary path). #6 blocked on a working prototype.

## 1. What Wear OS version does the actual watch run — 3, or 6?

**RESOLVED — Wear OS 6.0, confirmed directly on the hardware.** Device: Galaxy Watch4 Classic (SM-R885F), One UI 8.0 Watch, system version 16, security patch May 2026. Several major versions ahead of the 2021 launch OS (Wear OS 3).

**This flips the architecture recommendation.** Watch Face Format requires Wear OS 4 (API 33)+ — with Wear OS 6 confirmed, WFF is available and is now the primary recommended path (actively maintained, platform-handled rendering/battery optimization) rather than the deprecated classic Canvas `WatchFaceService` fallback. Plan §4 updated accordingly.

## 2. Does Medtronic offer an official real-time "Care Partner" following feature?

**RESOLVED — yes, confirmed.** Medtronic ships a separate, official app for exactly this: **CareLink™ Connect** (`com.medtronic.diabetes.carepartner`, also `.carepartner.us` for the US store) — distinct from the patient-facing MiniMed Mobile app inspected earlier. A care partner installs this app on their *own* phone and can follow up to 5 people, viewing glucose levels/graphs/trends and receiving high/low alerts, as long as the patient's pump/CGM is syncing to Medtronic's CareLink servers via their own MiniMed Mobile app.

Concrete details found: default alert delay is **0 minutes for lows, 10 minutes for highs/status messages** — implying reasonably fresh data when everything's connected, though Medtronic's own documentation is explicit that "CareLink Connect is not intended to replace the real-time display of insulin pump or CGM data on the primary display device," and some users report occasional delays. So: official, sanctioned, purpose-built for this exact use case (family remote monitoring) — but still positioned by Medtronic itself as a secondary view, not a guaranteed-real-time feed.

**Superseded by #3's finding, below.** CareLink Connect is a real, sanctioned, purpose-built official feature, and remains worth knowing about — but it requires a *second* app on a *second* person's phone, which is a real adoption cost, especially for someone who'll eventually manage this themselves rather than through a parent. Demoted from "primary data source" to "optional secondary view for a parent/guardian who wants their own independent check" — not part of the watch's own data pipeline. See §2 of the plan.

**Sources:** [CareLink Connect on Google Play](https://play.google.com/store/apps/details?id=com.medtronic.diabetes.carepartner), [CareLink Connect App User Guide (PDF)](https://www.medtronicdiabetes.com/sites/default/files/library/download-library/user-guides/CareLink-Connect-App-User-Guide.pdf), [MiniMed 780G CareLink Connect setup](https://www.medtronicdiabetes.com/customer-support/minimed-780g-system-support/setting-up-carelink-connect-app).

## 3. Does the (patient-facing) Medtronic app post a persistent, glanceable glucose notification?

**RESOLVED — yes, confirmed directly on the phone.** The MiniMed Mobile app posts an ongoing notification showing the current glucose value, trend arrow, and active insulin (IOB), updating live rather than firing once as a discrete alert — confirmed by observing the actual notification shade over time, not just inferred from manifest strings (which had leaned the other way).

**This is the better answer than #2.** Since this notification already lives on the wearer's own phone — the one they already carry for the pump/CGM system itself — a `NotificationListenerService`-based companion reading it directly needs no second app, no second person, and no dependency on a parent's phone being present or configured correctly. It's simpler, more self-contained, and holds up as the wearer grows older and manages their own care independently, which a two-app/two-phone setup doesn't. This is now the primary recommended data path (plan §2), with CareLink Connect (#2) kept only as an optional, separate, parent-facing view.

**Still to confirm:** the exact structure of the notification (extras vs. parsed text), and whether `NotificationListenerService` can reliably extract the glucose/trend/IOB fields rather than just the raw display text — an implementation-time detail, not a feasibility blocker.

## 4. What's the actual measured latency of the data path in use?

**Mostly moot now.** This was about the unofficial CareLink Follower/Tidepool cloud paths, which are no longer the primary recommendation (#3). Reading a notification the phone already posted locally has no meaningful network latency of its own — whatever lag exists is however long the pump/sensor/app pipeline itself takes to update that notification, which is Medtronic's own problem to have solved well, not this project's. Only resurfaces if the notification path (#3) turns out not to work in practice and a fallback (CareLink Connect or a community bridge) gets used instead.

**Status:** not currently load-bearing.

## 5. Is there a sanctioned interoperability pathway (iCGM / ACE) for this hardware?

**RESOLVED — no, not currently.** Medtronic and Tidepool jointly discontinued their planned Loop-interoperable pump partnership; there is no FDA-cleared "Alternate Controller Enabled" (ACE) clearance for the Medtronic 780G in the US, unlike Insulet and Tandem, which do have ACE Pump/iAGC clearances. Tidepool Loop itself was FDA-cleared in January 2023, but has no compatible ACE pump partner on the US market currently — meaning it can't be paired with this pump regardless.

Separately, as of September 2025 the FDA cleared the 780G to work with **Abbott's "Instinct" sensor** as an alternate CGM choice on the same Medtronic-controlled pump platform — but that's sensor-level interoperability (a second sensor option Medtronic itself supports), not controller-level (a third party's app/algorithm driving the system). It doesn't open a path for a third-party watch app to legitimately sit in the control loop.

**Conclusion:** this avenue is closed for now. Reinforces #3's finding (reading the phone's own notification) as the most direct sanctioned integration point available — there's no third-party-controller pathway to reach for instead.

**Sources:** [Medtronic/Tidepool discontinuing pump interoperability — Fierce Biotech](https://www.fiercebiotech.com/medtech/ada-medtronic-steps-toward-diabetes-interoperability-tidepool-collaboration), [Tidepool: "the inside scoop on Third Party Control for ACE Pumps"](https://www.tidepool.org/blog/the-inside-scoop-on-third-party-control-for-ace-pumps), [DiabetesWise device finder: Medtronic 780G vs. Tidepool Loop](https://www.diabeteswise.org/en/device-finder/compare/medtronic-780g/tidepool-loop), [FDA clears MiniMed 780G for Abbott Instinct sensor integration, Sept 2025](https://news.medtronic.com/2025-09-02-FDA-Clears-MiniMed-TM-780G-System-to-Enable-Integration-with-the-Instinct-Sensor,-Made-by-Abbott,-and-Approves-Use-in-Type-2-Diabetes).

## 6. Real-world power/battery measurement

**Why it matters:** everything in the plan's §6 (power & feasibility) comes from Google's published guidance, not measurement. Once a prototype exists, actual battery drain on real hardware running a live-redrawn analog graph needs to be measured, not assumed.

**Status:** blocked on having a working prototype — not actionable yet.
