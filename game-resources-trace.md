# Game resources — trace

Pintai's rule (11 Dec 2026): GitHub and Canva access is for searching and using whatever resources are needed whenever building the games, so Muse is not limited — not just storage. Search GitHub / Canva first for code, art, music or designs a build needs, use what fits, create what doesn't exist, save it back there as well, and leave a trace here so he can follow it.

Sync + archive rule (Pintai, 11 Dec 2026): whenever there are changes to the games, always update GitHub and Canva, and archive the previous version first in an `archive/` folder before updating. Never overwrite a previous version without archiving it. Archive folders are dated, e.g. `seven-beats/archive/2026-12-11-research-rebuild/`.

Every resource used in Market Heroes (`video-game`) and Seven Beats (`seven-beats`) gets one row: what it is, where it came from, where the game uses it, and where the saved copy lives (GitHub repo / Canva design). Nothing is used without a row here.

## GitHub / Canva status

- GitHub: OAuth connected (11 Dec 2026, identity `pintaileework-ai`). Repo `pintaileework-ai/pintai-games` created by Pintai 11 Dec 2026 (public — he created it public, not private). First push 11 Dec 2026: README.md + this trace, commit `0d998b6a00340f58159a8c8941480247f1ec627f`, verified by reading README back from GitHub. Repo: https://github.com/pintaileework-ai/pintai-games
- Note: the GitHub connector's snapshot push only handles UTF-8 text files — the hero drawing PNG (binary) cannot be pushed this way. It will need a GitHub web upload or a Canva copy instead.
- Canva: connected (11 Dec 2026). No game designs made in Canva yet.

## Resources so far

| Date | Game | Resource | Source | Used in | Saved copy |
|---|---|---|---|---|---|
| 10 Dec 2026 | Market Heroes | Tokyo market photo (Pintai + Kelsey) | Pintai's upload `~/workspace/user/files/21800E6C-...jpg` | Reference for hero drawing | Local file only (for now) |
| 10 Dec 2026 | Market Heroes | Hero drawing (Pintai + Kelsey, full body) | Generated from the photo | Title screen reference portrait, character design reference | `~/workspace/market-heroes-game/media-generation-market-heroes-0-....png`, and `assets/heroes.png` in the game |
| 11 Dec 2026 | Seven Beats | 7 original songs (Market Morning, Simmer Down Chef, Mall Drums, Couch Co-op, Out the Fire Exit, Platform Sprint, Someday Live) | Composed in code (WebAudio synth), no borrowed music | One song per level | In the game code only — to be saved as separate files in GitHub once a repo is chosen |
| 11 Dec 2026 | Seven Beats | Character art | Drawn from the hero drawing (reference only, per Pintai 11 Dec 2026) | Menu, cutscenes, stages | In the game code only — to be saved in GitHub / Canva once chosen |
| 11 Dec 2026 | Seven Beats | Character silhouette reference sheet | Generated concept art (Muse media) from the hero drawing | Character design reference, per-level outfits | `~/workspace/seven-beats-concept-art/media-generation-seven-beats-character-silhouet-0-6d7899ce-4573-4bf2-9bac-5359766b3f10.webp` — local only (binary, GitHub connector can't push it) |
| 11 Dec 2026 | Seven Beats | Environment concepts (7 levels) | Generated concept art (Muse media) | Stage design reference for all 7 levels | `~/workspace/seven-beats-concept-art/media-generation-seven-beats-environment-concep-0-6ea53d4b-325f-4f9a-b3b3-d16c60c6775b.webp` — local only |
| 11 Dec 2026 | Seven Beats | UI style guide | Generated concept art (Muse media) | Start menu, level select, HUD, results, Date Journal style reference | `~/workspace/seven-beats-concept-art/media-generation-seven-beats-ui-style-reference-0-437e37eb-8f3a-4618-835c-626f259acb63.webp` — local only; note: its character drawing is off (hoodie/beret, not their outfits) and has typos — reference only, to be corrected |
| 11 Dec 2026 | Seven Beats | Character silhouette sheet v2 | Generated concept art (Muse media), revised from v1 | True solid-black silhouettes, per-level outfits | `~/workspace/seven-beats-concept-art/media-generation-seven-beats-character-silhouet-0-2e08f85f-2d49-4eaf-a6b9-b962ffac73af.webp` — local only |
| 11 Dec 2026 | Seven Beats | Environment concepts v2 | Generated concept art (Muse media), revised from v1 | Stronger mood/lighting per level; Level 6 now a rushing crowd, Level 7 confetti + Taipei skyline | `~/workspace/seven-beats-concept-art/media-generation-seven-beats-environment-concep-0-54f4ea13-4202-49c2-90fc-4d92d96d957c.webp` — local only |
| 11 Dec 2026 | Seven Beats | UI style guide v2 | Generated concept art (Muse media), revised from v1 | Characters now correct (striped shirt + glasses + bag; sunglasses + black knit over grey). Small caption text still wrong (hoodie/beret) and journal still has "Racikn" typo and skips 06 — needs one more text pass | `~/workspace/seven-beats-concept-art/media-generation-seven-beats-ui-style-reference-0-4900da9f-4122-4074-b215-ac8bd0b9959c.webp` — local only |
| 11 Dec 2026 | Both games | Storyline (`storyline.md`) | Written from Pintai's own corrections (11 Dec 2026) | The full shared story: acts, promise in the Level 2 meal, bittersweet only between Levels 4-5, concert ending | GitHub `pintaileework-ai/pintai-games` (storyline.md, commit `d13acea2`); Canva doc "Seven Beats & Market Heroes — Storyline and Concept" — https://canva.link/et3t2v1vipuiv4m (design DAHdZ8-jjwY, 1 page) |
| 11 Dec 2026 | Both games | Concept (`concept.md`) | Written from the game plans (11 Dec 2026) | Market Heroes 7 genres + final full game; Seven Beats genres, progressive counting, presentation, structure, characters | GitHub `pintaileework-ai/pintai-games` (concept.md, commit `d13acea2`); same Canva doc as above — https://canva.link/et3t2v1vipuiv4m |
| 11 Dec 2026 | Seven Beats | Rhythm Doctor research report | Deep web research (developer interview, PC Gamer, Rhythm Doctor wiki, Steam/Bandcamp OST) | Informs the research-based Seven Beats rebuild: song-is-the-level, one concept per level, two heartbeats merging, ranks, calibration | GitHub `pintaileework-ai/pintai-games` (`research/rhythm-doctor-and-one-button-rhythm-games.md`) |
| 11 Dec 2026 | Seven Beats | Full game export (`seven-beats.html`) | Exported from the Muse build (research-based rebuild, 11 Dec 2026) | The actual playable game as one self-contained file — the first step out of Muse toward publishing | GitHub `pintaileework-ai/pintai-games` (`seven-beats/seven-beats.html`, 3 MB) |
| 11 Dec 2026 | Seven Beats | Publishing plan (`publishing-plan.md`) | Written 11 Dec 2026 — ultimate goal is to publish | Route: real codebase → itch.io → mobile → Steam; engine choice, legal, quality bar, costs | GitHub `pintaileework-ai/pintai-games` (`publishing-plan.md`) |
| 11 Dec 2026 | Seven Beats | Production workflow + team (`seven-beats-production`, `seven-beats-team.md`) | Created 11 Dec 2026 at Pintai's request | Agents: Codebase Engineer, Music Director, Art Director, QA Verifier, Repair Engineer, Publishing Producer, Muse as Creative Director; Pintai = final verdict, Kelsey = consent gate. Five phases: codebase → music+art → verify/repair → publish | Workflow saved in Muse; team doc in GitHub `pintaileework-ai/pintai-games` (`seven-beats-team.md`) |
| 11 Dec 2026 | Seven Beats | Playtest-unlock build (`seven-beats.html`, all 7 levels open) | Edit to the Muse build, 11 Dec 2026: unlock logic only — all seven main levels selectable from menu + Date Journal; Night/Remix still gated. Music unchanged in this edit (distinct genre arrangers/tempos from the research rebuild) | The current playable game | Previous version (research rebuild, pre-unlock) archived first in GitHub `seven-beats/archive/2026-12-11-research-rebuild/seven-beats.html` and locally in `~/workspace/your_files/seven-beats/archive/2026-12-11-research-rebuild/`; new version at GitHub `seven-beats/seven-beats.html`. Canva storyline/concept doc updated with a version note (design DAHdZ8-jjwY) |

## How new resources get added

1. Search GitHub / Canva first for an existing resource; if none fits, create it.
2. Save the resource in GitHub (repo) and/or Canva (design) as well as in the game.
3. Add a row to the table above with the date, game, source, use, and the saved-copy link.
4. Tell Pintai the row was added, with the link.
