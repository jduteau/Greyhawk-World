---
type: knowledge
domain: map
name: "Village of Hommlet — Map"
confidence: inferred
source: T1
covers: "[[Wiki/Locations/Village-of-Hommlet]]"
created: 2026-12-06
updated: 2026-12-06
---

# Village of Hommlet — Map

Roads and building links for [[Wiki/Locations/Village-of-Hommlet]] (buildings `V1`–`V33`). **Inferred:** the village map has no doors, so road and frontage links are read from the map and have not been fully checked. Interiors: the Inn, Church and Guard Tower have `## Exits` on their Location pages; the Traders' Establishment is [[Wiki/Locations/Traders-Establishment]].

![[Wiki/Maps/assets/t1_village_graph.png]]

## Nodes

Building numbers match the village key. `track`, `path`, `road` and `frontage` link types are used here.

| ID | Name | Notes |
|---|---|---|
| `V1` | 1 Farmer (prosperous cottage, large barn) |  |
| `V2` | 2 Farmer (modest farmhouse and barn) |  |
| `V3` | 3 Woodcutter's cottage |  |
| `V4` | 4 Farmer (well-kept farm) |  |
| `V5` | 5 Farmer (prosperous farmhouse, widower) |  |
| `V6` | 6 Leatherworker |  |
| `V7` | 7 Inn of the Welcome Wench |  |
| `V8` | 8 Blacksmith |  |
| `V9` | 9 Village Hall |  |
| `V10` | 10 Weaver |  |
| `V11` | 11 Tailor |  |
| `V12` | 12 Farmer |  |
| `V13` | 13 Trader / Traders' Establishment |  |
| `V14` | 14 Teamster |  |
| `V15` | 15 Jewels and Money Changer |  |
| `V16` | 16 Cabinet Maker and Limner |  |
| `V17` | 17 Potter |  |
| `V18` | 18 Brewer |  |
| `V19` | 19 Herdsman |  |
| `V20` | 20 Church of St. Cuthbert |  |
| `V21` | 21 Farmer (cheese) |  |
| `V22` | 22 Miller (mill and home) |  |
| `V23` | 23 Farmer (reclusive) |  |
| `V24` | 24 The Grove (Druid) |  |
| `V25` | 25 Herdsman (large barn) |  |
| `V26` | 26 Wheel and Wainwright |  |
| `V27` | 27 Village Elder (walled manor) |  |
| `V28` | 28 Carpenter |  |
| `V29` | 29 Stonemason |  |
| `V30` | 30 Castle site (double fieldstone walls) |  |
| `V31` | 31 Guard Tower (Burne and Rufus) |  |
| `V32` | 32 Tents and wattle huts |  |
| `V33` | 33 Overgrown track |  |
| `XR` | Main crossroads (Inn / Blacksmith) |  |
| `RN` | North road |  |
| `RF` | North road fork (NW road / teamster road) |  |
| `RNW` | NW road (trader, jeweler, church) |  |
| `RW` | West lane (cabinet maker, brewer) |  |
| `RS` | South road |  |
| `RSW` | South-west road fork |  |
| `RE` | East road |  |
| `OFF_E` | Off map east: road to Nyr Dyv and the Temple |  |
| `OFF_S` | Off map south: road south |  |
| `OFF_W` | Off map west/south-west: road west |  |
| `OFF_NW` | Off map north-west: road along the stream |  |
| `OFF_MOAT` | Off map: overgrown track continues about 2-3 miles through hills and bogs to the Moathouse |  |

## Exits

`↔` is two-way, `→` one-way. Confidence is shown only when below high. Secret doors are `gm_only`.

- XR ↔ RN [road, medium confidence]
- RN ↔ RF [road, medium confidence]
- RF ↔ RNW [road, medium confidence]
- XR ↔ RS [road, medium confidence]
- RS ↔ RSW [road, medium confidence]
- XR ↔ RE [road, medium confidence]
- RNW ↔ RW [road, low confidence] — Branch to west lane inferred
- RE ↔ OFF_E [road] — Labelled TO NYR DYV & THE TEMPLE
- RS ↔ OFF_S [road, medium confidence]
- RSW ↔ OFF_W [road, medium confidence]
- RNW ↔ OFF_NW [road, low confidence]
- V7 ↔ XR [frontage, medium confidence]
- V8 ↔ XR [frontage, medium confidence]
- V6 ↔ XR [frontage, medium confidence]
- V9 ↔ RN [frontage, medium confidence]
- V10 ↔ RN [frontage, medium confidence]
- V11 ↔ RN [frontage, low confidence]
- V12 ↔ RN [frontage, medium confidence]
- V13 ↔ RF [frontage, medium confidence]
- V13 ↔ RNW [frontage, low confidence]
- V15 ↔ RNW [frontage, medium confidence]
- V17 ↔ RNW [frontage, medium confidence]
- V20 ↔ RNW [frontage, medium confidence]
- V16 ↔ RW [frontage, medium confidence]
- V18 ↔ RW [frontage, medium confidence]
- V19 ↔ RNW [frontage, low confidence] — Cottage west of the stream near the NW road
- V5 ↔ RS [frontage, low confidence] — On a lane west of the south road
- V4 ↔ RS [frontage, medium confidence]
- V1 ↔ RS [frontage, low confidence]
- V2 ↔ RSW [frontage, medium confidence]
- V3 ↔ RSW [frontage, low confidence] — Footpath to the woodcutter
- V26 ↔ RE [frontage, medium confidence]
- V25 ↔ RE [frontage, low confidence]
- V28 ↔ RE [frontage, medium confidence]
- V29 ↔ RE [frontage, medium confidence]
- V27 ↔ RE [frontage, low confidence] — Walled manor reached by a lane south to the road
- V32 ↔ RE [frontage, low confidence]
- V30 ↔ RE [frontage, low confidence]
- V31 ↔ V30 [frontage, medium confidence] — Tower stands within the castle works
- V14 ↔ RF [road, medium confidence] — Teamster at the north end of the road
- V14 ↔ V21 [road, medium confidence] — Road/stream track running north-east
- V21 ↔ V22 [road, medium confidence]
- V22 ↔ V23 [road, medium confidence]
- V24 ↔ V25 [path, low confidence] — Grove reached by path from the south part of the village
- V24 ↔ RS [path, low confidence]
- V33 ↔ RE [track, medium confidence] — Overgrown track leads to the Moathouse area
- V33 ↔ OFF_MOAT [track] — Track leads off into rugged hills and scrub, 2-3 miles to the ruined moat house

## Cross-References

- [[Wiki/Locations/Village-of-Hommlet]]
- [[Wiki/Locations/Traders-Establishment]]
- [[Wiki/Maps/Hommlet-Building-Maps]]
- [[Wiki/Maps/_index]]
