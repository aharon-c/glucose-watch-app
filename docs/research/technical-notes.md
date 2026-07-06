# Technical notes: scope decisions explained

This doc exists so the reasoning behind two decisions in the [feasibility plan](../plans/2026-07-06-feasibility-plan.md) is written down properly, not just asserted. Both came up as direct questions during the research and deserved a real answer rather than a one-line caveat.

## Why reverse-engineering the pump/sensor BLE+NFC protocol is out of scope

The instinct to just "listen to what the pump/sensor is already saying" is reasonable — it's literally what the DIY diabetes community (OpenAPS, Loop, AndroidAPS) did for years with older Medtronic pumps. But there are three separate reasons this project draws the line at the app layer instead of the radio layer, and they're different in kind, not just degree:

### 1. Legal

The pump + CGM system is an FDA-cleared (and EU MDR-covered) closed-loop medical device. The companion app's terms of service almost certainly prohibit reverse engineering or interfacing with the device outside the approved app. Depending on how the BLE pairing is implemented, decompiling or defeating any cryptographic pairing/bonding could also raise DMCA §1201 anti-circumvention exposure in the US — there are interoperability and security-research exemptions, but they're narrow and fact-specific, not a blanket safe harbor. None of this means an individual would necessarily get sued for building something for personal/family use — the DIY-APS community has operated in this gray area for a decade largely tolerated — but "probably tolerated" is a materially different risk posture than "actually sanctioned," and worth naming honestly rather than assuming away.

### 2. Safety

This is the one that actually matters most. A parsing bug in a hobbyist BLE reimplementation doesn't just mean a UI glitch — it means a missed high or low alert for a real person. That's a different risk category from ordinary software bugs, and it's exactly why every serious DIY diabetes project (Nightscout, xDrip+, Loop, AndroidAPS) treats "read-only display, never the primary safety mechanism" as a hard rule, backed by years of community testing before being trusted as a *supplement* to — never a replacement for — the device's own official alerts. Any version of this project should inherit that same posture from day one, not back into it after something goes wrong.

### 3. It's probably not the fastest path anyway

Modern pump/CGM links (unlike the decade-old Medtronic 522/722 pumps the original OpenAPS reverse-engineering targeted) are more likely to use authenticated/encrypted BLE pairing, which makes this a real, standalone reverse-engineering project in its own right — independent of the medical-device risk above. Meanwhile there's a real possibility that Medtronic already ships an **official real-time family-following feature** for exactly this use case (the same category as Dexcom Follow / LibreLinkUp) as part of their newer pump line's connected-care ecosystem. That's now the top item in [open-questions.md](open-questions.md) — if it exists and actually gives near-real-time data, it may make the entire "should we reverse-engineer the sensor" question moot, because the legitimate path would just be better.

**Net:** this project reads glucose data at the app/cloud layer (official follow features if they exist, community follower bridges as fallback, local notification reading as another option) — never at the sensor radio layer.

### Studying the protocol is still a reasonable thing to do — as a separate track

The above is a scope boundary for the *production* data path, not a blanket "don't look at this." Protocol analysis (capturing BLE traffic via Android's Bluetooth HCI snoop log or a dedicated sniffer, examining GATT services/characteristics, understanding the pairing/bonding flow) is a legitimate, valuable security-research exercise in its own right, and could reasonably stand alone — separate from this project's actual deliverable — as its own documented piece of work.

What changes the calculus for using it as the thing this project's watch face actually depends on: (1) if the pairing uses proper encryption — likely on a modern system — defeating that specifically triggers DMCA anti-circumvention concerns in a way passive observation doesn't; (2) a bug in a research writeup is a bad look, a bug in a display real people check for glucose trends is a different category of consequence; (3) if it's encrypted, meaningful protocol study likely requires extracting pairing keys, a substantially bigger undertaking than typical BLE traffic analysis.

So: worth pursuing as its own thing if there's interest, just kept separate from — and not a dependency of — the family-facing watch face, which stays on the app/cloud-layer paths above regardless of how that research track goes.

## What the custom permission (`SECURE_LOCAL_BROADCAST`) actually means

Found while inspecting the reference APK's manifest: it declares a custom permission, `com.medtronic.minimed.permission.SECURE_LOCAL_BROADCAST`.

Plain-language version of what that does:

- Android apps can send **broadcasts** — structured messages other components (including other apps) can listen for, similar to a local pub/sub event bus. By default, if an app blasts out a broadcast without protection, *any* other app on the phone can register to receive it.
- An app can lock a broadcast down by declaring a **custom permission** and requiring that any receiver hold that permission before Android will deliver the broadcast to it.
- Custom permissions have a **protection level**. The relevant one here is `signature` — a permission Android will only grant to another app if that app is cryptographically **signed with the exact same certificate** as the app that declared the permission. Since no one outside Medtronic holds Medtronic's private signing key, **no third-party app can ever be granted this permission, full stop** — it's enforced by the Android OS itself at the permission-check step, before the broadcast is even delivered. It's not an obfuscation or a "please don't look" — it's a hard OS-level wall.
- The manifest also shows the marker `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`, which Android 13+ requires apps to declare when they register a `BroadcastReceiver` at runtime (as opposed to statically in the manifest) with the `RECEIVER_NOT_EXPORTED` flag — meaning that receiver is private to the app's own process too.

**What this means for the project:** even if a companion app were installed on the same phone, it cannot register to receive whatever the Medtronic app broadcasts internally between its own components (e.g., a freshly-decoded glucose value moving from its background service to its UI) — that path is walled off by design, not by accident.

**What's still open, separately:** Android's **Notification Listener API** is a different, OS-level mechanism — a user can manually grant any app "notification access" in system settings, and that app can then read the text/extras of *any* notification any other app posts, regardless of the posting app's own broadcast permissions. This doesn't touch `SECURE_LOCAL_BROADCAST` at all; it just reads what's already rendered in the notification tray. Whether this is actually useful here depends on whether the Medtronic app posts a persistent, glanceable glucose-value notification (like Dexcom/Libre apps do) versus only event-based alerts — unconfirmed, tracked in [open-questions.md](open-questions.md).
