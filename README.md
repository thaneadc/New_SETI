# Perfect Cover Up v1.0 — Command Deck

Unofficial browser strategy game inspired by SETI, previously Signal Frontier. Original space-opera HUD and SVG artwork; no franchise logos or official card artwork. Static HTML/JavaScript, local saves, no external AI API.

## Playable interface
- Home menu, continue, commander selection (four cosmetic identities), Classic/Tactical Rival with five difficulties, settings and motion toggle.
- One opponent supported; 2/3 AI choices disabled pending a real multiplayer engine.
- Responsive iPad-oriented HUD, interactive orbital board with shaded planets, sector signal counts, weighted route preview, touch targets, horizontal card hand, mission control, research lab and alien panels.
- 193-card archive with search, filter, sorting and pagination, plus card inspection. Original procedural SVG art based on card category with per-card variation; not unique hand-painted illustrations.
- UI feedback, scan pulses, AI-turn highlight and debrief based on real game state. Reduced-motion preference respected. Existing v0.9 save key retained.

## Verification
20 seeded simulated games and 2,941 engine assertions passed, plus mock-DOM smoke checks for home/setup/game/archive and all 193 catalog entries. No native iPad Safari or real browser rendering validation yet. Git commit 8fd8ed66b10c3416c3e40a04f8c0f3a9a1724ffd; backup-v0.9 branch. Vercel status not confirmed.

## Fidelity limits
The engine and tactical AI are retained from v0.9. Only 32 of 138 project cards have partially source-based main effects; all 55 alien cards and remaining project card effects are still approximations. Catalog metadata sourced from https://seti.ender-wiggin.com/. Tactical AI is a nonofficial variant. Exact board geometry, specific rewards and rival rules remain approximate. Commander identities do not confer mechanical bonuses.

Run engine regression: `node tests/engine.test.cjs`.
