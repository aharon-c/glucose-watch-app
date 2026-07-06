# docs — index

Documentation for the glucose-watch-app project. Everything here is Markdown/HTML/PDF, readable without any tooling — open the `.md` files as text, the `.html` files in a browser, the `.pdf` files in any reader.

## Structure

| Folder | What's in it |
|---|---|
| [`plans/`](plans/) | The researched feasibility & build plan. `2026-07-06-feasibility-plan.md` is the living version — edit it as things get resolved. The `-v1-original` HTML/PDF is a frozen snapshot of the first draft, kept so you can see what changed and why (cross-referenced in `process/decision-log.md`). |
| [`design/`](design/) | The actual visual/product design concept for the watch face(s) — open `watch-face-concept.html` in a browser to see the analog and digital face mockups. |
| [`research/`](research/) | `technical-notes.md` — durable explainers for questions worth a real answer (why BLE reverse-engineering is out of scope, how the app's custom permission works). `open-questions.md` — the backlog of things that need further investigation before the plan can be trusted, ranked by how much they'd change it. |
| [`process/`](process/) | `decision-log.md` — curated lessons-learned: what happened, what got corrected, why. `captains-log.md` — the fuller chronological narrative, append-only. `handoff.md` — current status only, overwritten each checkpoint, for resuming cold in a new session. |

## Reading order, if you're catching up

1. `plans/2026-07-06-feasibility-plan.md` — start here, it's the current state of the plan.
2. `design/watch-face-concept.html` — what the actual watch face(s) should look like.
3. `research/open-questions.md` — what's still unresolved and needs real-world verification before implementation starts.
4. `research/technical-notes.md` — background on two specific scope decisions, if you want the reasoning.
5. `process/decision-log.md` — the "how did we get here" history, useful for your own review of what worked and what didn't.
