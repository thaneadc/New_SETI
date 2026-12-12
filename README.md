# Signal Frontier v0.5.1 — Alien & card mechanics

Unofficial browser prototype inspired by the SETI base game. No official art or full card text is distributed. This is not a rules-exact digital edition.

## New since v0.4
- Five difficulty settings; rival priority action deck, progress and advanced action unlocks, no currency or income, objectives and final uncompleted-objective scoring. Level 4 stack size matches the cited example. Individual card priority orders, objective tasks/counts at other difficulties, and progress spacing are original approximations.
- Four randomized double-sided gold scoring tiles, eight set-counting formulas, rival reserves top values but does not score tiles. Printed multipliers are not verified.
- Discovery rewards, overflow, neutral milestones, yellow/purple/blue traces.
- Five named base-game alien groups (10 Mascamite, 10 Anomaly, 10 Oumuamua, 10 Centaurian, 15 Exertian card slots). Partial prototype mechanics: capsules, rotation observations, fossils, delayed messages and danger. Exact boards, reward choices, species-specific rival actions and payouts are NOT verified.
- Seven numbered project cards with source-checked core behavior: 1–4 visits, 9 two launches, 17 asteroid data, 29 three signals. Income/discard/signal corners, publicity, mission payouts and target-selection/timing remain approximations. All other card slots are original substitutes, not verified.
- Version-specific local saves; backup-v0.4 and earlier branches preserve the previous versions.

## Verification
v0.5 passed 25 simulated games / 1,402 assertions. v0.5.1 passed 25 simulated games / 1,530 assertions, including targeted reference card and species tests. These are mock-DOM tests, not native Safari or live deployment verification. No full equivalence test against physical SETI.

## Source and remaining work
Official designer: https://www.czechgames.com/news/designing-setis-solo-mode
Rules summaries: https://ludex.dev/seti/solo/ ; https://ludex.dev/seti/aliens/ ; https://ludex.dev/seti/scoring/ ; https://ludex.dev/seti/cards/
Card catalog: https://github.com/Ender-Wiggin2019/seti and https://boardgamegeek.com/filepage/308653/cards-of-the-base-game-seti — listing found but underlying data files not retrievable/verified in this session; no authorization to redistribute card art or complete text established.
Need exact mechanical card data, printed board layouts and all rewards, official objective/card/track details, timing and choice validation, and browser playtesting before any claim of complete fidelity.
