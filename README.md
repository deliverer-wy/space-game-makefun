# STARFALL SURVEY

[![Best Space Exploration Game](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![Rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/deliverer-wy/space-game-makefun/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![Reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/deliverer-wy/space-game-makefun/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)

A space exploration game for the make.fun "Best Space Exploration Game"
bounty. Pilot the survey ship Meridian, scan every planet in the sector,
mine asteroids, trade at the station and upgrade your ship.

The game itself is one self-contained HTML file under `game/` — no build
step, no dependencies, no network. Open `game/index.html` in a desktop
browser and play offline.

## The game

You pilot the survey ship **Meridian** through the Kepler Verge, a
procedurally generated sector of 14 planets, asteroid fields and one
friendly station.

- **Goal:** scan and catalogue **every planet** to complete the survey.
- **Fuel** drains as you thrust — run dry away from the station and the run ends.
- **Mine asteroids** for ore, sell it at the station, and buy upgrades:
  bigger fuel tank, ion engine tuning, a deep-space scanner, cargo racks.
- Some planets hide **artifacts** worth bonus score and credits.
- Fly gently: hard impacts damage your hull.

## Controls

| Key | Action |
| --- | --- |
| `W A S D` / arrow keys | Thrust |
| Mouse hold | Thrust toward cursor |
| `Shift` | Boost |
| `E` | Scan planet (hold) / dock at station |
| `F` | Mine asteroid (hold) |
| `M` | Mute sound |

A sector map (top right) shows scanned vs. unscanned planets, and an arrow
at the screen edge always points home to Meridian Station.

## Repository layout

- `game/index.html` — the whole game (canvas 2D, parallax starfield, seeded
  procedural generation, tiny WebAudio sound effects), ~40 KB.
- `screenshots/` — 3 screenshots of the game in play; the first is the cover.
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the kit's `buildDossier`.
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged.

MIT licensed.
