# Putting glucose on the wrist — feasibility & build plan

Research brief for an analog, Seiko-styled Wear OS watch face on the Samsung Galaxy Watch 4 that surfaces CGM data, grounded in what `app-example` actually is, what the target watch's Wear OS version will and won't let you build (see §4 — this needs confirming on the actual hardware), and what the community has already shipped.

**Revision note (2026-07-06):** this plan was corrected after review — see [process/decision-log.md](../process/decision-log.md) for the full history of what changed and why.

## Bottom line

Feasible, but it's an integration project, not a from-scratch build — and the data-freshness question is still open (see §2). The right shape:

| | |
|---|---|
| **Data source** | GlucoDataHandler or Nightscout/xDrip+ — *not* Medtronic's app directly |
| **Face architecture** | **Unresolved — see §4.** Depends on which Wear OS version the actual watch is running; the two paths (WFF vs. classic Canvas) are genuinely different builds |
| **Closest prior art** | [G-Watch Wear](https://github.com/trupici/G-Watch-Wear) — study as reference/inspiration only; unmaintained, not a fork base (see §5) |
| **Open risk** | Real-time data freshness is unconfirmed; Medtronic locks down local broadcast access by design (see §3); official real-time family-following feature may exist and change §2 entirely (see [open-questions.md](../research/open-questions.md)) |

## 1. What `app-example` actually is

Inspected directly (manifest + bytecode strings, not assumed): it's the real **Medtronic MiniMed Mobile** app — package `com.medtronic.diabetes.minimedmobile.eu` (internal id `com.medtronic.minimed` / `com.medtronic.diabetes.oemnfcconnectivity`), built around NFC sensor pairing, BLE communication with a Guardian/Enlite sensor, and CareLink integration (`CareLinkWebActivity`, `SyncToCareLinkActivity`, `www.carelink.com`). Proprietary, closed-protocol medical device software.

**Scope decision:** reverse-engineering Medtronic's sensor BLE/NFC pairing protocol is out of scope — ToS/DMCA anti-circumvention exposure on a regulated medical device, plus patient-safety risk from an unvalidated reimplementation. Every path below reaches glucose data without touching that protocol.

## 2. Getting glucose data off a Medtronic sensor legitimately

No official, live, real-time API exists for Medtronic CGM data. Every practical path is either batch/USB or community-maintained and explicitly unofficial — and **none of them are confirmed to be near-real-time**.

| Path | What it actually gives you | Status |
|---|---|---|
| **Tidepool** | Medtronic CGM data only arrives bundled inside a pump upload (630G/640G/670G etc.), via the desktop Tidepool Uploader — a USB/on-demand tool. Could be hours, days, or weeks stale depending on when the user last synced. | Official, but batch — not real-time |
| **xDrip+/Nightscout "CareLink Follower"** | Logs into the CareLink Connect web portal on the user's behalf and scrapes glucose/treatment/pump data — same technique as Nightscout's older MMConnect module. Supports Guardian Connect explicitly. | Unofficial, fragile — freshness unconfirmed |
| **xDrip+ "Companion App" mode** | Reads notifications posted by the official CareLink/Guardian app on the phone rather than polling the cloud. | Unofficial — see §3 for how this actually works |
| **GlucoDataHandler** (recommended aggregator) | MIT-licensed, actively maintained (v2.3.1, 2,000+ commits). Aggregates Nightscout, Dexcom Share, LibreLinkUp, xDrip+, AndroidAPS, Juggluco as followers, can write into Health Connect. No direct Medtronic integration, but sits cleanly downstream of any of the above. | Active, well-scoped |

**Correction from an earlier draft of this research:** the claim that CareLink-Follower latency is "under 10 minutes" was specifically checked and **refuted** during the research pass — it does not hold up. Medtronic has previously blocked this kind of automated access outright (breaking Nightscout's MMConnect module for Guardian Connect users), so realistic latency should be treated as **unknown and likely poor**, not assumed to be near the CGM's native ~5-minute reading cadence. This needs to be measured against a live account before the plan can promise anything about freshness.

**Recommendation:** if a CareLink Follower bridge is acceptable to you personally (aware of the ToS exposure and the freshness uncertainty), route its output into Nightscout or GlucoDataHandler as the single upstream source. The watch project should only ever talk to that layer, never to Medtronic directly.

## 3. Can we just listen to what the app broadcasts locally?

Checked directly against the decoded manifest (the first pass missed this — Android's binary XML stores strings as UTF-16LE, which the default `strings` tool doesn't extract without the right flags).

**Direct broadcast/intent listening: blocked by design.** The app declares a custom permission, `com.medtronic.minimed.permission.SECURE_LOCAL_BROADCAST`, gating its own internal broadcasts — normally only grantable to apps signed with the same certificate as Medtronic's. It also shows markers for non-exported receivers (`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`, an Android 13+ requirement). A third-party app cannot register to receive whatever this app broadcasts internally.

**A different mechanism might still work: Notification Listener API.** Separately from app-level broadcast permissions, Android lets a user grant any app "notification access" (`NotificationListenerService`), which can then read the *text and extras of any notification any app posts*, system-wide — no cooperation from the source app required, and it never touches Medtronic's broadcast permission or the sensor's BLE/NFC protocol. This is almost certainly what xDrip+'s "Companion App mode" (§2) actually does under the hood.

**Open question, not yet confirmed:** whether the Minimed app posts a *persistent, glanceable numeric glucose notification* (the way Dexcom's and Libre's apps do) versus only *event-based alerts* (sensor warm-up, high/low, pairing status). The manifest strings found so far lean toward the latter — titles like `BC_MESSAGE_SENSOR_WARM_UP_STARTED` are alert-style, not a persistent status line. **Next step:** actually run the app and watch its notification tray/lock screen to settle this — it changes whether the notification-listener path is viable at all.

## 4. Wear OS architecture — pending which OS version the watch actually runs

**Correction:** the original draft of this plan assumed Galaxy Watch 4's *launch* OS (Wear OS 3, API 30) and built the whole architecture recommendation around that. The specific watch this is for is reportedly running **One UI 8.0 / Wear OS 6.0** — if that's accurate, the recommendation below flips. This is now tracked as open question #1 in [open-questions.md](../research/open-questions.md) and needs to be confirmed on the actual hardware (Settings → About watch → Software version) before committing to either path.

| Approach | Needs | Fit for a custom analog + live graph face |
|---|---|---|
| **Watch Face Format (WFF)** — declarative XML, Google/Samsung's default recommendation | Wear OS 4 (API 33)+ | If the watch is actually on Wear OS 6, **this is the right path** — actively maintained, platform handles rendering/battery optimization for you |
| **Classic `WatchFaceService`** (Kotlin, Canvas rendering) | Any Wear OS | Deprecated for new Google tooling investment, but fully functional — only needed if the watch turns out to still be capped at Wear OS 3 and can't run WFF |
| **Complication APIs** | Any Wear OS | Explicitly carved out as *not* deprecated either way — this is how you expose glucose to other faces, or to your own, regardless of which path above applies |
| **Wearable Data Layer** (`DataClient`/`MessageClient`) | Any Wear OS | Phone → watch relay; syncs over direct Bluetooth, falls back to Google's cloud relay when BT is down |

**Once §1 of open-questions.md is resolved:** if WFF is available, build the dial declaratively in WFF's XML format (better battery behavior, less maintenance, the actively-supported path). If it's genuinely still Wear OS 3, fall back to classic Canvas `WatchFaceService`. Either way, separately register a `ComplicationDataSource` exposing current BG/trend so it's available to other faces too, matching how Medtronic's own Apple Watch app exposes plain-numeral complications.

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
- **Complication refresh** is capped at 5-minute intervals by Google's own guidance — which happens to match a CGM's native ~5-minute reading cadence, so there's no real cost to this ceiling *if* the upstream data is actually that fresh (see §2's open question).
- **Data Layer transmissions** should carry only state changes, not continuous streaming; each transmission wakes the receiving device.
- **Memory budget** under WFF is 10MB ambient / 100MB interactive — not directly binding for a classic Canvas face, but a reasonable design ceiling regardless (OLED burn-in, battery).

## 7. Liability

Under EU MDR, software is judged by its *declared intended purpose*, not its technical behavior — this is how Nightscout and xDrip+ avoid being treated as regulated medical devices despite displaying real BG data. xDrip+'s own posture: *"No one should use xDrip for making medical (dosing) decisions. xDrip is not a medical app."* Mirror that framing directly: an explicit, visible disclaimer that the face is informational/display-only, not validated for dosing decisions, and not affiliated with Medtronic.

## Recommended build sequence

0. **Confirm the two facts everything else depends on.** (a) What Wear OS version the actual watch runs — decides §4's architecture. (b) Whether Medtronic offers an official real-time family-following feature — may replace §2's data path entirely. Both tracked in [open-questions.md](../research/open-questions.md); resolve before writing implementation code, not after.
1. **Pick and wire the data source.** Stand up Nightscout (or point GlucoDataHandler / an xDrip+ CareLink Follower bridge at it) as the single upstream source, unless step 0(b) turns up something better. Measure actual end-to-end latency before promising anything about freshness.
2. **Settle the notification-listener question.** Run the Minimed app for a day and check whether it posts a persistent numeric glucose notification. If yes, a `NotificationListenerService` companion may be a cleaner, lower-latency path than CareLink scraping — worth prototyping before committing to §2's cloud-polling route.
3. **Build the face fresh**, against whichever architecture step 0(a) resolves to — WFF or classic Canvas — using G-Watch Wear's source and the [design concept](../design/watch-face-concept.html) as reference, not as a fork base.
4. **Implement the dial.** The Seiko-chronograph-inspired analog face plus a digital companion face — see the design doc for both, including how the BG number, trend arrow, and graph sit on each.
5. **Register the complication source.** Expose current BG/trend via `ComplicationDataSourceService` at a ≥5-minute cadence.
6. **Ship the disclaimer.** Non-medical, informational-only framing, no dosing guidance, not affiliated with Medtronic.

## Sources

Verification note: 15 claims below were independently triple-checked (3-vote adversarial verification pass); the remainder come from the same class of primary sources (official Android Developers docs, project READMEs, GitHub PRs) but that verification pass was cut short by a session limit before every vote completed. They're included because the sourcing is primary, not because they were rubber-stamped — treat anything not marked "verified 3-0" as a claim worth double-checking before it's load-bearing.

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
