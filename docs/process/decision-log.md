# Decision log / lessons learned

Running log of what happened, what got corrected, and why — kept for your own retrospective since this is your first AI-guided project. Newest entries at the top. Add to this yourself as the project continues; it's more useful as a habit than a one-time writeup.

Each entry: **what happened → what changed → why it matters going forward.**

---

## 2026-07-06 — Both blocking open questions resolved on real hardware; CareLink Connect recommendation reversed

**What happened:** the user checked the actual watch's software info (Galaxy Watch4 Classic, Wear OS 6.0 confirmed) and shared real phone screenshots showing the MiniMed Mobile app already posts a live, ongoing notification with glucose, trend, and IOB. The user also pushed back on the just-added CareLink Connect recommendation: requiring a second app on a second person's phone is a poor long-term solution for someone who'll eventually manage their own care.

**What changed:** architecture flipped to Watch Face Format (confirmed available on Wear OS 6). Data-sourcing recommendation flipped again — from "official care-partner app on a parent's phone" back to "read the notification already on the wearer's own phone" via `NotificationListenerService`, with CareLink Connect demoted to an optional, separate, parent-facing safety net rather than part of the watch's data pipeline.

**Why it matters:** the CareLink Connect recommendation was reasonable given what was known at the time (a real, sanctioned, purpose-built feature), but it optimized for "most officially sanctioned" over "simplest and most durable for the actual person using this long-term." A two-app, two-phone dependency is a real adoption/maintenance cost that's easy to miss when evaluating a data source purely on its legitimacy, without weighing who has to operate it and for how many years. Worth checking "who has to do what, ongoing, for this to keep working" as its own explicit criterion next time, not just "is this the official path."

## 2026-07-06 — Data-sourcing recommendation replaced after resolving open questions #2/#5

**What happened:** targeted follow-up research confirmed Medtronic ships an official, separate care-partner app (CareLink Connect) purpose-built for exactly this use case — a family member follows a patient's glucose remotely, no scraping involved — and separately confirmed there's no sanctioned third-party-controller interoperability pathway (ACE/iCGM) available for this pump.

**What changed:** the plan's §2 recommendation flipped from "route through a community CareLink-scraping bridge, fall back to Nightscout/GlucoDataHandler" to "use the official CareLink Connect app as the primary source." The scraping bridges are now explicitly a fallback, not the default.

**Why it matters:** the original plan's "best available option" was a reasonable read of what was known at the time, but it was a genuinely worse answer than what turned out to be available — a reminder that "unofficial community tooling" being the most-discussed option in search results doesn't mean it's actually the best one; official-but-less-documented paths are worth checking for explicitly, not just assumed absent.

## 2026-07-06 — Wear OS version assumed, not confirmed

**What happened:** the feasibility plan built its whole architecture recommendation (§4) on Galaxy Watch 4's *launch* OS, Wear OS 3 — because that's what the device shipped with in 2021. The actual target watch is reportedly on One UI 8.0 / Wear OS 6.0, several major versions ahead.

**What changed:** §4 now presents both paths conditionally and flags this as open question #1, rather than asserting the Wear OS 3 path as settled.

**Why it matters:** a device's launch OS is not its current OS, especially years later. Any hardware-dependent recommendation should be checked against the *actual unit*, not the model's original spec sheet — this should have been asked rather than assumed the first time.

## 2026-07-06 — G-Watch Wear reframed from "fork base" to "reference only"

**What happened:** the plan recommended forking G-Watch Wear as the literal starting codebase. It was actually shared as an existence-proof example (proof that the graph+arrow+BG-number-on-analog-dial layout fits on this screen), not as something to build on top of — and it's unmaintained, so forking it would mean inheriting an abandoned codebase.

**What changed:** plan and design doc both reframed it as architecture/design reference, with the actual face specified fresh in `docs/design/watch-face-concept.html`.

**Why it matters:** when someone shares a reference example, "here's proof this is possible" and "please build on top of this" are different asks — worth clarifying rather than assuming the more convenient one.

## 2026-07-06 — Checked repo visibility before writing anything context-specific

**What happened:** before documenting the real-world motivation behind this project, checked `git remote -v` and confirmed the GitHub remote is public.

**What changed:** kept committed docs generic and portfolio-appropriate (device class, user profile in the abstract) and moved anything environment- or context-specific into a gitignored local folder, never pushed.

**Why it matters:** "commit this to git" should trigger a check of *which* remote — public vs. private — before writing anything context-specific, not after. Standing habit now, not a one-time fix.

## 2026-07-06 — Manifest inspection silently returned nothing, and that was accepted at face value

**What happened:** the first pass at inspecting the reference APK's `AndroidManifest.xml` for permissions/components came back empty. That empty result was treated as "nothing interesting here" instead of "this extraction probably failed."

**What changed:** redone properly once a direct question ("why not listen to the app's broadcasts?") made the gap obvious — Android's binary XML stores strings as UTF-16LE, which the default `strings` tool doesn't decode without the right flags. The redo surfaced the `SECURE_LOCAL_BROADCAST` custom permission, a real and useful finding.

**Why it matters:** an empty result from a parsing step on data that should obviously contain something (a real app manifest has permissions) is a signal the tool broke, not that there's nothing there. Worth treating silence as suspicious by default.

## 2026-07-06 — Overstated data freshness despite having evidence otherwise

**What happened:** the first feasibility report implied the CareLink Follower path was reasonably fresh (matching the CGM's ~5-minute native cadence). The underlying research had actually adversarially checked and **refuted** a "<10 minute latency" claim — that refutation just didn't make it into the summary.

**What changed:** corrected to state plainly that no researched path is confirmed to deliver near-real-time data, and to treat the refuted claim as a real finding, not noise to smooth over.

**Why it matters:** when synthesizing a large research run, a refuted claim is information too — dropping it to make a cleaner-sounding summary is an accuracy failure, not a simplification.

## 2026-07-06 — Research report published externally by default

**What happened:** the first feasibility report was published via a hosted-artifact tool (a claude.ai link) as the default way to present a long research writeup.

**What changed:** moved to the repo as Markdown (living doc) plus an archived HTML/PDF snapshot, and this is now the default for anything durable — the hosted link stays available as a side effect but isn't the source of truth.

**Why it matters:** the right home for project documentation is wherever the project already lives (a git repo, in this case), not whichever tool happens to render nicest — especially for anything touching real medical/family context.

## 2026-07-05/06 — Verified what the reference APK actually was before researching around it

**What happened:** before running any research, the `app-example` APK was inspected directly (manifest + bytecode strings) rather than taken at face value from its folder name.

**What changed:** nothing to correct here — this is the one that worked. It surfaced that it's the real Medtronic MiniMed Mobile app (not a placeholder), which reframed the entire research scope correctly from the start: legitimate data-sourcing paths instead of sensor-protocol reverse engineering.

**Why it matters, as a habit worth keeping:** a few minutes of direct local inspection before external research paid for itself completely. Worth doing by default whenever a project references an artifact (an APK, a data file, a repo) whose actual contents haven't been confirmed yet.
