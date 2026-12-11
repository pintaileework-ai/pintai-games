# Game resources — trace

Pintai's rule (11 Dec 2026): when building the games, use GitHub and Canva to search for the resources needed or to create them, save them there as well, and leave a trace here so he can follow it.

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

## How new resources get added

1. Search GitHub / Canva first for an existing resource; if none fits, create it.
2. Save the resource in GitHub (repo) and/or Canva (design) as well as in the game.
3. Add a row to the table above with the date, game, source, use, and the saved-copy link.
4. Tell Pintai the row was added, with the link.
