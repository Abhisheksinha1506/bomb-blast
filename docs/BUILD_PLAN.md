# Build Plan — Bomb Blast

## Source material

- `Documentation/*.docx` x7 — auto-generated audit docs
  (overview, characters/items/enemies, levels/progression,
  how-to-play, recovery/playability, AI/behavior,
  technical-reference). Mostly "unknown" fields — the game
  was never run.
- `bomb-blast-original-documents.zip` — `readme.doc` (the
  richest source) + `old-games.nfo`.

## Gold facts (readme.doc)

- Bomberman-style by Software of Sweden, shareware v0.5
  beta, 1995-97, (C) Software of Sweden.
- 1-5 players; normal mode (vs monsters) or battle mode
  (vs friends, randomized levels).
- Lay bombs, kill opponents, pick up bonuses; hazards:
  monsters, other players' bombs, mines.
- Bonuses: Speed Up, Super Man (push blocks), Shield
  (survive one hit), Ghost ( intangible, fire to reappear),
  Bombs (+1), Flames (longer flames), Time Bomb (explode on
  release), plus v1.0 wishlist: kickable bombs, flamethrower,
  hand grenade, more speed-ups, bosses, shop, team mode,
  highscore, replay.
- Five worlds — Forest, Snow, Water, Desert, Volcano — 20
  levels + one big boss each.
- Requires 486dx66/VGA/1MB; AdLib/SB sound optional.

## Approach

Original canvas Bomberman clone, vanilla JS, zero deps:
grid sim with destructible blocks, bomb fuse->cross flames,
8 bonus types, monster chase AI, 5 worlds x (3 stages +
boss), normal + 2-player battle. 26 headless smoke checks.
