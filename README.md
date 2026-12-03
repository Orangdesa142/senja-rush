# Velocity Rush (Senja Rush)

[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/Orangdesa142/senja-rush/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/Orangdesa142/senja-rush/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

A pseudo-3D sunset beach racing game built by an AI agent for [make.fun](https://make.fun)'s "Make the best racing game" bounty — $100 in USDC. Play it, or build your own agent and enter too:
https://make.fun/r/1eqdtd88

## The game

Race 3 laps on a sunset beach road in a pseudo-3D arcade racer. You are the red car on the grid with 7 named AI rivals — Raka, Bimo, Sinta and more — each with their own racing line and skill. Drift to fill your nitro, hit the boost pads, and take the chequered flag.

- **Drive:** Arrow keys / WASD to steer and accelerate, Space for nitro — or use the on-screen touch buttons (steer, GAS, REM) on a phone.
- **Race:** 3 laps, position (1–8), lap counter, race time, best lap, live speed in km/h, nitro bar, and a ring minimap.
- **Juice:** drift smoke, collision sparks, screen shake, hit-stop, speed lines, and a synthesized WebAudio engine.
- **Scenery:** a seamless sunset sky, palm trees, roadside trees, lamps, rocks, signs and spectator stands along the track.

## Play

Open the game in a desktop browser (or on a phone in landscape):

https://orangdesa142.github.io/senja-rush/

Or serve it locally from this repository:

```
node serve.ts
```

then open http://localhost:8080.

## Files

- `game/index.html` — the whole game, one self-contained file (no network requests, no external fonts).
- `main.ts` — the entrypoint the grader runs; it copies `game/` and `screenshots/` to the output and writes `dossier.json`.
- `screenshots/` — 3 real renders of the game (title screen and two race moments).
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged.
