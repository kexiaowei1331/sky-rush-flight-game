# Thermal

A tiny flight simulator in one offline HTML file, built for the make.fun
"Make the best flight game" bounty.

Your wing only lifts when air flows over it: climb too steeply at low speed
and it stalls — the nose drops, controls go mushy, and you must dive to get
your airspeed back. Bank to turn, trade altitude for speed, and thread all
12 golden rings over rolling terrain.

## Play

Open `game/index.html` in a desktop browser. No network, no build step.

- Arrow keys: roll and pitch
- W / S: throttle
- Space: brake
- Drag: steer on touch screens
- R: reset

## How it works

Velocity is a real vector. Lift acts perpendicular to the airflow and grows
with angle of attack until it collapses past ~15 degrees (the stall), thrust
acts along the nose, drag opposes velocity, and gravity always pulls down.
The chase camera rolls with the wing; terrain, clouds and rings are projected
in plain canvas 2D. Everything is deterministic and offline.

## Entry layout

- `main.ts` — Node 22, standard library only; copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — make.fun kit library, unmodified
- `game/index.html` — the game
- `screenshots/` — 1280x720 screenshots, first by name is the cover

MIT licensed.

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) [![rank](https://make.fun/badge/best-flight-game-20261220-1200/kexiaowei1331/sky-rush-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) [![reward](https://make.fun/badge/best-flight-game-20261220-1200/kexiaowei1331/sky-rush-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
