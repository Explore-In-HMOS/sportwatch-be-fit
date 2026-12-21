# BeFit

SportWatch strength training tracker. The home swiper has history, routines and a gym profile; the user builds a routine, names it with an on-screen keyboard, records weight and reps per set with live heart rate, and gets a summary with volume, effort and muscle split. The gym pages (account, subscription, entry QR, nearby gyms) show mock data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json`, FA model (`apiType: faMode`) |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.0(18) compatible, 6.0.1(21) target (`build-profile.json5`) |
| System modules | `@system.router`, `@system.sensor` (heart rate), `@system.file`, `@system.storage`, `@system.vibrator` |
| Permissions | `ohos.permission.READ_HEALTH_DATA` (heart rate), `ohos.permission.VIBRATE` |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, permissions, page list |
| `entry/src/main/js/MainAbility/pages/index/` | Three-page swiper: history, routines, profile |
| `entry/src/main/js/MainAbility/pages/custom-routine/`, `routine-selection/`, `routine-name-keyboard/` | Create a routine: sets, movement picker, name |
| `entry/src/main/js/MainAbility/pages/workout/`, `movement/` | Active workout with timer, and the set, weight and reps pickers |
| `entry/src/main/js/MainAbility/pages/summary/`, `history-detail/` | Results after a workout and from history |
| `entry/src/main/js/MainAbility/pages/gym-*/` | Mock gym pages |
| `entry/src/main/js/MainAbility/common/models/` | Workout factories, movement to muscle map, compact history format |
| `entry/src/main/js/MainAbility/common/services/heart-rate-service.js` | Singleton heart rate source, `real` or `mock` |
| `entry/src/main/js/MainAbility/common/storage/` | `file-manager.js` over `@system.file`, routine and history storage |
| `entry/src/main/js/MainAbility/common/styles/` | Shared CSS |

## Data model

| Data | Where |
|---|---|
| Number of routines | `internal://app/routine_count.txt` |
| Routine name | `@system.storage` key `be_fit_routineID_<id>` |
| Routine movements | `internal://app/be_fit_routine_<id>.json` |
| History | `internal://app/workout_history.json`, newest first |

- History is kept under 3,400 characters (`MAX_BYTES`): the oldest entries are dropped. Keep the short keys (`n`, `t`, `d`, `v`, `m`) and the `name|reps|kg|done/total` movement strings.
- Pages use `Router.replace` and pass state as JSON strings in params (`workoutData`, `startTime`). A page that forgets to pass them back loses the running workout.
- Movement names are the keys of `movementData` in `movement-data.js`; a new movement needs its muscles there.

## Heart rate

- `subscribe` starts the sensor once; `unsubscribe` only drops the callback. Call `stop()` when a workout ends or is left.
- If the sensor fails, the service switches to simulated values without telling the user. Look for "falling back to Mock" in the log before trusting a reading.
- A warning popup opens once per page above 150 bpm.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical device. Signing and device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
5. Heart rate needs a physical SportWatch worn on the wrist.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components.
- Clear intervals before leaving a page, as `workout.js` does.
- Go through `fileManager` for files and `VibratorUtil` for vibration.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
