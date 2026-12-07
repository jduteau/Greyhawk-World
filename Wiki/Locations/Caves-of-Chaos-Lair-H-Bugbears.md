---
type: entity
entity-type: location
name: "Caves of Chaos — Lair H: Bugbear Clan"
status: active
source: B2
confidence: canon
region: "Kron Hills / Gnarley Wood borderlands, Viscounty of Verbobonc"
location_status: active
layer: campaign
created: 2026-12-06
updated: 2026-12-06
---

# Caves of Chaos — Lair H: Bugbear Clan

Part of the [[Wiki/Locations/Caves-of-Chaos]]. Split out from the parent page on 2026-12-06; content is unchanged from the original. Exits are listed in the `## Exits` section below; overview map: [[Wiki/Maps/Caves-Overview-Map]].

## Lair Description

Deceptive welcoming signs in multiple languages. Guards offer food-on-skewers, then use them as clubs with +2 surprise bonus.

- **Room 35 — Guard Room:** 3 bugbears (HD 3+1, hp 11 each, D 2–8); 2d10 gp each; large gong for alarm
- **Room 36 — Chieftain's Room:** Chief (HD 4+1, hp 18, D 3–12); hand axe +1 on wall (hurls first); female mate (HD 3+1, hp 12, gold earrings 100 gp); 6 silk pieces in bedding (20 gp each); gray chest on ceiling ledge: 1,462 sp + ivory/alabaster statue (200 gp) + 2 potions of healing (break if roughly handled); key to Room 37 in chief's pouch with 29 pp + 3 gems (50 gp each); knows secret door to Lair I (escape route)
- **Room 37 — Spoils Room:** Locked (chief's key); shield +1 (used as herb tray); quality foodstuffs + leather hides + 3 barrels ale + tun wine + small keg oil (400 gp total if sold at Keep, excluding shield and oil)
- **Room 38 — Common Room:** 3 males + 7 females + 3 young; silver urn (175 gp) blackened near fireplace
- **Room 39 — Guard Room:** 2 males + 3 females; tend slaves; keys to Rooms 40 and 41 on opposite wall
- **Room 40 — Slave Pen:** 3 kobolds, 1 goblin, 4 orcs, 2 humans (optionally + 1 dwarf + 2 elves); chained; all fight bugbears if armed; humans behave as Hobgoblin prisoners; dwarf/elves may help while party remains in Caves
- **Room 41 — Slave Pen:** 3 hobgoblins, 2 gnolls, 1 rebel bugbear (will fight all other inhabitants), 1 hero (F4, Str 18, hp 24, evil — will betray or rob rescuers when opportunity arises); chained

*2 bugbears out hunting return day after first party visit with human corpse + 83 gp.*

## Exits

Node IDs are room numbers (`H1`…) except unnumbered map features: `H_mouth` is the cave mouth onto the ravine; `H_jct` Entry hall junction; `H_ncor` North corridor (stairs); `H_slope` Slope. `↔` is two-way, `→` one-way. Confidence is shown only when below high. Secret doors are `gm_only`.

- RAVINE ↔ H_mouth
- H_mouth ↔ H_jct
- H_jct ↔ H35
- H_jct ↔ H_slope [slope, medium confidence]
- H_slope ↔ H38 [slope, medium confidence]
- H_jct ↔ H39 [stairs, medium confidence] — text: keys hang on wall opposite the stairs
- H35 ↔ H_ncor [stairs, medium confidence]
- H_ncor ↔ H36 [door, medium confidence]
- H_ncor ↔ H37 [door locked, medium confidence]
- H39 ↔ H40 [door locked]
- H39 ↔ H41 [door locked]
- H36 ↔ I43 (Lair I) [secret door, gm_only, medium confidence] — text: chief's escape route to minotaur (I45); map S marks NW of H36

Overview map and ravine links: [[Wiki/Maps/Caves-Overview-Map]].

## Cross-References

- [[Wiki/Locations/Caves-of-Chaos]]
- [[Wiki/Factions/Bugbear-Clan-H]]
