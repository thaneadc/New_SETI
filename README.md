# Signal Frontier v0.8 — Card catalog & rival deck

Unofficial browser prototype inspired by SETI, base game only. No card images or flavor text copied.

## v0.8
- Imported factual identities, prices, available sector colors, income types, discard resources and quantities for the 138 base cards and 55 alien cards from the SETI Fan Hub catalog. All 15 Exertian cards have their catalog danger value; no income or discard corners are listed for these cards.
- 32 of 138 project cards now have at least partially source-based playable effects (previously 20); includes 5 flybys, 4 launch/planet missions, free launch, Press Statement and SETI Data Archive. Corrected visit rewards for cards 1–4. Multi-resource discard corners and alien income resources are supported.
- Rival: 19 action-card priority sequences, arrow directions, and planet preferences; corrected deck tiers to 4 basic, 10 advanced, 5 species special.
- Tested 12 simulated complete games and 1,559 assertions before commit. Additional render smoke test passed. Previous release preserved in backup-v0.7. Separate local save key.

## Fidelity limits
Names and available metadata match the fan-maintained catalog, not an independent physical-card audit. 106 project cards and all 55 alien cards retain simulated main effects. All 32 source-based card effects need complete rules validation; exact geometry, sector color orientation, alien payouts, solo objectives, rival progress and special action resolution remain approximate. Native Safari and live Vercel deployment have not been verified. No claim of exact SETI gameplay.

## Data reference
https://seti.ender-wiggin.com/
https://github.com/Ender-Wiggin2019/seti/tree/main/packages/common/src/data
Catalog files: baseCards.ts, alienCards.ts, rivalActionCards.ts. Only factual fields and mechanic data were used; independently written game code.
Publisher: https://www.czechgames.com/games/seti-search-for-extraterrestrial-intelligence
