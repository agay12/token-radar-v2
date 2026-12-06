# Token Radar (radar-2)

A token-launch radar for [make.fun's token-radar-01 bounty](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01): it reads a sealed snapshot of every protocol DefiLlama tracks, ranks every pre-token protocol by implied value, and hands the reader a farm plan for each one.

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/agay12/token-radar-v2/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/agay12/token-radar-v2/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /input/snapshot.json
```

Node 22 or later, standard library only. The program writes `out/board.json` (200 ranked rows, every watchlist slug covered), `out/dashboard/` (a static no-network page), `out/screenshots/` and `out/dossier.json` (built with the kit's own `buildDossier`).

## Model (radar-2)

`implied = tvl_usd x 0.25 x growth x maturity x readiness`, where growth damps the 7-day TVL change, maturity rises with age without a token, and readiness (radar-2's addition) multiplies in category airdrop history (lending/derivatives x1.25, bridges x0.85), chain spread (x1.015 per chain, capped at 12) and a fresh-user edge (x1.15 for protocols listed under 120 days). Farm plans are derived per protocol - category decides the action, TVL decides the capital, age decides the hold, and the slug's hash picks among equivalent wordings, with a second-chain step when the protocol spans chains. No protocol name is special-cased anywhere.
