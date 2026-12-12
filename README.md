# Lumen Hollow — The Lantern Maze

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/lwadui/lumen-hollow/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/lwadui/lumen-hollow/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

A small original maze game for the make.fun "best maze game" competition.
Dusk has folded the hedge-maze shut: carry your lantern through six
procedurally generated groves, gather the three moon shards hidden in each,
mind the shades that drift the corridors, and step through the glowing gate.

## How to play

- **Walk** with `WASD` or the arrow keys, or **click any tile** to stroll
  there along the shortest path (the dotted preview shows the route).
- The **exit gate** glows with a beacon pillar; the entrance is marked `IN`.
- Your **minimap fills in as you explore** — unexplored ground stays dark.
- Each run is **timed and counted**: time, steps and shards feed a grade
  (S / A / B / C) scored on path efficiency vs. the par (shortest) path,
  speed, and shards gathered.
- From the second grove, **shades** patrol the maze; touching one costs
  +5 seconds and sends you back to the entrance.
- `P` / `Esc` pause, `R` restart the level, `M` mute. Sound is synthesized
  live with WebAudio — there are no audio files.

Levels grow from a 15×11 grove to the 29×19 Heart of the Hollow, with more
shades and more braided loops; after the dawn you can keep descending into
endless deeper groves. Every maze is generated fresh from a seed
(`?seed=123` in the URL reproduces one).

## Running it

The game is one static file, `game/index.html`, with no build step and no
network requests. Serve `game/` with any static HTTP server and open it in
desktop Chrome, e.g. `python3 -m http.server -d game 8080`.

`main.ts` is the competition entry program: it copies `game/` and
`screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` using the kit's vendored `vendor/makefun-game.ts`.

All art, names and sounds are original and generated in code.
