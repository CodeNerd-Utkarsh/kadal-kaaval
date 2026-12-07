# Kadal Kaaval — plan

Builds happen **only in CI** (GitHub Actions): nothing needs Android Studio or a local
Android SDK. Locally you only need Node 22 + pnpm to run the core tests.

## M0 · Skeleton

Monorepo, docs, a tested geo core and alert engine, and an Expo app that runs a simulated
voyage. CI builds a debug APK.

| Issue | Work                                                           |
| ----- | -------------------------------------------------------------- |
| #1    | Monorepo setup (pnpm, TypeScript, ESLint, Prettier)            |
| #2    | Vision, spec, plan (this)                                      |
| #3    | Geo core: FR-GEO-01…05                                         |
| #4    | Border pack format, synthetic border, validator: FR-PACK-01…04 |
| #5    | Alert engine: FR-ALR-01…06                                     |
| #6    | Mobile app shell with simulated voyage: FR-APP-01, 02          |
| #7    | CI: lint, typecheck, tests, Android debug APK artifact         |

**Exit:** the APK from CI installs on a phone and walks through every alert state on the
simulated voyage.

## M1 · First alarm at sea

| Issue | Work                                         |
| ----- | -------------------------------------------- |
| #8    | Background GPS foreground service            |
| #9    | Loud alarm over silent mode                  |
| #10   | Real IMBL pack from the 1974 / 1976 treaties |
| #11   | Tamil / English UI                           |
| #12   | Battery and GPS duty cycling                 |
| #13   | Voyage log and replay                        |

**Exit:** on a real boat ride (with the real pack), the phone raises the right states in the
pocket with the screen off.

## M2 · Field-ready

| Issue | Work                               |
| ----- | ---------------------------------- |
| #14   | Field test protocol with fishermen |
| #15   | Signed release APK                 |
| #16   | Optional ESP32 buzzer over BLE     |

## Definition of done

Code + tests referencing spec IDs, CI green, issue closed by its PR, board card moved.
