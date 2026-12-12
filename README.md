# Alien ใจฟู v1.7 — Orbital Contact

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


## Cinematic artwork (v1.1)
The UI supports 14 optimized WebP images packaged as `pcu-art.json`: full-screen hero, four commander portraits, eight card-category artworks and a starfield board background. The artwork pack is supplied separately; it is not committed in this repository yet. Upload the JSON file to the repository root, beside index.html, for automatic loading, or import it via Settings > Cinematic artwork for local use. Art is persisted in browser localStorage separately from game saves. The old procedural SVG fallback remains available if the pack is absent.
v1.1 also includes redesigned beveled panels and cards, cinematic menu styling, and SVG probe translation animations. Main rules, AI and existing save format are unchanged. Category art is shared across cards, not 193 unique illustrations.
Verification: 20 seeded mock-DOM games / 2,941 assertions passed, plus validation and presentation smoke checks. Real Safari rendering, asset upload to GitHub, and live deployment have not been verified. Backup branch: backup-v1.0. Commit: 6f50d40c75141d8641bbee8d0f5bffb43d927d79.

## v1.2 visual fix
Board uses a dedicated HTML image layer behind the live interactive SVG map. Every card renderer (hand, market, archive, inspection) uses an explicit image source from the installed pack rather than relying only on CSS background variables. Import/removal triggers a presentation redraw; existing pcu-cinematic-v1 pack and signal-frontier-v9 save keys are retained. Added stylized planetary surface detail, larger card art, improved legibility and responsive board layout. Existing art pack contains eight shared card illustrations, not unique illustrations for all 193 cards. Tested 20 seeded games / 2,941 engine assertions, plus seven mock-DOM graphics checks covering all card categories, rendering locations and unchanged game state. Actual supplied WebP files inspected separately; live Safari rendering not verified. Backup: backup-v1.1.

## v1.3 — Cinematic Operations
- Wide 800×460 live orbital map, animated planet/probe positions, compact landscape iPad HUD with hand near board, commander portrait, highlighted starting income prompt and scroll preservation.
- 30-image WebP pack (original 14 plus 16 generated scenes), 24 card-art choices; deterministic subject/name-based mapping across all 193 cards. Shared art remains; not 193 unique illustrations. Existing 14-image packs still work. Install `pcu-art-v13.json` in Settings, or upload it as `pcu-art.json` next to index.html. GitHub connector cannot directly transfer the generated binary-derived pack in this session; no server pack was confirmed.
- Action-driven effects for player and rival: paths, pulses, particles, resource changes, actual action label, and card image. Rival turns execute with paced animations rather than a generic pulse. Reduced-motion and animation toggle supported. Split card inspector with legal play/tuck/discard/buy/scan controls and previous/next navigation.
- Engine: existing 20 seeded full-game simulations / 2,941 assertions passed after final change. Additional mock-DOM checks: 12 visual binding/layout, 8 action animation/scene mapping, 4 card viewer. Actual 30 WebP images decoded and validated separately. Not verified in native Safari or real browser rendering. Save key unchanged. Backup: backup-v1.2. Engine rule fidelity unchanged.

## v1.4 — Command Interface
Rebuilt the live HUD to put player/rival portraits, actual resource values, phase and menu in one bar. Added vector resource/action icons, beveled gradient console frames, compact technology expansion, single-card market navigation, illustrated hand cards with mild fan tilt and selected-card glow, and textured procedural sun/planets. Existing v1.3 30-image pack is compatible (no new import necessary if already installed); no additional photographic planet or metallic-frame image assets are included. Animation and game rules retained; market navigation and technology expansion do not change game state. Existing local save key unchanged. Original suite: 20 seeded games / 2,941 assertions; additional 14 UI checks plus 5 targeted checks after header/market fix. Mock DOM only: native Safari visual rendering, exact reference-image fidelity and production deployment not verified. Backup branch backup-v1.3.

## v1.5 — Deep Space Command
- Animated title screen: existing cinematic hero image with layered camera drift, nebula, star field, shooting lights, orbit markers, animated telemetry waveform, menu entrance and spacecraft flyby. No video or new art import required; motion-off and reduced-motion respected.
- New Game defaults to 3 stars (Medium) and one AI, with selectable 1–3 AI opponents and both Classic/Tactical modes. Each rival has an independent action deck, progress, objectives, VP, tech, probes and turn state; all compete for a shared map, market, alien discoveries and scoring. Distinct rival colors and score HUDs; final results compare all seats.
- Multiple rivals are a custom free-for-all adaptation of the solo engine, not official SETI multiplayer rules. Sector ties favor the closing player when tied for first, and up to two losing signals carry forward; gold tile capacity and neutral marker handling generalized. Balance against human strategies not yet calibrated, and existing card-effect approximations remain.
- Existing single-rival save format supported; new multi-rival saves use the same local key. The prior v1.4 version cannot read multi-rival saves. Backup branch backup-v1.4.
- Final mock-DOM regression: 20 solo games / 2,941 assertions, 20 multi-rival games / 2,787 assertions across 2/3 AI, Classic/Tactical and all five levels. Run `node tests/engine.test.cjs` and `node tests/multi-rival.test.cjs`. Native iPad Safari rendering and Vercel production deployment not verified.

## v1.6 — Alien ใจฟู / First Contact
New bilingual serious sci-fi identity, orbital radio-dish wordmark and favicon, Thai/English title menu, interactive home configuration for 1–3 AI and five difficulty levels (default 3), Classic/Tactical selection, and transfer into the existing commander selection. Name updated in the HUD, setup, archive and rules. Existing motion system, game engine and local save key unchanged.
Artwork pack `alien-jaifoo-art.json` contains 30 validated WebP images, with a newly generated clean observatory hero scene and four related card scene crops; 25 existing images retained. Import from Settings or upload beside index.html for server delivery. The new pack is not committed by the connector; legacy packs remain supported. No new commander or planet assets are included in this revision. All 40 mock-DOM regression games passed (5,728 engine checks), plus four branding/configuration checks. Production deployment and real Safari rendering not verified.

## v1.7 — Orbital Contact
Removed duplicate home-screen quick setup. New Game and Skirmish still open commander selection (1–3 AI; 3-star default). Animated orbital-station background, beacon lighting, spacecraft flyby, parallax and menu animation. New artwork pack `alien-jaifoo-art-v17.json` uses the user-provided station image and retains the remaining 29 existing assets; import through Settings or place the file beside index.html. Pack not committed; older packs compatible.
Thai (default) / English selector on home and Settings, persisted locally independently of save data. Presentation-only localization for static and generated labels, card titles/effects, tech, rules, HUD, logs, dialogs, and animation telemetry. 635 phrase entries (including 193 translated card titles); proper names/acronyms preserved. Thai and English search supported. Native browser file-picker language depends on device. Translation and actual Safari layout not exhaustively reviewed. Final mock-DOM regression: 40 games / 5,728 checks, plus translation samples and text-node switching. Production deployment not verified.
