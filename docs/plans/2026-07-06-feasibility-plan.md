# Putting glucose on the wrist — feasibility & build plan

Research brief for an analog, Seiko-styled Wear OS watch face on the Samsung Galaxy Watch 4 that surfaces CGM data, grounded in what `app-example` actually is, what the target watch's Wear OS version will and won't let you build, and what the community has already shipped.

**Revision note (2026-07-06):** this plan was corrected twice after review — see [process/decision-log.md](../process/decision-log.md) for the full history of what changed and why. Both blocking open questions (Wear OS version, notification content) are now resolved on real hardware.

## Bottom line

Feasible, and now considerably more concrete: both facts the plan was hedging on are confirmed. The right shape:

| | |
|---|---|
| **Data source** | Read the **wearer's own phone's existing MiniMed Mobile notification** (glucose + trend + IOB, confirmed live) via `NotificationListenerService` — no second app, no second person's phone (see §2) |
| **Face architecture** | **Watch Face Format (WFF)** — the watch is confirmed on Wear OS 6.0, well past WFF's Wear OS 4+ minimum (see §4) |
| **Closest prior art** | [G-Watch Wear](https://github.com/trupici/G-Watch-Wear) — study as reference/inspiration only; unmaintained, not a fork base (see §5) |
| **Open risk** | Exact notification field structure (parsed text vs. structured extras) not yet confirmed — an implementation detail, not a feasibility blocker (see open question #3) |

## 1. What `app-example` actually is

Inspected directly (manifest + bytecode strings, not assumed): it's the real **Medtronic MiniMed Mobile** app — package `com.medtronic.diabetes.minimedmobile.eu` (internal id `com.medtronic.minimed` / `com.medtronic.diabetes.oemnfcconnectivity`), built around NFC sensor pairing, BLE communication with a Guardian/Enlite sensor, and CareLink integration (`CareLinkWebActivity`, `SyncToCareLinkActivity`, `www.carelink.com`). Proprietary, closed-protocol medical device software.

**Scope decision:** reverse-engineering Medtronic's sensor BLE/NFC pairing protocol is out of scope — ToS/DMCA anti-circumvention exposure on a regulated medical device, plus patient-safety risk from an unvalidated reimplementation. Every path below reaches glucose data without touching that protocol.

## 2. Getting glucose data off a Medtronic sensor legitimately

**Updated 2026-07-06, twice.** First pass: found Medtronic's official CareLink Connect care-partner app and recommended it over community scraping bridges. Second pass, after confirming what the patient's own phone already shows (§3): **the simplest and best answer was already sitting on the wearer's own phone** — no separate app or separate person needed at all.

| Path | What it actually gives you | Status |
|---|---|---|
| **Read the phone's own MiniMed Mobile notification** (recommended) | The wearer's existing phone — the one already carried for the pump/CGM system itself — posts a live, ongoing notification with glucose value, trend arrow, and active insulin (IOB), confirmed by direct observation (§3). A `NotificationListenerService`-based companion on that same phone reads it directly. No second app, no second person, no cloud dependency, no ToS exposure. | **Confirmed live on real hardware — simplest and most durable path** |
| **CareLink™ Connect** (optional secondary view) | Medtronic's official care-partner app (`com.medtronic.diabetes.carepartner`) — a parent/guardian installs this on *their own separate* phone to independently follow the same data: glucose levels, graphs, trends, configurable high/low alerts (default delay: 0 min low, 10 min high). Genuinely useful as a parent's own peace-of-mind check, but requires a second app on a second phone — a real adoption cost, especially once the wearer manages their own care without a parent in the loop. Not part of the watch's own data pipeline. | Official, sanctioned — kept as an independent parallel option, not a dependency |
| **Tidepool** | Medtronic CGM data only arrives bundled inside a pump upload (630G/640G/670G etc.), via the desktop Tidepool Uploader — a USB/on-demand tool. Could be hours, days, or weeks stale. | Official, but batch — not real-time, not relevant to a watch face |
| **xDrip+/Nightscout "CareLink Follower"** | Logs into the CareLink Connect *web portal* on the user's behalf and scrapes glucose/treatment/pump data. Unofficial, fragile, no reason to take on this risk when the notification path works. | Fallback only, if the notification path (unexpectedly) doesn't pan out |
| **GlucoDataHandler** | MIT-licensed, actively maintained. Aggregates Nightscout, Dexcom Share, LibreLinkUp, xDrip+, AndroidAPS, Juggluco as followers. No direct Medtronic integration. | Fallback only |

**Recommendation:** build the companion as a `NotificationListenerService` on the wearer's own phone, reading the MiniMed Mobile app's existing glucose notification directly, and relay parsed values to the watch via the Wearable Data Layer. This is the whole pipeline — one person, one phone, one watch — with no dependency on a parent's separate device or app. CareLink Connect remains worth setting up separately for a parent who wants their own independent view, but it's a parallel safety net, not part of this data path.

## 3. What does the phone actually show, and can a companion app read it?

**RESOLVED.** Directly observed the MiniMed Mobile app's notification on the actual phone over time: it's a live, ongoing notification (not a one-off alert) showing current glucose value, trend arrow, and active insulin (IOB), updating as new readings arrive.

**Direct broadcast/intent listening is still blocked by design**, for the record: the app declares a custom permission, `com.medtronic.minimed.permission.SECURE_LOCAL_BROADCAST`, gating its own internal broadcasts — grantable only to apps signed with Medtronic's own certificate — plus non-exported receiver markers (`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`). None of that matters for the recommended path, since a posted notification is a different, OS-level mechanism entirely.

**The Notification Listener API is the mechanism to use.** Android lets a user grant any app "notification access" (`NotificationListenerService`), which can then read the *text and extras* of any notification any app posts, system-wide — no cooperation from Medtronic required, and it never touches their broadcast permission or the sensor's BLE/NFC protocol at all; it just reads what's already rendered on screen. This is almost certainly what xDrip+'s "Companion App mode" does under the hood for other CGM ecosystems.

**Remaining implementation detail, not a feasibility question:** whether the notification exposes glucose/trend/IOB as structured `Notification.Extras` fields (clean) or only as freeform display text requiring parsing (messier, more brittle across app updates). Worth checking with `NotificationListenerService.onNotificationPosted()` logging the raw `Notification` object early in implementation.

## 4. Wear OS architecture — resolved

**RESOLVED.** The original draft of this plan assumed Galaxy Watch 4's *launch* OS (Wear OS 3, API 30). Checked directly on the actual hardware: Galaxy Watch4 Classic (SM-R885F), One UI 8.0 Watch, **Wear OS 6.0** — well past WFF's minimum.

| Approach | Needs | Fit for a custom analog + live graph face |
|---|---|---|
| **Watch Face Format (WFF)** — declarative XML, Google/Samsung's default recommendation | Wear OS 4 (API 33)+ | **Confirmed available and recommended** — actively maintained, platform handles rendering/battery optimization for you |
| **Classic `WatchFaceService`** (Kotlin, Canvas rendering) | Any Wear OS | Not needed — deprecated for new tooling investment, only relevant if a device were capped at Wear OS 3, which this one isn't |
| **Complication APIs** | Any Wear OS | Not deprecated regardless — this is how glucose gets exposed to other faces, or to this one |
| **Wearable Data Layer** (`DataClient`/`MessageClient`) | Any Wear OS | Phone → watch relay; syncs over direct Bluetooth, falls back to Google's cloud relay when BT is down |

**Build the dial declaratively in Watch Face Format.** Separately register a `ComplicationDataSource` exposing current BG/trend so it's available to other faces too, matching how Medtronic's own Apple Watch app exposes plain-numeral complications.

## 5. Prior art

The `g-watch-reference` screenshots are almost certainly **G-Watch Wear** — useful as an existence proof and design/architecture reference, **not as a fork base**. It's unmaintained (last push Dec 2024, no 2025-2026 activity), so building on it directly would mean inheriting someone else's abandoned codebase rather than starting clean against whatever the current Wear OS version (§4) actually calls for.

| Project | Targets this hardware | Analog + BG graph | Data sources | Maintenance |
|---|---|---|---|---|
| **[G-Watch Wear](https://github.com/trupici/G-Watch-Wear)** | Galaxy Watch 4 explicitly | Yes — dedicated Analog face | xDrip+, Diabox, AndroidAPS, Glimp, BYOD, Juggluco, Nightscout, Dexcom Share, LibreLink | Unmaintained — last push Dec 2024 |
| **[GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler)** | General Wear OS | No — complications only, no full face | Nightscout, Dexcom Share, LibreLinkUp, xDrip+, AndroidAPS, Juggluco, Medtrum, Eversense | MIT; active, v2.3.1 |
| **xDrip+ Wear module** | No — device list predates Wear OS 3 | Complication only, on third-party faces | Dexcom G5/G4+xBridge, Dexcom Share, Libre LimiTTer (direct BT collector) | Documentation-era Wear OS 1.x/2 |
| **NightWear** | Wear OS 2.0 | Standalone face + complication | Nightscout only | Unmaintained since Jan 2023 |
| **GlucoseWatchfaces** | Watchmaker/Pujie (not native Wear OS) | Via Tasker bridge, not native complication API | Juggluco, xDrip+ | Archived Nov 2025 |

**What G-Watch Wear is actually useful for:** it's proof that "BG number + trend arrow + graph + a couple of other complications, all readable on one analog dial" fits comfortably on this exact watch's screen — the same claim the `g-watch-reference` and `medtronic-watch` images were making. Worth reading its source for the phone-bridge ↔ watch data-passing pattern and its complication provider setup, but the actual face — architecture and visual design both — should be built fresh against whatever §4 resolves to. See the [watch face design concept](../design/watch-face-concept.html) for the actual visual direction.

## 6. Power & feasibility

- **Ambient (always-on) mode** updates only ~once/minute, must keep ≥85% of pixels unlit, and should show only essential data — a live redrawn trend graph is an interactive-mode feature; ambient mode should collapse to a static BG number + arrow, mirroring Medtronic's own minimal Apple Watch complications.
- **Complication refresh** is capped at 5-minute intervals by Google's own guidance — which happens to match a CGM's native ~5-minute reading cadence, so there's no real cost to this ceiling given the notification path (§2) updates about that often anyway.
- **Data Layer transmissions** should carry only state changes, not continuous streaming; each transmission wakes the receiving device.
- **Memory budget** under WFF (now the confirmed target, §4) is a hard 10MB ambient / 100MB interactive — directly binding, not just a nice-to-have ceiling. Worth keeping the graph rendering simple (a handful of points, not a dense line chart) to stay well under it.

## 7. Liability

Under EU MDR, software is judged by its *declared intended purpose*, not its technical behavior — this is how Nightscout and xDrip+ avoid being treated as regulated medical devices despite displaying real BG data. xDrip+'s own posture: *"No one should use xDrip for making medical (dosing) decisions. xDrip is not a medical app."* Mirror that framing directly: an explicit, visible disclaimer that the face is informational/display-only, not validated for dosing decisions, and not affiliated with Medtronic.

## Recommended build sequence

Both blocking facts are now confirmed — this can proceed toward implementation.

1. **Build the phone-side companion.** A `NotificationListenerService` on the wearer's own phone, reading the MiniMed Mobile app's glucose notification (§2, §3). Start by logging the raw `Notification` object to nail down structured extras vs. text parsing before building anything else on top.
2. **Build the face in Watch Face Format**, using G-Watch Wear's source and the [design concept](../design/watch-face-concept.html) as reference, not as a fork base (§4, §5).
3. **Implement the dial.** The Seiko-chronograph-inspired analog face plus a digital companion face — see the design doc for both, including how the BG number, trend arrow, and graph sit on each.
4. **Wire the phone → watch relay** via the Wearable Data Layer (`DataClient`/`MessageClient`), sending only state changes, not continuous polling.
5. **Register the complication source.** Expose current BG/trend via `ComplicationDataSourceService` at a ≥5-minute cadence.
6. **Ship the disclaimer.** Non-medical, informational-only framing, no dosing guidance, not affiliated with Medtronic.
7. **Optional, separate:** set up CareLink Connect on a parent's own phone as an independent secondary view — not wired into the watch, just useful peace-of-mind redundancy.

## Sources

Verification note: 15 claims below were independently triple-checked (3-vote adversarial verification pass); the remainder come from the same class of primary sources (official Android Developers docs, project READMEs, GitHub PRs) but that verification pass was cut short by a session limit before every vote completed. They're included because the sourcing is primary, not because they were rubber-stamped — treat anything not marked "verified 3-0" as a claim worth double-checking before it's load-bearing.

- CareLink Connect (Google Play listing) — [play.google.com/.../com.medtronic.diabetes.carepartner](https://play.google.com/store/apps/details?id=com.medtronic.diabetes.carepartner) — primary, web-search sourced, not adversarially re-verified
- CareLink Connect App User Guide (PDF) — [medtronicdiabetes.com](https://www.medtronicdiabetes.com/sites/default/files/library/download-library/user-guides/CareLink-Connect-App-User-Guide.pdf) — primary, web-search sourced, not adversarially re-verified
- Medtronic/Tidepool discontinuing pump interoperability — [Fierce Biotech](https://www.fiercebiotech.com/medtech/ada-medtronic-steps-toward-diabetes-interoperability-tidepool-collaboration) — secondary, web-search sourced
- Tidepool: "the inside scoop on Third Party Control for ACE Pumps" — [tidepool.org/blog](https://www.tidepool.org/blog/the-inside-scoop-on-third-party-control-for-ace-pumps) — primary, web-search sourced
- FDA clears MiniMed 780G for Abbott Instinct sensor integration, Sept 2025 — [news.medtronic.com](https://news.medtronic.com/2025-09-02-FDA-Clears-MiniMed-TM-780G-System-to-Enable-Integration-with-the-Instinct-Sensor,-Made-by-Abbott,-and-Approves-Use-in-Type-2-Diabetes) — primary, web-search sourced
- Tidepool device support — [tidepool.org/devices](https://www.tidepool.org/devices) — verified 3-0
- xDrip Medtronic CareLink Follower PR — [github.com/NightscoutFoundation/xDrip #1649](https://github.com/NightscoutFoundation/xDrip/pull/1649) — verified 3-0
- xDripCareLinkFollower — [github.com/benceszasz/xDripCareLinkFollower](https://github.com/benceszasz/xDripCareLinkFollower) — verified 3-0
- Nightscout CareLink bridge docs — [nightscout.github.io/uploader/xdripcarelink](https://nightscout.github.io/uploader/xdripcarelink/) — verified 3-0
- Watch Face Format — [developer.android.com/training/wearables/wff](https://developer.android.com/training/wearables/wff) — verified 3-0
- Wear watchface AndroidX deprecation notice — [developer.android.com/jetpack/androidx/releases/wear-watchface](https://developer.android.com/jetpack/androidx/releases/wear-watchface) — verified 3-0
- Complication data source guide — [android-developers.googleblog.com, Aug 2025](https://android-developers.googleblog.com/2025/08/building-complication-data-sources-wear-os.html) — verified 3-0
- G-Watch Wear — [github.com/trupici/G-Watch-Wear](https://github.com/trupici/G-Watch-Wear) — primary, not fully re-verified
- GlucoDataHandler — [github.com/pachi81/GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) — primary, not fully re-verified
- NightWear — [github.com/rahim/nightwear](https://github.com/rahim/nightwear) — primary, not fully re-verified
- Wear OS ambient mode guidance — [developer.android.com/training/wearables/always-on](https://developer.android.com/training/wearables/always-on) — primary, not fully re-verified
- Wear OS Data Layer overview — [developer.android.com/training/wearables/data/overview](https://developer.android.com/training/wearables/data/overview) — primary, not fully re-verified
- Wear OS power guidelines — [developer.android.com/training/wearables/apps/power](https://developer.android.com/training/wearables/apps/power) — primary, not fully re-verified
- Nightscout / xDrip+ regulatory posture — [en.wikipedia.org/wiki/Nightscout](https://en.wikipedia.org/wiki/Nightscout), [xDrip+ discussion #2778](https://github.com/NightscoutFoundation/xDrip/discussions/2778) — secondary/forum
- Local APK inspection (manifest strings, package name, permissions, custom `SECURE_LOCAL_BROADCAST` permission) — performed directly against `app-example/app-release.apk` in this repo, 2026-07-06
- Wear OS version and notification content — confirmed by direct observation on the actual target hardware (watch software-info screen; phone notification shade over time), 2026-07-06
