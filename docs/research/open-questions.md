# Open questions / further investigation

Things flagged during research that need real answers before they can be load-bearing in the plan. Ordered by how much they'd change the plan if the answer comes back differently.

## 1. What Wear OS version does the actual watch run — 3, or 6?

**Why it matters:** the entire architecture recommendation in the [feasibility plan](../plans/2026-07-06-feasibility-plan.md) (§4, "Wear OS on a Wear OS 3 watch") is built on Galaxy Watch 4 shipping Wear OS 3 (API 30), which can't run Watch Face Format — so the plan recommends the classic, deprecated Canvas `WatchFaceService` API instead.

The target watch is reportedly running **One UI 8.0 / Wear OS 6.0** — several major versions ahead of what shipped in 2021. If that's accurate for the specific unit in question, **Watch Face Format is likely available**, and the recommended architecture should flip: WFF is the actively-maintained, Google/Samsung-recommended path, and building a new face on the deprecated Canvas API would be the wrong call.

**How to resolve:** on the actual watch — Settings → About watch → Software version, and check the Wear OS version / API level directly (or via `adb shell getprop ro.build.version.sdk` if ADB debugging is enabled). Also worth checking whether WFF tooling in Android Studio reports the connected watch as a valid WFF target.

**Status:** unresolved — plan currently hedges by presenting both paths, but should be firmed up before any real implementation work starts.

## 2. Does Medtronic offer an official real-time "Care Partner" following feature?

**Why it matters:** the plan currently routes glucose data through either Tidepool (batch/USB, definitely not real-time) or community CareLink-scraping bridges (unofficial, fragile, freshness unconfirmed). Medtronic's newer connected-care ecosystem (the pump line associated with the reference app) may already include an **official real-time family/care-partner following feature** — the same category as Dexcom Follow or LibreLinkUp — that would be both more legitimate and likely fresher than anything in the current plan.

**How to resolve:** check Medtronic's own current documentation/app store listing for a "CareLink Connect" or "Care Partner" companion app tied to the pump/CGM combination in use, and specifically whether it offers near-real-time remote viewing (not just clinician data export).

**Status:** unresolved — flagged in [technical-notes.md](technical-notes.md) as a reason the CareLink-scraping path may not even be necessary.

## 3. Does the Medtronic app post a persistent, glanceable glucose notification?

**Why it matters:** determines whether a `NotificationListenerService`-based companion (reading the notification tray, not the app's internal broadcasts) is viable — see [technical-notes.md](technical-notes.md) for why this sidesteps the `SECURE_LOCAL_BROADCAST` wall entirely. The manifest strings found so far lean toward "event/alert notifications only" (sensor warm-up, high/low, pairing), not a persistent status line, but this hasn't been confirmed by actually watching the notification tray.

**How to resolve:** run the app for a full day on a real phone with a paired sensor and check the notification shade / lock screen for an always-present glucose reading, versus only occasional alerts.

**Status:** unresolved.

## 4. What's the actual measured latency of the CareLink Follower path?

**Why it matters:** the plan's earlier draft implied near-real-time freshness for this path; that specific claim was checked and refuted during research. "Periodic and unreliable" isn't a number — if this path ends up being used at all (pending #2 above), it needs an actual measured lag on a live account before anyone relies on it.

**Status:** unresolved, blocked on having a live account to test against.

## 5. Is there a sanctioned interoperability pathway (iCGM / ACE) for this hardware?

**Why it matters:** the FDA has a formal regulatory category for CGMs cleared as "integrated" (iCGM) and pumps cleared as "Alternate Controller Enabled" (ACE) specifically so third-party controllers can interoperate legitimately — this is the pathway Tidepool Loop uses with some Dexcom/pump combinations. If the sensor/pump combination in use is cleared under this framework, there may be a sanctioned path that's neither "official Medtronic app only" nor "reverse-engineer the radio protocol."

**How to resolve:** check FDA clearance documentation for the specific CGM/pump models in use, and whether Tidepool Loop or similar already supports them.

**Status:** unresolved, not yet researched at all.

## 6. Real-world power/battery measurement

**Why it matters:** everything in the plan's §6 (power & feasibility) comes from Google's published guidance, not measurement. Once a prototype exists, actual battery drain on real hardware running a live-redrawn analog graph needs to be measured, not assumed.

**Status:** blocked on having a working prototype — not actionable yet.
