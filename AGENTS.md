# How To Build Cloud File Sync

HarmonyOS smart watch codelab for an offline-first cloud file sync flow with Core File Kit: it seeds `watch-note.json` in the user download folder, queues one upload and one download, runs them through `cloudSync.FileSync` / `cloudSync.CloudFileCache` with progress callbacks, pauses and resumes, toggles a simulated offline mode, shows a simulated conflict (keep watch / keep cloud / merge), persists a read grant with `fileShare`, and lists errors with retry. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` + `NavPathStack` (single `pages/Index` entry, `NavDestination` sub-pages) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Core File Kit (`cloudSync`, `fileIo`, `fileUri`, `fileShare`, `Environment`), Ability Kit, Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.FILE_ACCESS_PERSIST` (used by `fileShare.persistPermission`) |
| Bundle name | `com.hmosdemos.wearable.how_to_build_cloud_file_sync` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Landing screen with status and four nav buttons; hosts the `Navigation` stack and `pageBuilder` |
| `entry/src/main/ets/pages/StartPage.ets` | Sync now, pause/resume, go offline/online, share, conflict card |
| `entry/src/main/ets/pages/TransferPage.ets` | Separate upload and download runs with progress |
| `entry/src/main/ets/pages/QueuePage.ets` | Queue list with direction, state and progress |
| `entry/src/main/ets/pages/ErrorPage.ets` | Error log, retry failed items, clear errors |
| `entry/src/main/ets/service/SyncCoordinator.ets` | Central state: queue, conflicts, online/paused flags, error log, `snapshot()` for the UI |
| `entry/src/main/ets/service/SyncCoordinatorStore.ets` | Module-level singleton `getSyncCoordinator()` shared by all pages |
| `entry/src/main/ets/service/CloudSyncService.ets` | `FileSync`/`CloudFileCache` calls, progress mapping, emulator fallback |
| `entry/src/main/ets/service/EnvironmentPathService.ets` | `Environment.getUserDownloadDir()` with `cacheDir` fallback |
| `entry/src/main/ets/service/FileShareService.ets` | `checkPersistentPermission` / `persistPermission` / `activatePermission` |
| `entry/src/main/ets/service/OfflineQueueService.ets`, `ConflictResolver.ets` | In-memory queue; conflict detection by version string |
| `entry/src/main/ets/util/Constants.ets` | Log tag and file names (`watch-note.json`, `cloud-note.json`, `cloud/watch-note.json`) |

## How the sync works

- `EntryAbility` stores the context in `AppStorage` as `abilityContext`; the coordinator reads it from there.
- Uploads copy the local file to `<filesDir>/cloud/<cloudPath>`, then call `fileSync.start()`. Downloads call `fileCache.start(uri)` and copy the cached file back.
- Every Core File Kit call is guarded by `canIUse` on the syscap. Error `13600001` or a missing `CloudSync.Core` syscap switches to an "Emulator fallback" label instead of failing, so the emulator shows the flow without a cloud service.
- Online/offline is an in-app toggle, not network detection. The conflict is simulated: the first queue item compares the fixed strings `watch-v1` and `cloud-v2`; the chosen resolution only requeues the item, no file content is merged.
- Queue and errors are in memory; they reset when the app restarts.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep the `canIUse` guards when adding Core File Kit calls; cloud sync and folder APIs are not on every watch.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
