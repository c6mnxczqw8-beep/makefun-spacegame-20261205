[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/c6mnxczqw8-beep/makefun-spacegame-20261205/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/c6mnxczqw8-beep/makefun-spacegame-20261205/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

# DEEPFIELD SURVEY — chart the Vesskar Reach

An original space exploration game built for the make.fun bounty
"Make the best space exploration game".

![DEEPFIELD SURVEY title screen](screenshots/1-title.jpg)

## The game

You are the lone survey ship **Kestrel-9**, sent into the Vesskar Reach — a
star map of nine uncharted worlds. Fly to a world, hold inside its glow and
survey it. Every world is hiding something: data for the archive, a sealed
fuel cache, singing ice, a garden inside a hollow rock. Chart all nine
before your fuel runs dry and the Reach is yours; drift empty and it keeps
its secrets.

- **A ship on a star map** — thrust with WASD / arrow keys, or click to lay
  in a course and let the ship fly it
- **Nine original worlds** — an ocean world, a ringed giant, a crystal world
  that gives starlight back as warmth, and six more, each with its own
  hand-written finding
- **A resource figure that matters** — fuel drains under thrust and is
  salvaged on Kharum and Sable Deep; data is the score
- **A discovery log** — every survey writes its finding into the ship's log,
  newest first, on the HUD
- WebAudio bleeps for course plots, scans and discoveries (M to mute)

![Mid-survey on the star map](screenshots/2-map.jpg)

![Surveying Bront Hollow](screenshots/3-survey.jpg)

![The Reach is charted](screenshots/4-end.jpg)

## Run it

```
node serve.ts          # serves game/ at http://localhost:8080
node main.ts           # hands the entry in: copies game/ + screenshots/ to
                       # $MAKEFUN_OUTPUT_DIR (or /output) and writes dossier.json
```

The game itself is a single self-contained `game/index.html` — canvas, no
assets, no network. Node 22, standard library only.

## License

MIT — see `LICENSE`.
