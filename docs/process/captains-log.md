# Captain's log

Append-only chronological record of what was discussed and decided in this project's work sessions. Different from `decision-log.md` (which is a curated lessons-learned list) — this is the fuller narrative, kept so a session can be reconstructed even if nothing else survives.

**Standing instruction for whoever/whatever is working this project (any model, any session):** add a new entry below at the end of every substantive chunk of work — don't wait until a natural stopping point, since the point of this file is surviving a session that *doesn't* get a clean stopping point (token ceiling, connection drop, etc.). Never edit past entries; only append. Note on timestamps: exact time-of-day isn't reliably available session-to-session, so entries are dated and ordered sequentially within a date rather than clock-stamped.

---

## 2026-07-05 — Segment 1: Initial research request and scope discovery

User asked for deep research toward a plan to build a Wear OS glucose watch face for Galaxy Watch 4, styled like a Seiko chronograph (reference photo provided), with additional references: `g-watch-reference/` (an existing Wear OS CGM watch face) and `medtronic-watch/` (Medtronic's official Apple Watch complications). Intent: use data from the app under `app-example/`.

Before running any research, inspected `app-example/app-release.apk` directly (manifest + bytecode strings) instead of trusting the folder name. Found it's the real **Medtronic MiniMed Mobile** app (package `com.medtronic.diabetes.minimedmobile.eu`), built around NFC sensor pairing, BLE communication with a Guardian/Enlite sensor, and CareLink integration — not a placeholder. This reframed the whole research scope: excluded reverse-engineering the sensor's BLE/NFC protocol (legal + safety reasons), focused on legitimate data-sourcing paths instead.

Launched a `deep-research` Workflow across 6 angles (Medtronic data sourcing, xDrip+/Nightscout follower support, Wear OS 3/4 architecture, prior open-source art, Galaxy Watch 4 power/feasibility, regulatory/liability). The workflow hit a session/token limit partway through its adversarial-verification phase — recovered 15 fully triple-verified claims plus additional primary-sourced-but-not-independently-verified claims directly from the run's journal rather than treating the run as a loss, and marked the distinction explicitly in the output.

Synthesized findings into a feasibility report and published it via the Artifact tool (a hosted claude.ai link).

## 2026-07-06 — Segment 2: Corrections after review

User asked three pointed questions about the published report:

1. Why publish externally instead of keeping it in the repo? → No good reason — agreed to default to repo-based docs for a git project going forward.
2. Challenged the report's implied "near real-time" glucose data freshness → Checked the underlying research and found it had actually adversarially **refuted** a "<10 minute latency" claim; the report shouldn't have implied freshness. Corrected to state plainly that no researched path is confirmed near-real-time.
3. Asked why not just listen to the app's local broadcasts → Re-inspected the APK manifest properly (the first pass used macOS `strings` without UTF-16LE decoding, which is why it silently returned nothing — Android's binary XML stores strings that way). The redo found the app declares a custom `SECURE_LOCAL_BROADCAST` signature-level permission blocking third-party broadcast listening, and surfaced the Notification Listener API as a separate, still-open mechanism.

Saved the corrected report into the repo (`docs/glucose-watch-feasibility.md`).

## 2026-07-06 — Segment 3: Full docs restructuring, privacy, and the real motivation

User asked to also archive the original artifact as HTML+PDF in the repo, asked for the public artifact link to be taken down, and asked for deeper explanations of the BLE reverse-engineering scope decision and the custom permission — while sharing the real motivation: a family member, age 12, Type 1 diabetic, on a Medtronic 780G pump with a Guardian CGM sensor, target device a Samsung Galaxy Watch 4 (reported as One UI 8.0 / Wear OS 6.0).

Discovered the GitHub remote (`aharon-c/glucose-watch-app`) is **public** — paused before writing anything identifying and asked how to handle it. User decided: keep committed docs generic, real specifics go in a gitignored local folder; framed as durable rather than situational, since Type 1 diabetes is lifelong even though the specific pump/CGM hardware will change over the years.

Installed Playwright + a local Chromium build (no PDF-export tool existed on the machine) to render the HTML report to PDF.

Built the full `docs/` structure: `plans/`, `design/`, `research/`, `process/`, `private/`, plus `.gitignore`. Wrote `technical-notes.md` (BLE reverse-engineering rationale, custom permission explainer), `open-questions.md` (backlog, headlined by a Wear OS 3-vs-6 discrepancy the user flagged — the plan had assumed the device's 2021 launch OS rather than its actual current OS), `watch-face-concept.html` (analog + digital watch face design with CSS-built mockups), `decision-log.md` (curated lessons-learned), `docs/README.md` (index).

Corrected the feasibility plan: reframed G-Watch Wear from "fork this as the base" to "reference/inspiration only" (it's unmaintained, and was shared as an existence-proof, not something to build on top of — a distinction the user had to point out). Archived the original artifact as `docs/plans/2026-07-06-feasibility-plan-v1-original.{html,pdf}` with a superseded banner; kept the corrected version as the living `docs/plans/2026-07-06-feasibility-plan.md`.

## 2026-07-06 — Segment 4: Portfolio framing corrections

User clarified the repo's actual purpose: a portfolio piece for recruiters/hiring managers, not just a private project. Several corrections followed from that:

- Dropped `Co-Authored-By: Claude` commit trailers as a standing preference — saved to both the memory system and `~/.claude/CLAUDE.md` (global, applies across projects), since the user wants to demonstrate AI-tool fluency without it reading as "the AI did the work."
- Stripped meta-narration about the private folder from `docs/README.md` and a `decision-log.md` entry — having a gitignored folder is unremarkable; writing a paragraph explaining "here's what we hid and why" draws exactly the attention the user didn't want.
- Added `image_example/` to `.gitignore` alongside `app-example/` — both contain third-party copyrighted material (product/marketing photos, an APK) with no place in a public portfolio repo.
- **Mistake, caught by the user:** created a project-root `CLAUDE.md` that narrated the private-folder/ToS reasoning directly — exactly the meta-commentary being removed, and it would have been committed to the public repo since it lived in the working tree. Deleted immediately. Correct instructions moved to `~/.claude/CLAUDE.md` (outside any git repo, never pushed anywhere).
- Corrected an unnecessary `export PATH=...` habit before `python3 -m X` invocations — module/script invocation doesn't need `$PATH` changes, only direct binary invocation does. Caught by the user.
- Iterated on the root `README.md` across several rounds: dropped the self-congratulatory "this project doubles as an AI-collaboration exercise" framing, dropped a phrase hinting at personal stakes ("reliability that matters here"), dropped headlining APK inspection as a public "skills" bullet (raises visibility of an activity that's mild in practice but unnecessary to spotlight next to a specific real company's product). Corrected the opening pitch: the actual gap is Android/Wear OS specifically — Medtronic already ships Apple Watch complications on iOS — not "CGM apps stop at a phone screen" generically. Clarified `docs/README.md` (technical index) and root `README.md` (portfolio pitch) are intentionally two different documents for two different readers, not a duplication to consolidate.
- Committed and pushed the full docs tree plus root `README.md` and `.gitignore` to `origin/fable5_try`, without an AI co-authorship trailer.

## 2026-07-06 — Segment 5: Follow-ups, the learning-track question, and process infrastructure

User revisited two earlier questions (custom permission mechanics, the Notification Listener alternative) — both were already answered in `technical-notes.md`; pointed there and recapped inline.

User asked why BLE/NFC reverse-engineering can't be pursued at all, given this is explicitly framed as a learning project. Answered by separating two different things: studying the protocol as an independent security-research/portfolio exercise (genuinely encouraged, fits the user's cyber background) versus using a hobbyist reimplementation as the *production* data path for actual daily family use (still out of scope — legal exposure changes materially if the link turns out to be encrypted, the safety stakes of a live daily-use display are categorically different from a research writeup, and it's probably a bigger standalone undertaking than it looks like). Added this distinction to `technical-notes.md` rather than leaving it only in conversation.

Recapped plan status: research/design substantively complete, but implementation is gated on two blocking open questions that need hands-on hardware checks (actual Wear OS version on the watch; whether the Medtronic app posts a persistent glucose notification), not more research. Proposed a resumable next-phase kickoff prompt built around treating `docs/` as external state — read-first, update-and-commit incrementally — so a token-limit cutoff mid-session doesn't lose work.

User then asked for three things before starting further research: (1) this file, (2) a live-maintained handoff/status doc (`handoff.md`) distinct from this narrative log, and (3) a prepared, standalone prompt + background for the BLE/NFC security-research learning track, kept in `docs/private/` since actually running it will reference real hardware specifics. All three created this segment.

## 2026-07-06 — Segment 6: Resolved open questions #2 and #5 — data-sourcing recommendation changed

Ran targeted web searches (not a full deep-research workflow — these were two bounded questions) on: whether Medtronic offers an official real-time family-following feature, and whether a sanctioned iCGM/ACE third-party interoperability pathway exists for this pump.

**Open question #2 — resolved, yes.** Medtronic ships a separate official app, **CareLink™ Connect** (`com.medtronic.diabetes.carepartner`), distinct from the patient-facing MiniMed Mobile app inspected earlier. A family member installs it on their own phone and follows up to 5 people's glucose remotely — levels, graphs, trends, configurable high/low alerts (default delay: 0 min low, 10 min high). Medtronic's own docs still frame it as a secondary display, not a guaranteed real-time replacement for the primary device. This is a materially better, fully sanctioned answer than the scraping-based recommendation the plan had — updated `docs/plans/2026-07-06-feasibility-plan.md` §2 and the bottom-line table accordingly, and rescoped open question #3 (persistent notification check) from the patient app to this care-partner app.

**Open question #5 — resolved, no.** Medtronic and Tidepool discontinued their planned Loop-interoperable pump partnership; no FDA "Alternate Controller Enabled" (ACE) clearance exists for the Medtronic 780G in the US (unlike Insulet/Tandem, which do have ACE/iAGC clearances), so Tidepool Loop can't legitimately pair with this pump regardless of its own 2023 FDA clearance. A September 2025 FDA clearance lets the 780G work with Abbott's "Instinct" sensor, but that's sensor-level interoperability Medtronic itself supports, not a third-party-controller pathway — doesn't change the conclusion.

Updated `open-questions.md`, `decision-log.md`, the feasibility plan (§2, bottom-line table, build sequence, sources), and this log. Next: continue toward resolving #1 and #3 (both need hands-on hardware access) before any implementation starts.

## 2026-07-06 — Segment 7: Both blocking questions resolved on real hardware — recommendation reversed again

User provided the actual answers directly: a screenshot of the Galaxy Watch4 Classic's software-info screen confirming **Wear OS 6.0** (One UI 8.0 Watch, SM-R885F), and phone screenshots showing the MiniMed Mobile app's actual notification — a live, ongoing display of glucose value, trend arrow, and active insulin (IOB), updating over time rather than firing once as a discrete alert.

User also pushed back on the CareLink Connect recommendation from the prior segment: requiring a second app on a second person's (parent's) phone is a poor long-term solution, especially once the wearer is old enough to manage their own care without a parent in the loop.

Both corrections landed together: architecture flipped to **Watch Face Format** (confirmed available, well past its Wear OS 4 minimum) instead of the classic Canvas fallback. Data source flipped from "CareLink Connect on a parent's phone" back to **reading the notification already on the wearer's own phone** via `NotificationListenerService` — no second app, no second person, no cloud dependency. CareLink Connect demoted to an optional, independent, parent-facing safety net, not part of the watch's data pipeline.

Updated `open-questions.md` (#1, #2, #3, #4, #5 all resolved or resolved-adjacent), the feasibility plan (bottom line, §2, §3, §4, §6, build sequence, sources), `decision-log.md`, and this log. The plan is now considerably more concrete than at any prior point — both facts it had been hedging on are confirmed directly on the actual hardware, not inferred or assumed. Committed real, personal device screenshots were **not** added to the repo (they contain live glucose/insulin readings tied to today's date); findings are described in the docs without reproducing the literal captured values.
