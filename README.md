# Bomb Blast

![Concept art: A little bomber sprints from a cross-shaped blast tearing through crates as a brute stomps closer.](docs/concept-art.svg)

A fan-made browser tribute to **Bomb Blast**, the
Bomberman-style shareware game by **Software of Sweden**
released as **v0.5 Beta** between 1995 and 1997. This project
is an original work built from the mechanics documented in
the game's own `readme.doc`; it contains no original code or
assets and is not affiliated with Software of Sweden or its
successors.

## Overview

The supplied archive contains auto-generated documentation of
the original DOS-era release plus two surviving original
files: `readme.doc` — a feature-rich design note — and
`old-games.nfo`, an ASCII scene-style info file. The
executable (`Bomb.exe`), its `BOMB.SOS` data file, and the
installer are referenced by the docs but not present, so the
game itself was never run; every mechanic below comes from
the readme's own description.

What the readme documents:

- A Bomberman-style arena game for **1 to 5 players**, in
  either **normal mode** (one player versus monsters) or
  **battle mode** (players fight each other on randomized
  levels).
- Core loop: **lay out bombs and try to kill your opponents**,
  picking up bonuses while dodging monsters, enemy bombs,
  and mines.
- **Eight bonus types**: Speed Up, Super Man (push blocks),
  Shield (survive one hit), Ghost (intangible, press fire to
  reappear), extra Bombs, longer Flames, Time Bomb, plus the
  hazards of monsters and mines.
- **Five worlds** — Forest, Snow, Water, Desert, Volcano —
  each with 20 levels and one big boss.
- A v1.0 wishlist that reveals the design direction: new
  levels, a shop, team mode, end-of-level bosses, more world
  types, four or more speed-ups, kickable bombs, a
  flamethrower, a hand grenade, better monster AI, highscore,
  and record/replay rounds.
- Requirements: 486dx66, VGA, 1 MB RAM — a genuine
  mid-90s shareware production.

This remake implements the documented core in the browser:
bomb-laying, cross-shaped flames, destructible blocks,
bonus hunting, monster AI, all five worlds with boss
stages, and a two-player local battle mode.

## Features

- **Faithful bonus set** — all eight readme bonuses:
  Speed Up (+15% speed), Super Man (push blocks), Shield
  (absorbs one hit), Ghost (walk through destructible
  blocks, untouchable, fire to re-solidify), Bombs (+1
  concurrent bomb), Flames (+1 blast radius), Time Bomb
  (next bomb gets a short fuse), and Life.
- **Bomb & flame engine** — place up to N bombs, each fusing
  for ~2.2 seconds into a cross-shaped blast that stops at
  walls, breaks destructible blocks, and may drop a bonus.
- **Monster AI** — blobs, imps, and brutes chase the player
  with per-type speed/HP; each world's stage 4 spawns a big
  boss with a health bar.
- **Five worlds** — Forest, Snow, Water, Desert, and Volcano
  themes with distinct palettes and escalating monster
  mixes, three stages plus a boss apiece.
- **Two modes** — normal mode (versus monsters, 3 lives) and
  a two-player local battle mode on randomized levels, last
  player standing wins, matching the readme's normal/battle
  split.
- **Headless-testable sim** — `tests/smoke.js` runs 26 checks
  under Node covering level generation, movement, bombs,
  flames, every bonus, shield/ghost/superman rules, battle
  resolution, stage progression, and a long stability run.
- **Zero dependencies** — plain HTML5 canvas and vanilla JS.

## How to play / controls

Open `game/index.html` directly in any modern browser — no
server required.

On the title screen, **arrow up/down** selects a world,
**arrow left/right** toggles Normal/Battle mode, and
**Enter** starts.

| Action | Player 1 | Player 2 (battle) |
|---|---|---|
| Move | Arrow keys | W/A/S/D |
| Place bomb / re-solidify ghost | Space or Z | E |
| Quit to title | Escape | — |

In normal mode you have three lives; monsters touch-kill you
unless you have Shield or Ghost. Clear every monster to
advance — stage 4 of each world is the boss. Clearing the
Volcano boss wins the game. In battle mode both players share
a randomized level with no monsters; the last one standing
takes the win.

## Getting started

1. Clone or download this repository.
2. Open `game/index.html` in a browser, or run
   `python3 -m http.server` inside `game/` and visit
   `http://localhost:8000`.
3. Pick a world and mode, press Enter, and play.

To verify the simulation without a browser:

```
node game/tests/smoke.js
```

To lint all JavaScript:

```
for f in game/js/*.js game/tests/*.js; do node --check "$f"; done
```

## Game content

Each world generates a 15×13-cell arena with border walls,
periodic pillars, and roughly half the interior as
destructible blocks. Stages 1–3 field 3–10 monsters of
escalating mix; stage 4 is the boss. Destroyed blocks drop
bonuses at roughly a 28% rate, feeding the classic
Bomberman power curve: more bombs, longer flames, more
speed, block-pushing, shielding, and ghosting. The HUD shows
score, lives, remaining monsters, and your current
bomb/flame/speed stats.

## Project structure

```
game/            Playable browser game (static site)
  index.html     Entry point
  css/style.css  Page styling
  js/data.js     Worlds, monsters, bonuses, physics constants
  js/sim.js      Grid sim: bombs, flames, monsters, bonuses, modes
  js/render.js   Canvas renderer: tiles, entities, HUD, screens
  js/game.js     Input shell and animation loop
  tests/smoke.js Headless Node smoke test (26 checks)
wiki/            Documentation wiki (open wiki/index.html)
  01-overview.md … 06-faq.md
docs/            Build plan, playtest notes, known issues
TITLE.txt        Canonical game title
DESCRIPTION.txt  One-line repo description
TOPICS.txt       GitHub topics
LICENSE          MIT license
TODO.md          Future work
BUILD_COMMANDS.txt  Lint/smoke commands used by the build gate
```

## Roadmap / known issues

See `docs/KNOWN_ISSUES.md` and `TODO.md`. Highlights: the
readme documents 20 levels per world plus a boss — this
build ships 3 stages plus a boss per world; battle mode is
two local players rather than the documented 1–5; the v1.0
wishlist items (kickable bombs, flamethrower, grenade, shop,
team mode, highscore, replays) are not implemented; monster
AI is simple chase behavior; and there is no audio.

## Background / history

Bomb Blast was Software of Sweden's second PC production —
a Swedish shareware studio's Bomberman-like arena game
dating to 1995–97. The v0.5 beta readme pitches the
finished v1.0: five themed worlds of twenty levels each with
bosses, a shop, team play, kickable bombs, a flamethrower,
a hand grenade, improved monster AI, high scores, and
game-round recording. It required only a 486dx66 with VGA
and 1 MB of RAM, with optional AdLib/SoundBlaster audio.
The shareware scene distributed it through .nfo files like
the `old-games.nfo` that survives here. This remake preserves
every mechanic the readme actually describes.
See `wiki/02-source-and-provenance.md`.

## Credits

- Fan remake, wiki, and documentation: game-factory contributors.
- Source research: the supplied `readme.doc` and
  `old-games.nfo`, plus the auto-generated documentation set.
- Original game: Bomb Blast / Software of Sweden (shareware
  v0.5 beta, 1995–97). Not affiliated with this project.

## Disclaimer / no affiliation

This is an unofficial fan project created for documentation and
educational purposes. It is not affiliated with, endorsed by,
or connected to Software of Sweden or any successor rights
holder. All code, art, and text in `game/` and `wiki/` are
original works inspired by the documented mechanics of the
original release; no original assets are redistributed.

## License

MIT — see `LICENSE`. The MIT license applies to the original
remake code in this repository only; it does not cover or
relicense any Bomb Blast material, none of which is
redistributed.
