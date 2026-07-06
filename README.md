# Glucose Watch App

A Wear OS companion that puts continuous glucose monitor (CGM) data on a Samsung Galaxy Watch face — designed to look like a real chronograph, not a clinical readout.

Several CGM manufacturers already support Apple Watch — Medtronic's own iOS companion, for one, ships proper watch complications. Android has no equivalent official path: Wear OS users are left with a phone screen, or with a landscape of community-built bridges (Nightscout, xDrip+, and similar open-source tooling) trying to close that gap themselves. This project explores what closing it properly would take — starting from a watch face someone's actually glad to wear, not a clinical readout bolted onto whatever a phone app already shows.

## What this project demonstrates

- **Platform architecture under real constraints** — weighing Wear OS's declarative Watch Face Format against the classic Canvas rendering API against actual OS version support, ambient-mode power budgets, and complication update limits, not just picking whichever is newest.
- **Rigorous, verifiable research practice** — every technical claim behind the plan (data-source freshness, platform capability, prior-art licensing/maintenance status) was independently checked before being treated as settled, with what's still unresolved tracked explicitly.
- **Ecosystem-level due diligence** — mapping the CGM data-access landscape (official platforms, open-source bridges, community tooling) by legitimacy and reliability, not by what's easiest to bolt together.
- **Original interaction design** — an analog + digital watch face built from a real chronograph's actual sub-dial layout logic, not a template reskin.

## Status: research & design complete, implementation next

Target platform: Samsung Galaxy Watch (Wear OS), Kotlin.

Full write-up in [`docs/`](docs/) — feasibility plan, design concept, open questions, and process notes.

## Disclaimer

Personal/informational project. Not a medical device. Not affiliated with or endorsed by Medtronic, Dexcom, Abbott, or any CGM/pump manufacturer. Not intended to inform dosing decisions.
