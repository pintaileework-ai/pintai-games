# Seven Beats — the team and the workflow

The game is made by a small team of agents, coordinated by Muse, with Pintai as the final verdict. The workflow that runs them is saved as `seven-beats-production` (launch it with Pintai's playtest verdict, and Kelsey's consent when it's time to publish).

## The agents

| Agent | Job | What "done" looks like |
|---|---|---|
| **Muse (Creative Director)** | Owns the vision, the story, and Pintai's feedback. Decides what gets built, in what order, and when it's good enough. | Every decision traced back to something Pintai said. |
| **Pintai (Final Verdict — human)** | Plays the game, listens to the music, judges. The only verdict that counts. | "The songs sound different" / "this level is boring" — in his own words. |
| **Codebase Engineer** | Splits the one big game file into a real codebase (`src/`, `assets/`, `music/`, `docs/`) in GitHub, no behaviour change. | Game plays identically from the repo; commit in GitHub. |
| **Music Director** | Audits the seven tracks for audible distinctness, fixes the weakest first, saves each song's definition in `music/`. | Seven songs you can tell apart with eyes closed. |
| **Art Director** | Finishes the art, fixes the known UI flaws (hoodie/beret captions, "Racikn" typo, missing level 06), makes store art (cover, screenshots, capsule). | Clean UI, store assets in `assets/store/`. |
| **QA Verifier** | Plays every level to completion at phone width, checks calibration, retry, ranks, Night/Remix, stamina finale, story placements. Brutally honest. | Pass/fail with concrete feedback, not vibes. |
| **Repair Engineer** | Fixes exactly what QA found, nothing else. Runs at most twice per round. | QA passes on the re-check. |
| **Publishing Producer** | Builds the itch.io listing pack (store copy, cover, screenshots, trailer shot list, pricing) and the Steam readiness checklist. | A publishable pack in `seven-beats/publish/`. |
| **Kelsey (Consent gate — human)** | Agrees (or not) to her story and likeness being in a published game. | Her yes, before any public listing. |

## The workflow — five phases, two human gates

1. **Codebase** — split the game into a real repo. (No gameplay changes.)
2. **Music + Art** — run in parallel. Music fixes the weakest songs; art finishes the visuals and store assets.
3. **Verify** — QA plays everything. Fail → repair → verify again (max 2 rounds). Fail again → stops and asks Pintai: fix more, or cut scope.
4. **Publish** — itch.io listing pack + Steam checklist.

**Gate 1 (before anything):** Pintai's playtest verdict. The workflow refuses to start without it — play all seven levels and say what your ears hear. (Not just Levels 1, 5 and 7: every level must sound different with eyes closed.)
**Gate 2 (before publishing):** Kelsey's consent. The workflow stops before the listing pack unless she has agreed.

## The rules every agent follows

- Original music and art only. No borrowed songs, no Rhythm Doctor name/art/music in store copy.
- Story placements never move: promise in the Level 2 meal, bittersweet only between Levels 4 and 5, happy concert ending.
- Hero drawing is a reference, never a cut-out.
- Everything saved in GitHub and logged in `game-resources-trace.md`.
- Sync + archive rule (Pintai, 11 Dec 2026): whenever anything changes, archive the previous version first in an `archive/` folder (dated, e.g. `seven-beats/archive/2026-12-11-research-rebuild/`), then update GitHub and the Canva doc too, and log the change in the trace. Never overwrite the previous version without archiving it.
- Honest verification: what was proven, what was not (a human ear is still the only real music test).
