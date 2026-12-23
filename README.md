# Pocket Circuit Club

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/123mtr-123/sunny-meadow-kart-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/123mtr-123/sunny-meadow-kart-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A cheerful top-down garden kart race: three laps, four racers, boost pads, and surprise items. Hold Up or W to accelerate; Left and Right (or A and D) move across the automatically followed racing line. The road edge slows you down. Down or S brakes, Space uses an item, P pauses, and R restarts. Click the buttons to start or race again.

Run `node serve.ts` and open the displayed local address, or open `game/index.html` in a browser that permits local ES modules. No network or runtime dependencies are needed. For automated checks, `window.__setAutopilot(true)` drives and uses items, and `window.__game` exposes the race state. Screenshot states are selected with `?shot=start`, `?shot=race`, `?shot=item`, and `?shot=finish`.

Run `node test-logic.mjs` for simulation checks. Package the game with `MAKEFUN_OUTPUT_DIR=out node main.ts`.
