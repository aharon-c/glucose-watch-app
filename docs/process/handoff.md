# Handoff / current status

This file reflects the current state only — it gets overwritten at each checkpoint, not appended to. For history, see `captains-log.md`. For curated lessons, see `decision-log.md`.

**Last updated:** 2026-07-06, after both blocking open questions were resolved on real hardware.

## Where things stand

- **All blocking open questions resolved.** Wear OS version confirmed (6.0, Galaxy Watch4 Classic) → architecture is **Watch Face Format**. Notification content confirmed (live glucose/trend/IOB on the wearer's own phone) → data source is **`NotificationListenerService` reading that notification directly**, no second app/person required. CareLink Connect is now an optional, separate, parent-facing view only.
- **Docs are current** as of this checkpoint: `docs/plans/2026-07-06-feasibility-plan.md`, `docs/research/open-questions.md`, `docs/process/decision-log.md`, `docs/process/captains-log.md` all reflect the final recommendation. **Not yet committed** — see next action.
- **Implementation is now unblocked.** The build sequence in the plan's final section is ready to follow: phone-side `NotificationListenerService` companion first (confirm structured extras vs. text parsing), then the WFF watch face, then the Data Layer relay, then the complication source.
- **Separate track, not blocking any of the above:** BLE/NFC protocol security-research learning exercise prep lives in `docs/private/ble-nfc-protocol-research-track.md` (gitignored).
- **Real device screenshots** used to resolve these questions (`image_example/screenshots/`) are gitignored and were not added to the repo — they contain live glucose/insulin readings. Findings are described in committed docs without the literal captured values.

## Immediate next action

Commit this research update (open-questions.md, plan, decision-log, captains-log — one commit, this batch only). After that, the next real milestone is starting implementation per the plan's build sequence, starting with the phone-side notification listener.

## To resume this project cold, in a new session (any model)

1. Read, in order: `README.md` → `docs/research/open-questions.md` → `docs/plans/2026-07-06-feasibility-plan.md` → this file → the last 1-2 entries of `docs/process/captains-log.md`.
2. Check with the user whether open questions #1 and #2 have been resolved since this file was last updated — they require physical hardware access this assistant doesn't have.
3. Do not start Android Studio / Kotlin implementation until #1 and #2 are resolved — they determine the watch face architecture (Watch Face Format vs. classic Canvas) and the data-sourcing recommendation respectively.
4. As you make progress: update `open-questions.md` and this file immediately, don't batch it for later. Append to `captains-log.md` at the end of each substantive chunk of work. Commit incrementally — one resolved question or one meaningful change per commit, not one giant commit at the end. The point of all of the above is that a token-limit cutoff mid-session should never lose work that isn't already on disk and committed.
