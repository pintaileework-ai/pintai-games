# Rhythm Doctor and one-button rhythm games — research report

**Read:** 11 December 2026. **Method:** web-index search + text fetch of primary sources (developer interview, reviews, fan wiki, Steam/Bandcamp OST pages). No live-browser playtest was done, so gameplay facts below are **index-verified** (two or more sources agreeing where stated), not `verified live`. Recommendations in §5 are synthesis from those sources, labelled as such.

## Summary

Rhythm Doctor (7th Beat Games, Early Access 26 Feb 2021, 1.0 on 6 Dec 2025, $20) is the reference design for this rebuild: one button, press on the 7th beat of a 7-beat loop, with difficulty coming from *what the music does* — polyrhythms, swing, silent beats, skipped beats, holds, freezes and visual sabotage — not from more buttons. Its variety comes from a strict formula per level: **one rhythm-theory idea = one patient/disease = one genre + one visual world + one story beat**, taught first with full cues and then with cues stripped away. Its soundtrack (64-track official OST, mainly fizzd/Hafiz Azman, celesti whispers and Riya) works because the song *is* the level: it must introduce the mechanic, evolve it, and its intensity curve *is* the difficulty curve. Its story works because the fiction justifies the mechanic (a heartbeat *is* a rhythm) and because lyrics, recurring characters and gameplay itself — two heartbeats syncing, a heartbeat steadying — carry emotion that dialogue alone could not.

For a 7-level, original-music-only, phone-and-desktop love story, copy the formula, not the content: one new mechanic per level, one distinct genre/tempo/palette per level, a romance arc told through the two lovers' rhythms converging, generous timing windows with a B-rank pass bar, no mid-song fail except a stamina-style finale, instant retry, and an audio-clock + calibration-first implementation.

---

## 1. Rhythm Doctor core gameplay

### 1.1 The 7th-beat mechanic

- **Core rule.** Each patient has a row (an EKG line). The row plays 7 equally spaced beats; the player presses a single button — normally the spacebar — **on the 7th beat** to defibrillate in time with the heartbeat.
  - Wiki: "The patient's row will play a set of 7 equally-spaced beats, and the player must press on the 7th." — https://wiki.rhythm.cafe/page/Rhythm_Doctor
  - Steam description (via aggregator): "Slam your spacebar in perfect time on the 7th beat" — https://geekyalien.uk/game/774181-rhythm-doctor
- **Why 7, why one button.** Lead designer/composer Hafiz Azman says the seed idea was *polyrhythms* — keeping different rhythms in each hand at once — and that Rhythm Heaven proved a 1–2-button rhythm game could work. The one-button constraint then became a self-imposed challenge: "see how far I could go without ever introducing a second button… a useful guide rail to ensure we stuck to the mission of avoiding anything dexterity related." It also made mechanics easier to make blind-friendly, since there are no button prompts to watch — a second design goal was that every mechanic be playable blind, without sighted assistance or memorisation.
  - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
- **Second core style: the Oneshot / SVT beat.** A two-beat pattern, press on the **2nd** beat — "think of it like a kick-snare pattern." Because there is only one beat of anticipation and no reference for when to hit, oneshots follow a *consistent, looping pattern cued by the Nurse beforehand*.
  - https://wiki.rhythm.cafe/page/Rhythm_Doctor

### 1.2 Visual and auditory cues — pulse, beat bar, rows

- **The travelling pulse.** "Rhythm Doctor asks the player to watch a patient's pulse move down a green EKG line until it reaches the right-hand side of the screen. That's generally on the seventh beat." (writer Kyle Labriola, in the Game Developer interview). The pulse is therefore both the note highway and the fiction: it *is* the heartbeat on a monitor.
  - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
- **Each beat type looks and feels different — deliberately.** From the same interview:
  - Classic 7-beat pulses "pop up along the EKG in a really mechanical, staccato way."
  - Two-beat SVT beats "form a big bubble on the EKG and then slide across the screen smoothly."
  - Held beats "require the player to hold the spacebar, so each pulse builds up tension before popping up."
  - "Huge red X's where the pulses are silent, and even pulses frozen in ice to show that their timing will be delayed."
  - The animations "teach you how it should 'feel' to keep count in your head. It should feel staccato, or… like a sliding call-and-response, or… a building of tension. They also have to all look distinct so that players can play a level with four EKG rows running simultaneously without them all looking the same."
  - **Design lesson:** do not use one generic note skin recoloured. Give each mechanic a distinct *motion* (pop / slide / swell / frozen), so simultaneous rows stay readable.
- **Audio telegraphing.** PC Gamer: mechanics are "audially telegraphed in a way that never feels like it's interfering with the music, but is plenty clear enough to clue me in to how I need to respond" — e.g. the Nurse's spoken count/shotcall for multi-hit notes. The game trusts ears over eyes, in the Rhythm Heaven tradition.
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/
- **On-beat / off-beat and multiple rows.** The mission asked about "on-beat/off-beat rows": in Rhythm Doctor the equivalent is *multiple patient rows running at once*, sometimes on different rhythms (polyrhythm) or off-beat relative to each other, plus off-beat/syncopated and swing variants of the same row. The wiki's gimmick list is: Classic Beats, Row Xs, Insomniac Beats, Skipshots, Swing, Holds, Free Time Beats, Squareshots, Subdivision Beats, Freeze Beats, Burn Beats, Blast Beats, Syncopation, plus "Window Dance" (the game window itself moves/dances).
  - https://wiki.rhythm.cafe/index.php?title=Main_Page&oldid=2612
  - PC Gamer confirms layering: "Rhythm Doctor begins to layer them by giving me multiple patients to look after at once, or switching up the timing at a moment's notice."
- **Distraction as a mechanic.** Later levels deliberately sabotage the cues: the window glitches, degrades, moves around the monitor, fakes a freeze, floods the screen with fake notifications/ads, or hides the line — forcing the player to keep the rhythm internally. PC Gamer singles this out as the game's signature: it "stop[s] Rhythm Doctor from being nothing more than a pulsing EKG line," and the tricks "never overstay their welcome… peppered in just enough."
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/
  - **Caution for a rebuild:** use distraction sparingly and only *after* the player has internalised the pattern — it is a payoff, not a teaching tool.

### 1.3 How levels teach progressively

- **One concept per level, taught like an instrument drill.** Azman: "It's about identifying a particular topic of rhythm theory and then making a music track and level design that communicates that idea with a few different variations. This is similar to practice drills for playing actual musical instruments — for example: Hanon's famous piano exercises or the Suzuki method on the violin." Mechanics are pop-music rhythm ideas (swing, SVT 2-and-4, skipped beats) made *feelable*, not lectured.
  - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
- **The prototype became a late level.** Azman's first polyrhythm prototype was "much too steep of a learning curve" for playtesters, "and that's how the prototype became a late level in the game, and levels were added before that to build the player up to this idea." **Lesson:** design the hardest level first, then backfill the teaching ramp.
- **Tutorial structure.** Almost every new mechanic gets a short tutorial, usually featuring the same demo patient (a farmer called Hugh) and a counting Nurse who herself has lore (a Chinese nurse learning English, also a pianist). PC Gamer notes this gives tutorials colour, but also flags the game's one real pacing flaw: "Whenever I finished a level, I just wanted to jump right into the next one… I was often stymied by dialogue and tutorials" and the story can feel "overwritten." **Lesson for a 7-level game: keep each tutorial to one screen / one practice loop, skippable on replay.**
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/
- **Structure.** 20+ handmade levels across six acts (1.0), linear unlock, each act ending in a Boss level that combines that act's mechanics and adds at least one new element. "Night Shift" harder/remixed versions of a level unlock at A-rank or higher. Intermission levels have no notes at all — pure story breathing room.
  - https://www.edgechat.ai/rhythm-doctor ; https://en.namu.wiki/w/Rhythm%20Doctor/%EC%8A%A4%ED%86%A0%EB%AA%A8%EB%93%9C ; https://www.gamegrin.com/reviews/rhythm-doctor-review/

### 1.4 Difficulty and rank systems

- **Ranks are miss-counts, not points.** Ranks run S, A, B, C, D, F; S = zero misses; thresholds differ per level, with +/− modifiers for accuracy. A star on the level-select "pager" marks completion; a scroll marks S-rank.
  - https://wiki.rhythm.cafe/page/Achievements
- **Pass bar is B.** "You can clear the level if you receive a B rank or higher" and act completion requires B+ on all levels plus the Boss. This is deliberately forgiving: a player can miss a fair number of beats and still advance.
  - https://en.namu.wiki/w/Rhythm%20Doctor/%EC%8A%A4%ED%86%A0%EB%AA%A8%EB%93%9C ; https://www.gamegrin.com/reviews/rhythm-doctor-review/
- **Regular levels cannot be failed mid-song.** "Unlike regular levels where you can play to the end no matter how wrong you are" — you always hear the whole song and get a rank. Only most Boss levels can end early: they add **stamina** — patient stamina vs virus stamina; hits drain the virus, misses drain the patient, and empty patient stamina = immediate game over. Boss results are fail / clear / perfect rather than a letter rank.
  - https://en.namu.wiki/w/Rhythm%20Doctor/%EC%8A%A4%ED%86%A0%EB%AA%A8%EB%93%9C
- **Feedback on a hit.** A perfectly timed hit produces a small firework burst (GameGrin) — a tiny, repeatable juice moment on the exact beat that matters.
  - https://www.gamegrin.com/reviews/rhythm-doctor-review/

### 1.5 What makes levels feel distinct

Not chart density — **identity per level**: a different patient, disease (= mechanic), genre, visual world, and story vignette, plus a different *way the screen itself behaves*. Examples cited by reviewers: a samurai (techno discipline), a barista serving a whole city of coffee drinkers in one tiny hospital (rush-hour chaos), a baseball star's home-run counter ticking up as he swings, an insomniac swordsman who hasn't slept in seven years, a Wi-Fi-jamming virus. PC Gamer: "Everything has a purpose… Every single second is trying to do something: make me laugh, cry, lose my mind, or simply hit the spacebar."
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/ ; https://www.gamegrin.com/reviews/rhythm-doctor-review/

---

## 2. Rhythm Doctor music

### 2.1 Who composes it, and how much there is

- Lead designer **Hafiz Azman (fizzd)** is lead composer; other core composers are **celesti whispers** and **Riya**, plus guests (Patriice, Aethoro, Patricia Taxxon, vocalists Yeo, foxi, Dianna, Kai Zawawi, Brendan De Cruz, Jyi Sim for Chinese versions). The official OST is **64 tracks** covering levels, menus and cutscenes, including English and Chinese versions of several vocal songs.
  - https://store.steampowered.com/app/1588900/Rhythm_Doctor_OST/ ; https://7thbeat.bandcamp.com/album/rhythm-doctor-ost
- Tools: FL Studio, REAPER, Unity (per the Game Developer interview). The game won the **IGF Excellence in Audio award (2024)**.
  - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor

### 2.2 How a track is composed per level — the song *is* the level

- Azman: "The unique aspect of audio in music games like Rhythm Doctor is that, rather than the song reinforcing the level's mood or themes like it'd be for most games, **the song itself is the level**. There are a few requirements for the song as a result: it has to introduce the musical gameplay mechanic in a clear way and evolve that mechanic throughout the song… There's a lot of bouncing between the level editor and our music programs while a new level is being made."
  - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
- **Intensity graph = difficulty graph.** "We also have to think about the overall intensity graph of the song over time. For boss levels, for example, we may want the intensity to continuously build up to a big climax. This is not just for mood… but also for increasing the difficulty for each phase of the boss because more intense and complex music generally would have trickier beats."
- **Practical consequence for a rebuild:** compose chart-first. Decide the mechanic's rhythmic pattern, write a loop that *states* it plainly (clean drums, countable pulse), then add variations (fills, drops, key/tempo shifts) that *are* the chart's later sections. Do not write a finished song and then try to fit notes to it.

### 2.3 Genres, tempos and why it feels varied, not repetitive

- **Genre range (reviewer- and OST-verified):** techno and dubstep ("Samurai Techno", "Samurai Dubstep"), lo-fi hip-hop ("Lo-fi Hip-Hop Beats To Treat Patients To"), drum & bass, guitar rock, soulful ballads, radio-pop love duets ("All the Times", "One Shift More"), Broadway-style musical numbers, milonga/tango ("A Milonga for Two (and Four Birds)"), classical-tinged piano ("Steinway", "Distant Duet"), and joke/meme tracks ("Beans Hopper", "Puff Piece"). PC Gamer: "from chill lo-fi beats, to drum and bass, to love songs, to rip-roaring guitar tracks… both vocal and pure instrumental tracks… absolute earworms."
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/ ; https://store.steampowered.com/app/1588900/Rhythm_Doctor_OST/
- **Why variety works — three separate axes change at once:**
  1. **Genre/instrumentation** changes (synth vs piano vs guitar vs vocal).
  2. **Rhythm concept** changes (each level = a different theory idea).
  3. **Story function** changes — Labriola: sometimes song-first (Act 2 ends with a "radio" pop love duet; Act 3 with a Broadway-style musical pulling from *Les Misérables*, so "the style of song influences the story and how we want the characters to be pouring their hearts out"), sometimes life-first (burnout, creativity, career stress).
  - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
- **Motivic reuse without repetition.** The OST reuses material *as variation*: "Samurai Dubstep" is a remix of "Samurai Techno"; "Logan and Hailey" is based on "Intimate"; "Insomniac Healed" on "Battleworn Insomniac"; several tracks are arrangements of the Tutorial theme. This is a cheap, effective trick for a small game: **reprise a lovers' motif in a new genre/tempo per level** so the soundtrack feels unified *and* fresh.
  - https://musicbrainz.org/release/e33025bc-d86a-4b61-a606-9f1ec6a092ce
- **Vocal songs as story delivery.** Several songs feature lyrics sung by the patients themselves about connection, love and purpose; the two shy lovers' relationship is partly told through a duet. (See §3.)
- **Tempo note:** no authoritative per-track BPM table was found in the sources consulted; do not quote specific BPMs for Rhythm Doctor tracks. For the rebuild, choose tempos deliberately (see §5 table) rather than copying un-sourced numbers.

---

## 3. Presentation and storytelling

### 3.1 Visual style

- **Pixel art, medical-monitor framing.** 2D pixel-styled game; the core screen is an EKG/monitor, and the player is framed as watching through a digital camera feed from their own computer. The player character is a mute remote intern, visible only as "a comically long noodle arm and a pointer finger" hovering over a button; patients call the player "Doctor Finger."
  - https://wiki.rhythm.cafe/index.php?title=Main_Page&oldid=2612 ; https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/ ; https://gazettely.com/2026/02/games/rhythm-doctor-review-a-heartfelt-pulse-in-the-indie-scene/
- **Whole-screen playfulness.** The game "uses the whole damn buffalo": screen glitches, a small game window contorting and zipping around the monitor, fake freezes, fake ads/pop-ups. The level-select is a hospital pager. These gags are also the difficulty system (§1.2).
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/

### 3.2 Characters, humour, level intros

- **Setting and cast.** Middlesea Hospital, suffering a staff shortage; experimental "Rhythm Defibrillation" treatment invented by the overworked Dr Ian; Dr Paige supervises. The player is the new remote intern. Patients are deliberately ordinary/relatable: overworked doctors, burned-out creatives, newly loved-up teenagers, an injured baseball star terrified of losing his identity, an elderly couple separated across wards, a caffeine-addicted musician (Cole), a hospital barista (Nicole), a samurai, a miner, a politician.
  - https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/ ; https://wiki.rhythm.cafe/page/Rhythm_Doctor
- **Humour is in the system, not just jokes.** Examples: the tutorial farmer Hugh being shooed off by an impatient politician; the counting Nurse gaining a backstory; a miner's bungee cord used for baseball physiotherapy, the baseball player then teaching the samurai to bat; a virus that behaves like a Wi-Fi jammer / deceptive mobile ad. PC Gamer: the determination that "nobody sits on the sidelines makes this ensemble cast incredibly endearing."
- **Level intros.** Each level opens with a short cutscene/dialogue establishing the patient and their problem, then a tutorial for the new mechanic, then the song. Intermissions (no-input story levels) are placed between acts as palate cleansers. **Known weakness:** reviewers found the dialogue/tutorials sometimes overwritten and momentum-breaking — keep intros short and skippable in a rebuild.

### 3.3 Story told through gameplay (not just text)

Three mechanisms, all directly copyable:

1. **The mechanic *is* the metaphor.** A heart condition *is* a rhythm problem (heart block = irregular rhythm; SVT = heart suddenly beating much faster; skipped beats = arrhythmia), so learning the mechanic *is* understanding the patient. Azman, on the medical/music parallel: "things like heart block causing an irregular rhythm, or supraventricular tachycardia where the heart suddenly beats much faster than normal, or other kinds of arrhythmias where a heartbeat can be skipped. So, it made sense to me for each patient to have a particular heart disease that would also be the new game mechanic of the level."
   - https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
2. **Relationships are rendered as rhythms.** The shy lovers Logan and Hailey have "heartbeats that communicate feelings they cannot easily say aloud"; Cole and Nicole's relationship "grows across shared musical segments"; a duet *is* the love scene. Minimap: "It truly shines when it merges gameplay and storytelling. Several songs feature lyrics sung by the patients… You'll witness a budding relationship between two young, shy lovebirds (and several actual birds, as well)."
   - https://gazettely.com/2026/02/games/rhythm-doctor-review-a-heartfelt-pulse-in-the-indie-scene/ ; https://minimap.net/game/rhythm-doctor
3. **Recurrence and crossover.** Minor characters return and help each other across levels, so the hospital feels like one place; the player's distance (remote, behind a screen, unable to intervene) is itself a theme — important moments pass off-screen, which reinforces the value and limits of the player's role.
   - https://gazettely.com/2026/02/games/rhythm-doctor-review-a-heartfelt-pulse-in-the-indie-scene/

---

## 4. Comparable games — what each does better / differently, and the copyable lesson

| Game | What it does better / differently than Rhythm Doctor | Concrete lesson to copy in a small web game |
|---|---|---|
| **Rhythm Heaven** (Nintendo; *Groove*, Switch, 2 Jul 2026) | **Audio-first purity + variety-by-minigame.** No scrolling notes, no score during play — only a rank afterwards. Each minigame is a 2–4-bar phrase anchored by a spoken/melodic cue; the screen is sometimes deliberately blocked so you must listen. Groups of 4 minigames end in a **Remix** that cuts between them over one song, with no re-explanation needed. Tutorials wean you off prompts. | Copy the Remix: a short finale medley reusing your 7 levels' patterns is almost free content and the best replay hook. Copy "no score during play" — show only a rank at the end, so the player listens instead of score-chasing. Copy cue-first teaching: state the pattern, then remove the visual. — https://www.edgepedia.org/rhythm-heaven-ep5fs8v9ns ; https://www.gamesradar.com/games/action/rhythm-heaven-groove-review/ |
| **A Dance of Fire and Ice** (7th Beat Games, 2019) | **One idea, perfectly readable, brutally strict.** Tap on *every* beat to steer two orbiting planets along a path; the path *is* the chart, visible ahead, so tempo changes and odd angles are readable before they happen. Timing is stricter than Rhythm Doctor's. Huge custom-chart ecosystem. | Copy the *read-ahead*: always show the next 2–4 beats/pattern on screen so the player can prepare, never ambush. Copy short stages + instant restart — its loop is "fail fast, retry in one keypress." Do **not** copy its strictness for a casual web game. — https://store.steampowered.com/oldnews/?l=japanese&appids=977950&enddate=1641024000&appgroupname=A+Dance+of+Fire+and+Ice&feed=steam_community_announcements ; https://www.steamhype.com/features/break-into-rhythm-games-at-the-drop-of-a-beat |
| **Friday Night Funkin'** | **Opponent-per-week structure + modding.** Each week = a new opponent, new stage art, 3 original songs, rising speed/density; 3 difficulties (Easy/Normal/Hard) on the same songs; 60+ original tracks (KawaiSprite, Saruky). Open-source code fuelled a huge mod scene. Call-and-response rap battles make the *character* the chart. | Copy difficulty tiers on the same song (same music, denser/sparser chart) — the cheapest replayability there is. Copy "one opponent = one visual identity" for your lovers' arc. Copy short songs (2–3 min) and a Free Play song-select so players can replay a favourite without replaying the story. — https://gizmodo.com/download/friday-night-funkin |
| **Melody's Escape** (2016) | **Your own music as content + energy-mapped movement.** Beat-detection builds a course from any track; the game adapts in real time to the song's energy (walk → run → fly), has 4 difficulty modes and a **calibration tool**. Replayability comes from the library, not from handcrafted levels. | Copy the calibration tool and the energy-mapped presentation (calm verse = sparse visuals, chorus = full effects) — even with fixed songs, map visual intensity to the track's sections. Do **not** copy procedural charts if you want handcrafted love-story levels; procedural generation is the opposite of authored storytelling. — https://store.steampowered.com/app/270210/Melodys_Escape/?snr=1_1056_4_1056_curatorfeatureddiscount&curator_clanid=7309033 ; https://www.gameindustry.com/reviews/time-waster/melodys-escape/ |
| **Trombone Champ** | **Imperfection as fun + expressive sound.** Pitch is continuous (mouse slide), so a "wrong" note still makes a sound — mistakes become funny, shareable performances instead of failures. Currency (Toots) unlocks cards/cosmetics; a "Champ Fever" meter rewards streaks. | Copy the *forgiving failure*: let a mistimed tap still make a musical sound (a soft thud / off-key note in the song's key) rather than silence + a red X — it keeps the music alive and makes misses charming, which suits a love story. Copy a small unlock (a card/letter per S-rank) as a low-cost collection hook. — https://gamarplay.com/trombone-champ/ ; https://ccrma.stanford.edu/~moonlime/256A/rr6/ |
| **Bits & Bops** (Tempo Lab, 2025) | **Rhythm Heaven's formula, executed with modern low-latency tech.** 16 hand-drawn minigames + 5 mixtapes, 1–2 buttons, audio cues over visual timing, a custom engine with configurable audio buffers / WASAPI / ASIO latency control. | Copy the latency settings screen — it is the single most-copied praise point in its reviews. **Warning from its reviews:** at ~90 min–2 h to clear, it was criticised as too short for $15 — so for a 7-level game, add the Remix/medley, Night variants and S-rank chase, or price/expectation must match the length. — https://www.neonlightsmedia.com/blog/bits-and-bops-review ; https://www.siliconera.com/review-bits-and-bops-really-feels-like-rhythm-heaven/ |

**Cross-cutting lesson:** every comparator that lasts does *one* of these well — Rhythm Heaven/ADOFAI: readability + audio-first; FNF/Melody's Escape: replayability via difficulty tiers or library; Trombone Champ: failure that is still fun; Bits & Bops: latency you can trust. A small web game should pick readability + latency + one replay hook, not all of them.

---

## 5. Design recommendations — 7-level one-button love story, original music only, phone + desktop

*This section is synthesis: design proposals derived from the sources above, not claims about Rhythm Doctor. Treat each bullet as a recommendation to test, not a sourced fact.*

### 5.1 The arc: one couple, seven stages of a relationship, one mechanic per level

Frame the two lovers as **two heartbeats / two rows**. Early levels: separate rows, different rhythms (they are out of sync). Mid levels: rows interact (call-and-response, one row's beat is the other's off-beat). Finale: the two rows merge into one shared 7-beat pattern — the story's resolution *is* the mechanic's resolution, exactly as Rhythm Doctor makes a disease the mechanic.

| # | Story beat (love story) | Musical identity (original only) | New mechanic (teach → vary → strip cues) |
|---|---|---|---|
| 1 | First meeting — shy, countable | Gentle acoustic / music-box, ~90 BPM, major key, clean kick on every beat | **Classic 7-beat only.** Full visual: numbered pulse 1–7, pulse travels the line. |
| 2 | First conversation — finishing each other's sentences | Lo-fi hip-hop, ~80 BPM, soft piano + vinyl crackle | **Oneshot (2-beat).** Nurse-style spoken cue ("ready… go") before each pair; kick-snare feel. |
| 3 | First date — nervous, uneven | Swing / jazz trio, ~110 BPM, brushed drums | **Swing.** Beats 2/4 land late; visual: pulse leans/slides. Teach with a visible swing grid, then hide it. |
| 4 | Misunderstanding — talking past each other | Off-kilter indie rock, ~120 BPM, two guitars in different meters | **Polyrhythm / two rows.** Lover A's row in 7, lover B's row in a conflicting pattern; player alternates rows (colour-coded, same button). |
| 5 | Longing — messages unanswered, silence | Sparse piano + strings, ~70 BPM, lots of space | **Row Xs / silent beats.** Red Xs mute beats 3 and 5; player must keep count internally. Shortest, most emotional level. |
| 6 | Reunion — holding on, not letting go | Building pop ballad → anthemic chorus, ~100→128 BPM | **Holds + Freeze.** Hold the button through a sustained note; frozen pulses arrive late — release timing matters. Add a fake-glitch distraction *once*, late, after the pattern is learned. |
| 7 | Finale — in sync | Reprise of Level 1's motif as a full duet (vocal or vocal-like lead), ~120 BPM, key change up for the last chorus | **Boss / medley.** All previous mechanics in sequence + a short Rhythm-Heaven-style **remix** of levels 1–6 patterns over one song; stamina-style finale (see §5.4) or no-fail with rank only. Two rows merge into one. |

- **Distinct identity per level, cheaply:** change *three* things at once each level — genre/instrumentation, background palette + one animated set-piece (café, park bench, train, rooftop, rain, stage), and the beat's *motion* (pop / slide / lean / swell / frozen). Reuse the couple's motif across levels in new genres (the OST trick from §2.3) so the soundtrack feels like one story, not seven random songs.
- **Song length:** 90–150 seconds per level (Rhythm Doctor songs are ~1–2 min; FNF songs are short and replayable). Total playtime ~15 min for a first clear — honest for a web game; replay comes from ranks, not length.

### 5.2 Mechanics progression rules

1. **One new thing per level, never two.** Teach it in isolation for the first 8 bars with full cues, vary it for the middle, then remove a cue (numbers, then the line, then the sound of non-target beats) for the last section.
2. **Design the hardest level first, then backfill** (Azman's method, §1.3).
3. **Every mechanic must be playable by ear alone** (Rhythm Doctor's blind-friendly goal): a distinct sound for each beat type (click / bubble / swell / silence-with-count) so a player who closes their eyes can still play.
4. **Read-ahead:** always show the next pattern (next 7-beat loop, or the Nurse's cue) — ADOFAI's lesson. Never ambush.
5. **Keep the button truly single:** Space / Enter / click / tap anywhere on the lower half of the screen all trigger the *same* action. No second button, ever.

### 5.3 Visual variety on a small budget

- One palette + one background illustration + one animated "set-piece" per level (e.g. L2: coffee cups filling; L4: two texting phones; L6: rain clearing). Pixel art or flat vector — pick one and stay consistent; Rhythm Doctor's charm is consistency + one wild gag per level, not asset volume.
- **The screen is a toy, once per level:** a single glitch, window wobble, or fake notification in L6 only — after the player has mastered the pattern. Do not repeat the gag; PC Gamer's praise was precisely that the tricks "never overstay their welcome."
- **Feedback/juice (every hit, every time):** pulse flash + expanding ring on the beat line; a small heart that grows with the combo and bursts into particles on a Perfect; the two lovers' portraits lean toward each other as accuracy rises and apart on misses (story *as* feedback). A Perfect gets the firework burst Rhythm Doctor uses; a Miss gets a soft, in-key thud (Trombone Champ lesson) — never silence, never a harsh buzz.
- **Judgement text:** show `PERFECT / GOOD / EARLY / LATE` with the ms error in a small practice mode (rhythm-game best practice: "a rhythm game without timing feedback is unlearnable"). In story mode, keep it to a tiny coloured tick so the screen stays clean.
- **Combo and rank screen:** no score counter during play (Rhythm Heaven lesson). End screen: rank (S/A/B/C/D/F), miss count, best rank per level, one-line reaction from the lover ("You saved my life" style), and a collectible — a letter/photo fragment per S-rank — as the collection hook.

### 5.4 Fail / retry design

- **No mid-song fail for levels 1–6** (Rhythm Doctor's regular-level rule). A struggling player hears the whole song, gets a C/D/F, and can advance only at **B or higher** — but retry is instant: one keypress/tap (`R` or a big RETRY button) restarts in under a second, no loading, no dialogue replay. Tutorials and intros are skippable on every replay.
- **Finale only: stamina.** Level 7 uses a shared "heart" meter: hits fill it, misses drain it; empty = fail with a gentle, in-fiction retry ("Take a breath. Try again.") and restart from the last section checkpoint (not the start). This gives the finale stakes without punishing the whole game.
- **Assist options (do not hide them):** a "Practice" toggle (no fail, slower tempo 0.75×, metronome on), wider timing windows on a "Gentle" mode, and a visible calibration screen before Level 1. Frame assists as kindness, not difficulty shaming — a love story should not gate its ending behind dexterity.
- **Night / encore variants (replayability):** after clearing a level at A or higher, unlock a harder "Night" version (same song, denser chart + one removed cue) and a **Remix medley** after Level 7 that cuts between all six earlier mechanics over one song. This is the cheapest content multiplier in the genre (Rhythm Heaven, Bits & Bops).

### 5.5 Phone + desktop implementation notes (from the latency sources)

- **Audio clock is the only clock.** In the browser, judge everything against `AudioContext.currentTime`, never frame count or `setTimeout` drift; schedule notes with a lookahead scheduler. (https://sorceress.games/blog/feel-the-beat-game ; https://agentgames.dev/blog/how-to-make-a-music-game-with-ai)
- **Calibration first.** Ship a tap-to-the-metronome calibration screen *before* Level 1 and a manual offset slider in settings; warn that Bluetooth headphones add 30–100+ ms. "Build calibration before you build charts" — a chart authored with the wrong offset is wrong in the same direction. (https://agentgames.dev/blog/how-to-make-a-music-game-with-ai ; https://www.skillopedia.ai/skills/godot-genre-rhythm)
- **Timing windows (starting point, tune by playtest):** Perfect ±45 ms, Good ±90 ms, counts as a hit ±150 ms, with wider windows on Gentle mode; show Early/Late. Do not use <25 ms windows for a casual audience.
- **Touch:** one huge tap zone (bottom 40% of the screen), `touchstart` (not `click`) for input, `preventDefault` to stop scrolling/zoom, `user-scalable=no` + `touch-action: none`, and a visible "tap anywhere" hint. Desktop: Space/Enter/click all work; prevent Space from scrolling the page.
- **Audio start:** browsers require a user gesture — start the AudioContext from the START/tap button, then begin the song a fraction of a second in the future.
- **Original music only:** compose/commission 7 short loops + 1 medley; keep stems (drums / bass / lead) separate so you can mute the lead during silent-beat sections, duck the music under the Nurse cue, and reuse the motif across genres. Avoid any licensed or recognisable melody — the love-story motif must be yours.

---

## Could not verify

- **Exact per-track BPMs / timing-window milliseconds for Rhythm Doctor** — no authoritative source found; the numbers in §5.5 are standard rhythm-game starting points from the technical sources cited, not Rhythm Doctor's values.
- **Whether Rhythm Doctor has distinct "on-beat/off-beat rows" as a named system** — the wiki/interview describe multiple simultaneous patient rows and syncopation/swing variants, but not a system under that name; §1.2 reports what the sources actually say.
- **Live playtest** — no level was played in a live browser during this research; all gameplay claims are from the developer interview, reviews and wiki (index-verified, cross-checked where possible).
- **FNF/Trombone Champ/Melody's Escape specifics** beyond the cited pages were not independently playtested.

## Sources

- Game Developer (IGF interview, 22 Mar 2024) — https://www.gamedeveloper.com/design/using-medical-stories-and-heart-conditions-to-create-musical-challenges-in-rhythm-doctor
- PC Gamer review — https://www.pcgamer.com/games/rhythm/rhythm-doctor-review/
- Rhythm Doctor Wiki — https://wiki.rhythm.cafe/page/Rhythm_Doctor
- Rhythm Doctor Wiki, Achievements / ranks — https://wiki.rhythm.cafe/page/Achievements
- Rhythm Doctor Wiki, mechanics list — https://wiki.rhythm.cafe/index.php?title=Main_Page&oldid=2612
- NamuWiki, Story Mode (structure, Night Shift, Boss stamina) — https://en.namu.wiki/w/Rhythm%20Doctor/%EC%8A%A4%ED%86%A0%EB%AA%A8%EB%93%9C
- Steam, Rhythm Doctor OST (64 tracks, composers) — https://store.steampowered.com/app/1588900/Rhythm_Doctor_OST/
- Bandcamp, Rhythm Doctor OST — https://7thbeat.bandcamp.com/album/rhythm-doctor-ost
- MusicBrainz, Rhythm Doctor OST tracklist — https://musicbrainz.org/release/e33025bc-d86a-4b61-a606-9f1ec6a092ce
- Edgepedia, Rhythm Doctor overview — https://www.edgechat.ai/rhythm-doctor
- GameGrin review (grades, firework feedback, Night Shift) — https://www.gamegrin.com/reviews/rhythm-doctor-review/
- Gazettely review (story, Logan/Hailey, Cole/Nicole) — https://gazettely.com/2026/02/games/rhythm-doctor-review-a-heartfelt-pulse-in-the-indie-scene/
- Minimap review (story-through-gameplay) — https://minimap.net/game/rhythm-doctor
- Edgepedia, Rhythm Heaven — https://www.edgepedia.org/rhythm-heaven-ep5fs8v9ns
- GamesRadar, Rhythm Heaven Groove review — https://www.gamesradar.com/games/action/rhythm-heaven-groove-review/
- Steam news, A Dance of Fire and Ice / Rhythm Doctor announcement — https://store.steampowered.com/oldnews/?l=japanese&appids=977950&enddate=1641024000&appgroupname=A+Dance+of+Fire+and+Ice&feed=steam_community_announcements
- SteamHype, one-button games compared — https://www.steamhype.com/features/break-into-rhythm-games-at-the-drop-of-a-beat
- Gizmodo, Friday Night Funkin' — https://gizmodo.com/download/friday-night-funkin
- Trombone Champ overview — https://gamarplay.com/trombone-champ/
- Stanford CCRMA, Trombone Champ analysis — https://ccrma.stanford.edu/~moonlime/256A/rr6/
- Steam, Melody's Escape — https://store.steampowered.com/app/270210/Melodys_Escape/?snr=1_1056_4_1056_curatorfeatureddiscount&curator_clanid=7309033
- GameIndustry, Melody's Escape review — https://www.gameindustry.com/reviews/time-waster/melodys-escape/
- NeonLightsMedia, Bits & Bops review — https://www.neonlightsmedia.com/blog/bits-and-bops-review
- Siliconera, Bits & Bops review — https://www.siliconera.com/review-bits-and-bops-really-feels-like-rhythm-heaven/
- Sorceress Games, browser rhythm-game clock — https://sorceress.games/blog/feel-the-beat-game
- Agent Games, music-game audio clock & calibration — https://agentgames.dev/blog/how-to-make-a-music-game-with-ai
- Skillopedia, Godot rhythm-game blueprint (latency, windows) — https://www.skillopedia.ai/skills/godot-genre-rhythm
