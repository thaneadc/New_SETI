# Signal Frontier v0.7 — Expanded card effects

Unofficial original browser strategy prototype inspired by SETI base game, for personal solo play. No official artwork or full card text included. Not a rules-exact digital edition.

## Changes from v0.6
- 20 of 138 numbered project cards have partial source-based mechanics (previously 7). New: #11, #19, #25–28, #50, #89, #118, #120, #122, #127, #133.
- Interactive choices for draws, probe-sector targeting and sequential market/deck signals; temporary free moves and asteroid discount; endgame asteroid condition; card return on conditional signal.
- Rival telescope/computer tech tiles are consumable; market edge and sector prioritization revised.
- Market can refill from recycled project cards when deck is exhausted.
- Separate v0.7 local save. Previous source preserved in backup-v0.6.

## Verification
12 complete simulated games and 1,538 assertions with a mock DOM, including targeted tests for PLATO, Lightsail, Lagrange Point, Grant, SKA, Amateur Astronomers and rival consumable tech. Not tested on native Safari or deployed Vercel.

## Fidelity limits
118 project card slots and all 55 alien card slots still use original substitute effects. Even the 20 reference cards have provisional corner effects, some rewards, target timing and board dependencies. Exact rotating-disc geometry, planet/sector rewards, individual rival card priorities, objective tiles and alien payouts are not verified. The game is not identical to SETI. The user can use the existing Vercel project if GitHub auto-deploy is configured; deployment status not confirmed.

## References
- https://www.czechgames.com/games/seti-search-for-extraterrestrial-intelligence
- https://boardgamegeek.com/thread/3392878/official-faq-plus-cards-clarification
- https://ludex.dev/seti/cards/
- https://ludex.dev/seti/solo/
- https://ludex.dev/seti/signals/
- https://github.com/Ender-Wiggin2019/seti — catalog; full mechanical data not verified in this session.
- https://boardgamegeek.com/filepage/308653/cards-of-the-base-game-seti — card spreadsheet listing; not yet independently verified.
