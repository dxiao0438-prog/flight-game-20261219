# 🏮 Sky Lantern Run

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/dxiao0438-prog/flight-game-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/dxiao0438-prog/flight-game-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A tiny chase-view flight game in one static HTML file. Spool up on the
lantern-lit runway, rotate past 55 kt, thread eight glowing gold rings over
hills, a river and a sleepy town, then grease the landing on the far strip.

## Play

Open `game/index.html` in a browser — no server, no network, no build step.

| Control | Action |
| --- | --- |
| W / S | throttle up / down |
| ↑ / ↓ | pitch (pull up to rotate & climb) |
| ← → or A / D | bank & turn |
| Mouse | steer (offset from centre) |
| Space | wheel brake on the ground |
| R | restart |

## Loop

Take off → thread the rings (+100 each, next ring glows) → land gently on a
runway under 85 kt for the touchdown bonus → fly again. Stall too slow,
slam the ground, or land sideways and you'll bend the lantern.

The HUD shows lit gauges for airspeed, altitude and throttle, an artificial
horizon, a compass tape, score, ring count and flight time.

Demo scenes for screenshots: `game/index.html?demo=takeoff|ring|hud|land`.

## License

MIT — see `LICENSE`.
