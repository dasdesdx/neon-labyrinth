# NEON LABYRINTH

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/dasdesdx/neon-labyrinth/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/dasdesdx/neon-labyrinth/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-maze-game-20261212-1200)'s "Make the best maze game" bounty, $100 in USDC. Run: open `game/index.html` in a desktop browser.

An original offline maze game built for the make.fun bounty
"Make the best maze game" (ends 13 Dec 2026, 20:00 SGT).

You are the last runner in a sleeping circuit-city. Collect the energy
cores to unlock the exit portal, dodge the sentry drones, and escape —
every run is timed and every step counted. Your map fills in as you explore.

## How to play

Open `game/index.html` in a desktop browser — no network, no build step.

- **Move:** WASD, arrow keys (hold to keep moving), swipe, or on-screen D-pad
- **R:** restart the maze · **Enter:** next level after escaping
- Collect **all energy cores** to unlock the portal (LOCKED → EXIT)
- Grab **powerups**: ◆ Shield (absorbs a hit), ◎ Map Pulse (reveals
  the labyrinth), ⚡ Drone Slow (jams drones for 12s)
- A **sentry drone** hit costs **+15 moves** and returns you to the start;
  Hard mode and deeper levels field a faster magenta **hunter drone**
- Difficulties: Easy 15×15 (2 cores), Normal 21×21 (3 cores),
  Hard 29×29 (4 cores); each level grows the maze
- Score, S/A/B/C rank, explored-% and best time per difficulty (saved locally)

## Features

- Procedurally generated maze every run (recursive backtracker + loop carving)
- Visible neon maze, marked exit portal, minimap that fills as you go
- Timed (0.1s) and move-counted runs with HUD + win card
- Fog-of-war lighting: bright radius around you, explored areas stay dim
- Sentry + hunter drones pathfinding through corridors toward you
- Powerups, score system, S-rank win card with explored-%
- Animated energy-flow walls, portal light beam, circuit-city backdrop
- Particle bursts, pulse rings, screen shake, trail, synth SFX (mutable)
- Single static HTML file: canvas + vanilla JS + WebAudio, zero assets

## Layout

- `game/index.html` — the playable game (static, offline)
- `main.ts` — Node 22 entrypoint; writes the dossier to the output dir
- `screenshots/` — 4 real renders of the game
- `LICENSE` — MIT
- `SUBMISSION.md` — exact submission steps and remaining setup
