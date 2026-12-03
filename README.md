# Shizuku for HyperOS – UserService fix & reliable autostart (patches)

Patches for **[Shizuku](https://github.com/RikkaApps/Shizuku)** by RikkaW – the app that lets other apps use system APIs
without root – that make it work reliably on **Xiaomi HyperOS (MediaTek, Android 16/17)** without root.
Original project: [github.com/RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku) · [shizuku.rikka.app](https://shizuku.rikka.app)

**Where to find what**

| What | Where |
|---|---|
| 📖 Guide with all background | [XDA thread](https://xdaforums.com/t/guide-xiaomi-15t-pro-hyperos-3-android-17-shizuku-that-survives-reboots-no-more-5g-but-no-internet-and-a-few-more-fixes-no-root.4811338/) |
| 🔑 ShizuKey – ESP32 key that starts Shizuku without a PC | [shizukey](https://github.com/Zmuggi/shizukey) |
| 🤖 MacroDroid macros that use Shizuku | [macrodroid-hyperos](https://github.com/Zmuggi/macrodroid-hyperos) · Reddit post (link follows) |
| ⬆️ Proposed upstream | [drafts/PULL_REQUEST.md](drafts/PULL_REQUEST.md) |

> **Not an official Shizuku project.** This repository contains **patches and documentation only** –
> no APK. The Shizuku licence forbids distributing builds that use the name *Shizuku*, the
> application id `moe.shizuku.privileged.api` or the Shizuku icon. Build it yourself for
> private use, or help getting the changes upstream.

Tested on: Xiaomi 15T Pro (MediaTek MT6991), HyperOS 3.0, Android 17, Shizuku 13.6.0.

## What is fixed

| # | Problem | Fix |
|---|---|---|
| 1 | Apps using a Shizuku **UserService** crash on HyperOS/MediaTek (Android 16–17): `NullPointerException` in `LoadedApk.makeApplicationInner`, because `ActivityThread.mBoundApplication` is `null` | `01_fix_userservice_hyperos.patch`: fill `AppBindData` before `makeApplication()`, fall back to a package context. *(Upstream fixed the same crash differently in Shizuku-API on 2026-11-19 – not yet in a Shizuku release.)* |
| 2 | **Start on boot** without root tries exactly once, 3 s after boot – usually before Wi-Fi is connected | Job-based start (`JobScheduler`) as soon as Wi-Fi is up, retries with back-off, 15-minute watchdog |
| 3 | Autostart switches on wireless debugging in **any** Wi-Fi → Android asks in hotels/cafés | Starts only in **remembered networks** (learned automatically, fingerprint subnet + gateway, no location permission) and in the Wi-Fi of a [ShizuKey](https://github.com/Zmuggi/shizukey) hardware key |
| 4 | Android 17 restarts wireless debugging on **every** Wi-Fi change and asks in untrusted networks | Wireless debugging is switched **off again after a successful start** (option, default on) |
| 5 | `PendingIntent` network callbacks are one-shot (released 5 s after delivery) | Callback is re-armed only while Shizuku is not running (boot, update, watchdog) |
| 6 | Watchdog with a network constraint never runs in a Wi-Fi **without internet** (JobScheduler only looks at the default network) | Watchdog without network constraint |
| 7 | `rish` printed errors to stdout; rish release build | Two upstream fixes from Shizuku-API (`04_`, `05_`) |

New settings section *“Auto start via wireless debugging”*: last start attempt, remembered networks,
ShizuKey detection, switch-off option, `WRITE_SECURE_SETTINGS` status (tap copies the adb command).

## HyperOS notes

- HyperOS hides apps **installed via `adb install`** from *Background autostart*. Update Shizuku once
  through the normal package installer (open the APK on the phone) – then it appears in the list.
- Every `adb install` resets the HyperOS autostart permission of the app to *denied*.
  Updates through the normal installer keep it.
- Also switch off *“Pause app activity if unused”* for Shizuku.

## Build

See [BUILD.md](BUILD.md). In short: clone Shizuku at `b844bc49` (v13.6.0 + 5), apply the patches,
build with JDK 21: `./gradlew :manager:testReleaseUnitTest :manager:assembleRelease`.

## Tests

- Unit tests for the network rules (9/9).
- On the device: restart after crash at home (2 s), start via Wi-Fi callback after Wi-Fi off/on (4 s),
  emergency start in the ShizuKey Wi-Fi (2 s), switch-off after start, start with wireless debugging off (3 s).

## Thanks

- **RikkaW** and all **[Shizuku contributors](https://github.com/RikkaApps/Shizuku/graphs/contributors)** for Shizuku –
  none of this would exist without it. If Shizuku helps you, star the [original repository](https://github.com/RikkaApps/Shizuku).
- **vvb2060** for maintaining [Shizuku-API](https://github.com/RikkaApps/Shizuku-API) and for fixing the HyperOS
  UserService crash upstream (commit 707ea66); the two rish fixes in this repository are taken from there.

## Licence

Shizuku is © RikkaW and contributors, Apache License 2.0 with additional restrictions (see
[LICENSE](LICENSE) and [NOTICE](NOTICE)). These patches are provided under the same licence.

---

## Deutsch (Kurzfassung)

Patches für Shizuku, damit es auf **Xiaomi HyperOS (MediaTek, Android 16/17)** ohne Root zuverlässig läuft.
**Kein offizielles Shizuku-Projekt**, nur Patches und Doku, keine APK (Lizenz). Behoben: Absturz von
UserService-Apps, Autostart nur einmal 3 s nach dem Booten, Nachfragen in fremden WLANs. Neu: Start nur in
gemerkten WLANs und im ShizuKey-WLAN, kabelloses Debugging wird nach dem Start wieder ausgeschaltet.
HyperOS-Hinweis: Per USB installierte Apps fehlen in „Hintergrund-Autostart“ → einmal über den normalen
Installer aktualisieren. Dank an RikkaW und alle Shizuku-Mitwirkenden – Original: [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku).
Anleitung: [XDA](https://xdaforums.com/t/guide-xiaomi-15t-pro-hyperos-3-android-17-shizuku-that-survives-reboots-no-more-5g-but-no-internet-and-a-few-more-fixes-no-root.4811338/) · ShizuKey: [shizukey](https://github.com/Zmuggi/shizukey) · Makros: [macrodroid-hyperos](https://github.com/Zmuggi/macrodroid-hyperos).
