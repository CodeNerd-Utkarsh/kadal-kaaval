# Kadal Kaaval · கடல் காவல்

**Offline maritime border alarm for fishermen.** A phone app that warns a fishing boat
_before_ it crosses the India–Sri Lanka International Maritime Boundary Line (IMBL).

It needs no internet, no AI and no account. It uses only the phone's GPS and a border data
pack stored on the device.

> [!WARNING]
> 🚧 This is the skeleton stage. **Do not use it for navigation.** The only border bundled
> today is a clearly labelled **SYNTHETIC test line**. The real IMBL pack arrives in
> [#10](../../issues/10).

- **Why:** fishermen from Rameswaram, Pamban and Nagapattinam are arrested, often after
  drifting across the line at night without knowing it. Satellite transponders cover the
  larger boats. Small boats usually have only a phone. → [`docs/project02.md`](docs/project02.md)
- **What exactly:** [`docs/spec.md`](docs/spec.md) (FR/NFR IDs)
- **When:** [`docs/plan.md`](docs/plan.md) · [project board](../../projects)

## How it works

### 1. System architecture

Everything runs on the phone. The only network use is GitHub, which builds the app and ships
it to users.

```mermaid
flowchart TB
    subgraph Build["☁️ Build time · GitHub Actions"]
        direction TB
        T["Treaty coordinates<br/>(1974 + 1976 IMBL, UN DOALOS)"] --> P["Border pack JSON<br/>borderpack.v1"]
        P --> V{"Validator<br/>schema · checksum ·<br/>self-intersection"}
        V -- pass --> APK["Android APK<br/>(pack bundled inside)"]
        V -- fail --> X["❌ CI fails"]
    end

    APK -. "install once<br/>(Play / sideload / Bluetooth share)" .-> Phone

    subgraph Phone["📱 Phone at sea · fully offline"]
        direction TB
        GPS["GNSS chip<br/>GPS · NavIC · GLONASS"] --> FS["Foreground service<br/>(survives screen off)"]
        FS --> Core
        subgraph Core["packages/core · pure TypeScript"]
            direction TB
            G["Geo core<br/>distance · side · speed ·<br/>time to cross"] --> E["Alert engine<br/>state machine + hysteresis"]
        end
        Pack[("Border pack<br/>on device")] --> G
        E --> UI["Status screen<br/>colour · NM · ETA"]
        E --> AL["🔊 Alarm<br/>sound + vibration,<br/>ignores silent mode"]
        E --> LOG[("Voyage log<br/>on device")]
    end
```

### 2. What happens on every GPS fix

```mermaid
sequenceDiagram
    autonumber
    participant GPS as GNSS chip
    participant FS as Foreground service
    participant Geo as Geo core
    participant Eng as Alert engine
    participant Out as Screen / Alarm / Log

    GPS->>FS: fix (lat, lon, accuracy, time)
    FS->>FS: drop it if accuracy is poor (FR-GEO-04)
    FS->>Geo: fix + border pack
    Geo->>Geo: nearest point on the great-circle arcs (FR-GEO-02)
    Geo->>Geo: home or foreign side? (FR-GEO-03)
    Geo->>Geo: speed, course, time to cross (FR-GEO-04/05)
    Geo->>Eng: distance, side, time to cross
    Eng->>Eng: thresholds + hysteresis → new state (FR-ALR-02…04)
    Eng-->>Out: state changed?
    alt escalated
        Out->>Out: 🔊 alarm until acknowledged
    else same / de-escalated
        Out->>Out: update screen only
    end
    Out->>Out: append to voyage log
    Note over FS,Eng: no fix for 60 s → NO_FIX alarm (never "safe")
```

### 3. Alert states

Distances are measured to the line on the home side. NM means nautical mile (1.852 km).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NO_FIX
    NO_FIX --> SAFE: good fix
    SAFE --> CAUTION: ≤ 5 NM
    CAUTION --> WARNING: ≤ 2 NM or ≤ 30 min to cross
    WARNING --> DANGER: ≤ 0.5 NM or ≤ 10 min to cross
    DANGER --> CROSSED: on the foreign side
    CROSSED --> DANGER: back on the home side

    DANGER --> WARNING: +0.2 NM margin for 30 s
    WARNING --> CAUTION: +0.2 NM margin for 30 s
    CAUTION --> SAFE: +0.2 NM margin for 30 s

    SAFE --> NO_FIX: no fix for 60 s
    CAUTION --> NO_FIX: no fix for 60 s
    WARNING --> NO_FIX: no fix for 60 s
    DANGER --> NO_FIX: no fix for 60 s
    CROSSED --> NO_FIX: no fix for 60 s
```

The state can escalate several levels in one fix; for example, a fast boat can go from SAFE
to DANGER at once. It de-escalates only one level at a time, after the margin has held for
30 s. That keeps GPS jitter near a threshold from making the alarm flap.

| State   | Colour       | Sound                                   |
| ------- | ------------ | --------------------------------------- |
| NO_FIX  | grey         | repeating chirp                         |
| SAFE    | green        | none                                    |
| CAUTION | yellow       | one chime                               |
| WARNING | orange       | alarm, repeats every 2 min              |
| DANGER  | red          | continuous alarm until ack              |
| CROSSED | flashing red | continuous alarm + "turn back" in Tamil |

### 4. Repository layout

```mermaid
flowchart LR
    subgraph repo["kadal-kaaval (pnpm workspace)"]
        core["packages/core<br/>geo · packs · alert engine<br/>(no React, no I/O)"]
        data["data/packs<br/>*.borderpack.json"]
        mobile["apps/mobile<br/>Expo / React Native"]
        docs["docs/<br/>vision · spec · plan"]
    end
    data --> core
    core --> mobile
    ci["GitHub Actions"] -->|lint · typecheck · test| core
    ci -->|expo prebuild + gradle| mobile
    mobile --> apk(["app-debug.apk artifact"])
```

The core holds all the safety logic. It is plain TypeScript with no platform code, so it is
tested exhaustively with unit tests. The app is a thin shell around it.

## Development

You only need Node 22 and pnpm. Android builds run **only in CI**, so you don't need Android
Studio or an SDK.

```sh
pnpm install
pnpm test        # core unit tests
pnpm typecheck
pnpm lint
```

To get the APK, open the latest green run of the **CI** workflow and download the
`app-debug` artifact.

## Status

| Milestone | Scope                                                              |
| --------- | ------------------------------------------------------------------ |
| **M0**    | Skeleton: geo core, packs, alert engine, simulated voyage, CI APK  |
| M1        | Background GPS, loud alarm, real IMBL pack, Tamil UI, battery, log |
| M2        | Field tests, signed release, optional ESP32 buzzer                 |

## Disclaimer

Kadal Kaaval is a warning aid, not a navigation instrument. It does not replace charts,
official transponders or seamanship. Border data comes from published treaties and may have
errors. Always keep a safe margin from the line.
