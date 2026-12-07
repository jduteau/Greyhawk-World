---
type: knowledge
domain: map
name: "Guild House — Map"
confidence: inferred
source: B2
covers: "[[Wiki/Locations/Keep-on-the-Borderlands]]"
created: 2026-12-06
updated: 2026-12-06
---

# Guild House — Map

Interior of area 16, the Guild House, in the outer bailey of [[Wiki/Locations/Keep-on-the-Borderlands]]. **Inferred:** the room labels were assigned from the map image, not the module text; verify before relying on them.

![[Wiki/Maps/assets/b2_guildhouse_graph.png]]

## Nodes

| ID | Name | Notes |
|---|---|---|
| `EXT` | Outside (Outer Bailey) | Area 16 sits in the outer bailey |
| `F1_N` | 1F north wing office | Large room, railing/counter divides it, 3 desks, chests; stairs down at north end |
| `F1_ND` | 1F stairs down (north end) | Stairs-down symbol, likely to cellar (not described in text) |
| `F1_NW` | 1F west room A (far west) | Bed, chest; door to the north wall |
| `F1_W2` | 1F west room B (fireplace) | Fireplace, chair, chest; doors north and south |
| `F1_SW` | 1F south-west room | Desk, chest, bed |
| `F1_M` | 1F middle rooms (two beds) | Two beds and a table; door to north wing |
| `F1_E` | 1F east room (stair room) | Fireplace with secret door, desk, closet, spiral stairs up |
| `F2_N` | 2F north wing dormitory | Many beds, desk, closet; large room |
| `F2_S` | 2F stair landing (south-east) | Stairs down from 2nd floor, end of east wing |
| `F2_E` | 2F east rooms | Beds, fireplace, chest |
| `F2_C` | 2F central room (desk) | Desk, chairs, closets, fireplace |
| `F2_W` | 2F west rooms | Beds, desk, fireplace, chests |

## Exits

`↔` is two-way, `→` one-way. Confidence is shown only when below high. Secret doors are `gm_only`.

- EXT ↔ F1_N [door, medium confidence] — Door on east wall of north wing
- F1_N ↔ F1_ND [medium confidence] — Stairs down at north end
- F1_N ↔ F1_M [door, medium confidence] — Door at the wing junction
- F1_N ↔ F1_E [secret door, gm_only, medium confidence] — S marker beside the fireplace on the wall between wings
- F1_N ↔ F1_E [low confidence] — Open gap with chair near the east end
- EXT ↔ F1_NW [door, medium confidence] — Door on north wall
- EXT ↔ F1_W2 [door, medium confidence] — Door on north wall
- EXT ↔ F1_E [door, medium confidence] — Door on north wall, east end
- F1_W2 ↔ F1_SW [door, medium confidence] — Door south of the fireplace room
- F1_M ↔ F1_SW [door, low confidence] — Door in the south partition of the middle rooms
- F1_E ↔ F2_S [stairs] — Spiral stairs up in the south-east corner
- F2_S ↔ F2_E [medium confidence]
- F2_E ↔ F2_C [door, medium confidence]
- F2_C ↔ F2_W [door, medium confidence]
- F2_N ↔ F2_C [secret door, gm_only, medium confidence] — S marker at the wing junction
- F2_N ↔ F2_E [low confidence] — Wings share a long wall; opening unclear

## Cross-References

- [[Wiki/Locations/Keep-on-the-Borderlands]]
- [[Wiki/Maps/Keep-Map]]
- [[Wiki/Maps/_index]]
