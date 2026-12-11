# Publishing plan — Seven Beats

Ultimate goal (Pintai, 11 Dec 2026): publish the game. Move it from a Muse concept into an actual, real game outside Muse. Market Heroes stays the personal gift for now; Seven Beats is the publishing candidate.

## Where the game is today

- Seven Beats is a web game (HTML + JavaScript + WebAudio), built and played inside Muse.
- **Step 1 is done:** the current build is exported as a single self-contained file, `seven-beats/seven-beats.html` (3 MB), saved in this repo. That file IS the game — open it in any browser and it plays. It is the escape hatch out of Muse.
- The seven songs, character art and concept art live in the game code / local files; they still need to be split into proper source files (see below).

## The route, in order

### 1. Make it a real codebase (first, before any store)
- Split `seven-beats.html` into proper source: `src/` (game code), `assets/` (art, concept art), `music/` (the seven songs as separate files/stems, not just code), `docs/` (storyline, concept, research).
- Version everything in this repo. No more "only lives in the Muse card".
- Decide the engine:
  - **Web-native (fastest):** keep the HTML/JS game, ship it as-is. Best for itch.io and for playtesting.
  - **Godot (best for Steam/mobile long-term):** rebuild the game in Godot — real engine, proper audio latency, exports to Windows/Mac/Linux, Android/iOS, and Steam. This is a real rebuild (weeks), not a copy-paste, but it is the standard path for a rhythm game that needs tight timing.
  - Recommendation: web first for players and feedback, Godot rebuild only if the web version proves people want it.

### 2. itch.io first (days, not months)
- itch.io takes browser games directly — upload the HTML file, set a price (free or pay-what-you-want to start), publish. No approval queue, no fee to list.
- This is the honest test: do strangers play it, finish it, come back for Night versions and the Remix?
- Needs before listing: a cover image, 3–5 screenshots, a short description, and a trailer (even a 30-second phone recording of gameplay with music).

### 3. Mobile (after itch.io works)
- Wrap the web build with Capacitor (or the Godot mobile export) for App Store / Google Play.
- Costs: Apple Developer $99/year, Google Play $25 one-time. Touch timing and Bluetooth headphone latency must be tested on real phones — the calibration screen already in the game matters here.

### 4. Steam (only when the game earns it)
- Steam Direct fee: $100 per game. Needs an executable (Electron wrapper around the web build, or the Godot build), a capsule image, screenshots, trailer, store page, and achievements/cloud saves are expected by players.
- Do not rush this: Steam players judge rhythm games on audio latency and polish. The Godot rebuild is the right vehicle if Steam is the goal.

## Legal — the good news and the one check

- **Clean:** all music is original, all art is original, the story is Pintai and Kelsey's own. Nothing licensed, nothing borrowed.
- **Do not** call it a Rhythm Doctor game, use its name, art or music in store copy. "A one-button rhythm game" is fine; "inspired by the rhythm games I love" is fine.
- **Kelsey's consent:** the game is her story and likeness too. Before any public listing, Kelsey should agree to being in a published game — that is a conversation, not a checkbox.
- Names: "Pintai and Kelsey" are real people; for a public release, consider whether to keep real names or use character names.

## Quality bar before any public listing

- Pintai's own listen test: the seven songs must sound different with eyes closed.
- Human playtest on a real phone (timing, tap feel, calibration) and a real desktop.
- No placeholder text, no typos in the UI, no broken level.
- Performance: loads fast, no audio glitches, works offline once loaded.

## What it costs (rough)

- itch.io: free to list. Steam Direct: $100. Apple Developer: $99/year. Google Play: $25 once. Godot: free. Domain/hosting for a game page: optional, ~$10–15/year.
