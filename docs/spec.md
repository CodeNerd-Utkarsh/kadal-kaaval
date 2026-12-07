# Kadal Kaaval — specification

IDs are referenced from issues, commits and tests. "NM" = nautical mile (1852 m).

## Functional requirements

### Geo core (`packages/core`)

| ID        | Requirement                                                                                         |
| --------- | --------------------------------------------------------------------------------------------------- |
| FR-GEO-01 | Distance between two WGS-84 points (haversine on a 6371.0088 km sphere), in metres.                 |
| FR-GEO-02 | Shortest distance from a point to a polyline of great-circle arcs, with the nearest point.          |
| FR-GEO-03 | Which side of the boundary a point is on (`home` / `foreign`), using the pack's declared home side. |
| FR-GEO-04 | Speed and course from successive fixes; ignore fixes worse than the configured accuracy.            |
| FR-GEO-05 | Time to cross: if the boat is closing on the line, seconds until it reaches it at current speed.    |

### Border packs (`packages/core`, `data/`)

| ID         | Requirement                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------------------- |
| FR-PACK-01 | A pack is JSON matching `borderpack.v1` (id, version, name EN/TA, source, home side, lines, sha256). |
| FR-PACK-02 | Each line is an ordered list of turning points joined by great-circle arcs.                          |
| FR-PACK-03 | `synthetic: true` packs are accepted only in demo mode and are labelled everywhere in the UI.        |
| FR-PACK-04 | A validator checks the schema, coordinates, self-intersection and checksum (CLI + CI).               |

### Alert engine (`packages/core`)

| ID        | Requirement                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------------------ |
| FR-ALR-01 | States: `NO_FIX`, `SAFE`, `CAUTION`, `WARNING`, `DANGER`, `CROSSED`.                                                     |
| FR-ALR-02 | Default thresholds (distance to line on home side): caution ≤ 5 NM, warning ≤ 2 NM, danger ≤ 0.5 NM.                     |
| FR-ALR-03 | Time-to-cross escalates: ≤ 30 min → at least WARNING, ≤ 10 min → at least DANGER.                                        |
| FR-ALR-04 | Hysteresis: de-escalate only after 0.2 NM margin **and** 30 s in the lower state, so GPS jitter does not flap the alarm. |
| FR-ALR-05 | No fix for 60 s → `NO_FIX` (never shown as safe).                                                                        |
| FR-ALR-06 | Engine is a pure function `(state, fix, pack, config) → state`; no I/O, deterministic, fully unit tested.                |

### Mobile app (`apps/mobile`)

| ID        | Requirement                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------- |
| FR-APP-01 | One big status screen: state colour, distance in NM and km, direction to the line, time to cross. |
| FR-APP-02 | Simulated voyage mode (demo) that drives the same engine as real GPS.                             |
| FR-APP-03 | Background GPS through an Android foreground service with a persistent notification (#8).         |
| FR-APP-04 | Alarm sound + vibration that plays in silent / DND mode, until acknowledged (#9).                 |
| FR-APP-05 | Tamil and English, large text, works for low-literacy users through colour + sound (#11).         |
| FR-APP-06 | Voyage log stored on the phone; replay and export (#13).                                          |

## Non-functional requirements

| ID     | Requirement                                                                         |
| ------ | ----------------------------------------------------------------------------------- |
| NFR-01 | Works with no internet, no SIM and no account, indefinitely.                        |
| NFR-02 | Runs on Android 8+ phones with 2 GB RAM.                                            |
| NFR-03 | Battery: a 12-hour trip uses ≤ 25 % on a typical 4000 mAh phone (#12).              |
| NFR-04 | From a fix to the alarm sounding: ≤ 2 s.                                            |
| NFR-05 | Never shows SAFE without a recent fix and a non-synthetic pack (outside demo mode). |
| NFR-06 | No data leaves the phone unless the user exports it.                                |
