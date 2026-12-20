# KitchenClock

Cooking timer app for the smart wearable (HarmonyOS watch). Users create several named timers (title, content, seconds), see them in a list with a countdown, and open a detail page. Each timer is published as a system timer reminder through `reminderAgentManager`; while the app is open, an in-app watcher also checks every second and, when a timer ends, posts a notification, vibrates for 2 seconds and plays an alarm sound for about 6 seconds. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page with `Navigation` (`NavigationMode.Stack`) and a `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Background Tasks Kit (`reminderAgentManager`, `backgroundTaskManager`), Notification Kit, Sensor Service Kit (`vibrator`), Media Kit (AVPlayer), Audio Kit, AVSession Kit, Image Kit, Localization Kit (`resourceManager`), Ability Kit (`wantAgent`) |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING`, `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host (`Home`, `Create`, `List`, `Details`); requests notification enablement; starts the alarm watcher |
| `entry/src/main/ets/pages/HomePage.ets` | Start screen |
| `entry/src/main/ets/pages/CreatePage.ets` | Timer form; publishes a `REMINDER_TYPE_TIMER` reminder and appends to `alarmList` |
| `entry/src/main/ets/pages/ListPage.ets` | Lists `reminderAgentManager.getValidReminders()` |
| `entry/src/main/ets/pages/DetailsPage.ets` | One timer with its remaining time |
| `entry/src/main/ets/services/AlarmService.ets` | 1-second `setInterval` over `AppStorage` `alarmList`: notification, vibration, alarm sound |
| `entry/src/main/ets/services/NavigationService.ets` | Shared `NavPathStack` |
| `entry/src/main/ets/utils/MediaController.ets` | AVPlayer playback of `songList` entries, starts a continuous task |
| `entry/src/main/ets/utils/AVSessionController.ets` | AVSession setup and control callbacks |
| `entry/src/main/ets/utils/BackgroundUtil.ets` | `startBackgroundRunning` with `AUDIO_PLAYBACK` |
| `entry/src/main/ets/viewmodel/DataModel.ets` | Alarm sounds (`alarm1.mp3`, `alarm2.mp3` in `rawfile`) |
| `entry/src/main/ets/model/ReminderStorageType.ets` | `{ reminderId, endTime }` kept in `alarmList` |

## How alarms fire

- Two paths run side by side: the system reminder (works when the app is closed) and the in-app watcher (sound, vibration and a fixed-id notification only while `Index` is alive; `aboutToDisappear` stops it).
- `alarmList` and `lastNotificationId` live only in `AppStorage`; they are lost when the app process ends.
- `BackgroundUtil` asks for an `AUDIO_PLAYBACK` continuous task, but `module.json5` declares no `backgroundModes` on `EntryAbility`; add `"backgroundModes": ["audioPlayback"]` if background audio is needed.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.842); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (reminders and vibration need a real device); allow notifications on first launch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep the permissions in `module.json5` in step with the kits used (reminders, continuous task, vibration).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
