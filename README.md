# Signal Frontier v0.9 — Engine & Tactical Rival

Unofficial browser strategy game inspired by SETI base game. Static HTML/JavaScript; no external AI API or backend. No original card artwork or flavor text copied.

## v0.9 engine
- Guards main/free actions, pending income, trace choices and card-resolution steps; validates resource, probe, round and rival-deck bounds.
- Checkpoint/rollback for main actions and rival-turn failures. Weighted shortest paths with asteroid exit costs on the current prototype map, route preview and single-step navigation.
- Seeded setup/shuffle, persisted RNG and selected route/market/sector; local saves use a separate v0.9 key.
- Classic Rival preserves ordered card candidates; S.3/S.4 replace themselves with the corresponding species card when drawn after discovery rather than increasing deck size.
- Tactical Rival is an optional nonofficial variant: evaluate feasible actions on an isolated copy of state; prioritize immediate VP, sector control, data, tech, progress, and probe positioning. At levels 4–5 estimate one additional rival action over up to eight known action-card identities, without reading the actual next queue card or using unseen market replacements in simulations. Evaluation weights are heuristic, not optimized or proven superior.
- Decision log shows chosen card/action and tactical utility. Five difficulty settings remain.

## Tests
Run `node tests/engine.test.cjs` (Node.js, no packages). Latest revision: 20 seeded complete simulated games (10 per mode) and 2,941 assertions passed in a JavaScript mock DOM; initial v0.9 revision passed 30 complete games and 4,146 assertions. Tests cover setup determinism, pending choices, routes, alien replacement, simulation isolation, state validation, rollback and saved UI. Not a full rules audit or real Safari/browser performance test.

## Fidelity
138 project and 55 alien card identities and available numeric metadata from the SETI Fan Hub. 32 project cards have partially source-based main effects; the other 106 and all 55 alien cards retain simulated main effects. Exact map geometry, sector orientation, individual payouts, objectives, progress and some action resolutions remain approximate. Tactical mode deliberately departs from the official priority system. Native Safari and live Vercel deployment not verified. Backup branch `backup-v0.8` preserves the previous release.

## References
https://seti.ender-wiggin.com/
https://github.com/Ender-Wiggin2019/seti/tree/main/packages/common/src/data
https://www.czechgames.com/games/seti-search-for-extraterrestrial-intelligence
https://www.czechgames.com/news/designing-setis-solo-mode
https://www.rulespal.com/seti/rulebook
