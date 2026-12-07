---
type: entity
entity-type: location
name: "Caves of Chaos — Lair F: Hobgoblin Tribe"
status: active
source: B2
confidence: canon
region: "Kron Hills / Gnarley Wood borderlands, Viscounty of Verbobonc"
location_status: active
layer: campaign
created: 2026-12-06
updated: 2026-12-06
---

# Caves of Chaos — Lair F: Hobgoblin Tribe

Part of the [[Wiki/Locations/Caves-of-Chaos]]. Split out from the parent page on 2026-12-06; content is unchanged from the original. Exits are listed in the `## Exits` section below; overview map: [[Wiki/Maps/Caves-Overview-Map]].

## Lair Description

Barred oaken door; skulls + ominous warning in common runes. Secret mechanism to unbar from outside (1-in-6 per person to detect). Forced: three 1s on d6; noise alerts area 26. Knock spell: bar falls noisily, 2 rounds before guards react.

- **Room 23 — Common Room:** 5 males + 8 females + 3 young; males watch the east door to Goblin Lair
- **Room 24 — Torture Chamber:** 2 large hobgoblins (one with whip: hits knock victim prone + stunned 1–2 rounds); **6 prisoners chained to walls:** (1) half-dead merchant — Guild pays 100 gp + honorary status + 1-year fee exemption if rescued; (2) orc who will fight hobgoblins then flee; (3) man-at-arms (F1) — will serve rescuers 1 year for room/board if given gear; (4) merchant's wife — has dagger +1 in her Keep room; (5) crazy gnoll — will attack rescuers; (6) another man-at-arms as #3; keys hang in southwest corner
- **Room 25 — Common Chamber:** 4 males + 5 females + 9 young; preparing for feast; pewter dishes (25 gp set)
- **Room 26 — Guard Room:** 6 hobgoblins (3 with crossbows); rush to entry if door battered; d6 each of gp/sp/cp
- **Room 27 — Armory:** 3 guards in chain mail; secret entrance to area 31; substantial armor/weapon stores (plate mail, chain mail, elf-sized chain, 13 crossbows, 51 spears, 19 pole arms, 220+ arrows with 14 silver-headed, 9 score bolts)
- **Room 28 — Storeroom:** 1 guard; goods looted from goblins
- **Room 29 — Guard Room:** 2 guards + 2 females; females alert areas 30 and 31 if intruders spotted
- **Room 30 — Chief's Quarters:** Chief (AC 2, HD 5, hp 22, D 3–10, ML 10); 4 large females; false bottom in iron box: 25 pp + 200 gp + 115 ep + 400 sp + 100 gp gem + potion of poison; wand of paralyzation (7 charges) hidden in kindling near fireplace; silver + gem belt (600 gp)
- **Room 31 — Guard Room:** 4 guards; alerts adjacent areas

## Exits

Node IDs are room numbers (`F1`…) except unnumbered map features: `F_mouth` is the cave mouth onto the ravine; `F_door` Barred door; `F_jct` Inner passage junction; `F_jct_left` Left Inner passage junction; `F_jct_right` Right Inner passage junction; `F_south` South passage + stairs. `↔` is two-way, `→` one-way. Confidence is shown only when below high. Secret doors are `gm_only`.

- RAVINE ↔ F_mouth
- D_stairs (Lair D) ↔ F23 [door, medium confidence] — F23 'east door communicates with goblin lair'
- D21 (Lair D) ↔ F28 [secret door, gm_only] — hobgoblins steal supplies via it
- F_mouth ↔ F_door [door barred]
- F_door ↔ F_jct [medium confidence]
- F_jct ↔ F_jct_left
- F_jct_left ↔ F26 [medium confidence]
- F_jct_left ↔ F27 [door, medium confidence]
- F27 ↔ F31 [secret door, gm_only] — text says 'secret entrance' to alert chief
- F31 ↔ F29 [door, medium confidence]
- F31 ↔ F30 [door, medium confidence]
- F29 ↔ F30 [door] — F29 females alert F30 and F31
- F29 ↔ F28 [stairs, medium confidence]
- F_jct ↔ F_south [stairs, medium confidence]
- F_south ↔ F25 [medium confidence]
- F_jct ↔ F_jct_right [medium confidence]
- F_jct_right ↔ F24 [medium confidence]
- F_jct_right ↔ F23 [door, medium confidence]

Overview map and ravine links: [[Wiki/Maps/Caves-Overview-Map]].

## Cross-References

- [[Wiki/Locations/Caves-of-Chaos]]
- [[Wiki/Factions/Hobgoblin-Tribe-F]]
