---
type: knowledge
domain: map
name: "Traders' Establishment — Map"
confidence: established
source: T1
covers: "[[Wiki/Locations/Village-of-Hommlet]]"
created: 2026-12-06
updated: 2026-12-06
---

# Traders' Establishment — Map

Interior of building 13, the Traders' Establishment in [[Wiki/Locations/Village-of-Hommlet]]. Checked by the GM.

![[Wiki/Maps/assets/t1_trader_graph.png]]

## Nodes

`BY` is the yard, `WH` the warehouse, `S1`–`S10` the numbered rooms.

| ID | Name | Notes |
|---|---|---|
| `OUT` | Outside (street) |  |
| `BY` | 13 Barnyard |  |
| `WH` | 12 Warehouse / barn |  |
| `S1` | 1 Clothing and packs |  |
| `S2` | 2 Footwear, gloves, belts |  |
| `S3` | 3 Hand tools |  |
| `S4` | 4 Lighting equipment |  |
| `S5` | 5 Food and herbs |  |
| `S6` | 6 Ropes, chains, dungeoneering gear |  |
| `S7` | 7 Pole arms and shields |  |
| `S8` | 8 Other weapons and missiles |  |
| `S9` | 9 Armor and helmets |  |
| `S10` | 10 Shop counter area |  |
| `OFF` | 11 Trader's private room |  |
| `FLOOR` | Open trading house floor (areas 1-10 are places within it) |  |

## Exits

`↔` is two-way, `→` one-way. Confidence is shown only when below high. Secret doors are `gm_only`.

- BY ↔ WH [door] — Double door from 13 to 12
- OUT ↔ S1 [door] — Exterior door into 1
- OUT ↔ WH [door] — Exterior door into 12
- OUT ↔ BY [door] — Exterior door into 13
- FLOOR ↔ S1 — Areas 1-10 are different places within one open room
- FLOOR ↔ S2 — Areas 1-10 are different places within one open room
- FLOOR ↔ S3 — Areas 1-10 are different places within one open room
- FLOOR ↔ S4 — Areas 1-10 are different places within one open room
- FLOOR ↔ S5 — Areas 1-10 are different places within one open room
- FLOOR ↔ S6 — Areas 1-10 are different places within one open room
- FLOOR ↔ S7 — Areas 1-10 are different places within one open room
- FLOOR ↔ S8 — Areas 1-10 are different places within one open room
- FLOOR ↔ S9 — Areas 1-10 are different places within one open room
- FLOOR ↔ S10 — Areas 1-10 are different places within one open room
- S6 ↔ OFF [curtain] — Curtain, not a secret door
- OFF ↔ BY [secret door, gm_only] — Secret door from 11 to 13

## Cross-References

- [[Wiki/Locations/Village-of-Hommlet]]
- [[Wiki/Maps/Village-Map]]
- [[Wiki/Maps/_index]]
