# Car Game Sample App

Smart wearable (HarmonyOS watch) 2D endless lane-dodging car game ("Endless Ride"). The car accelerates on its own across 4 lanes; the player steers by touching the left or right half of the screen or by tilting the watch, brakes with an on-screen button or a touchless thumb-to-finger tap detected from the accelerometer, and scores one point per obstacle car that leaves the screen. Six vehicle types, roadside decorations and a smoke trail are drawn on a `Canvas`. A settings page switches language (Turkish, English, Chinese, applied live), control mode, tilt sensitivity and the gesture brake; settings and the best score persist. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; three `@Entry` pages in `main_pages.json` (`Index`, `Game`, `Settings`) |
| SDK | `compatibleSdkVersion` 5.0.0(12), `targetSdkVersion` 6.0.2(22) (`build-profile.json5`); `modelVersion` 6.0.2 |
| Kits | Sensor Service Kit (accelerometer), Crypto Architecture Kit (`cryptoFramework.createRandom` for spawn randomness), ArkUI (`Canvas`, `AppStorage`, `PersistentStorage`), Ability Kit, Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.ACCELEROMETER` |
| Tested on | Huawei Watch 5 (README) |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Registers `PersistentStorage` defaults (`controlMode`, `bestScore`, `tiltSensitivity`, `gestureBrake`, `language`; default language Turkish) and loads `pages/Index` |
| `pages/Index.ets` | Menu: title, best score, Start and Settings buttons |
| `pages/Game.ets` | Canvas rendering, 16 ms `setInterval` loop, touch and tilt steering, brake, finger-tap detection, smoke particles, game over |
| `pages/Settings.ets` | Language, control mode, tilt sensitivity slider, gesture brake toggle |
| `model/GameEngine.ets` | Rendering-independent logic: speed, brake floor, steering, obstacle and decoration spawn, collision, score |
| `model/GameTypes.ets` | `GameStatus`, `ControlMode`, `CarType` specs, storage keys, `LANE_COUNT` |
| `model/Localization.ets` | `Language` enum and string tables (TR, EN, ZH) used instead of resource strings |

## How the game loop works

- `Game.ets` calls `GameEngine.update(dt)` every tick; the engine knows nothing about drawing, so logic changes belong there and drawing changes in `Game.ets`.
- Braking never drops below `cruiseSpeed * brakeFloorRatio`; releasing it recovers to the cruise speed, which keeps rising up to `maxSpeed`. The spawn interval shrinks by 0.02 s per spawn down to 0.6 s.
- The accelerometer is subscribed (about 20 ms interval) only when tilt mode or the gesture brake is on, and unsubscribed with the loop in `aboutToDisappear`. Keep that pairing.
- Finger-tap tuning: `tapJerkThreshold`, `tapDebounceMs`, `gestureHoldMs` in `Game.ets`. On the emulator use touch mode; tilt and tap need a real accelerometer.
- Navigation is half migrated: each page `@Provide`s its own `NavPathStack`, `Index` calls `pushPathByName('pages/Game')` without a `Navigation` container or route map, and `Game`/`Settings` call `pop()` on their own stacks. Fix this (one `Navigation` with `NavDestination` pages, or `router`) before relying on page changes.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (target API 22).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch (tilt and tap brake need one) or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- UI text goes into all three tables in `model/Localization.ets`.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
