# Draft: Pull request to RikkaApps/Shizuku

**Title:** Reliable start on boot without root (job-based, Wi-Fi allowlist, works on HyperOS)

**Description**

On devices without root, *Start on boot* currently makes exactly one attempt 3 s after boot. On many
devices (tested: Xiaomi 15T Pro, HyperOS 3, Android 17) Wi-Fi is not connected yet at that point, so
Shizuku never starts.

This PR

- schedules a `JobScheduler` job that runs as soon as Wi-Fi is connected and retries with back-off,
- adds a 15-minute watchdog job (no network constraint, because JobScheduler only evaluates the default
  network and a local-only Wi-Fi never becomes default),
- only switches on wireless debugging in **allowed networks**: networks where Android already trusts
  wireless debugging are remembered automatically (fingerprint: IPv4 subnet + gateway, no location
  permission needed); optional detection of a local hardware key network (192.168.4.0/24 *and* no
  default route),
- switches wireless debugging off again after a successful start (option, default on) – Android 17
  restarts it on every Wi-Fi change and prompts in untrusted networks while it is enabled,
- re-arms a `PendingIntent` network callback while Shizuku is not running (these callbacks are
  released by ConnectivityService 5 s after the first delivery),
- shows the last attempt, remembered networks and the `WRITE_SECURE_SETTINGS` state in the settings,
- includes unit tests for the network rules.

Tested on the device: restart after crash (2 s), start after Wi-Fi off/on via callback (4 s),
start in a local key network (2 s), start with wireless debugging initially off (3 s).

Background, logs and device tests: [shizuku-hyperos-autostart](https://github.com/Zmuggi/shizuku-hyperos-autostart) · [XDA thread](https://xdaforums.com/t/guide-xiaomi-15t-pro-hyperos-3-android-17-shizuku-that-survives-reboots-no-more-5g-but-no-internet-and-a-few-more-fixes-no-root.4811338/).

Thanks for Shizuku! Happy to split this into smaller PRs (e.g. 1: job + retry, 2: allowlist, 3: switch-off option) or to
rename strings/keys to match the project's conventions.
