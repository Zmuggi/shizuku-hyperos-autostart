# Draft: comment for RikkaApps/Shizuku issue #1198

Confirming this on **Xiaomi 15T Pro, HyperOS OS3.0, Android 17 (SDK 37), MediaTek MT6991**:
`ActivityThread.mBoundApplication` is `null` in the server process, so `LoadedApk.makeApplication()`
throws a `NullPointerException` in `makeApplicationInner` and every app using a UserService fails.

Commit 707ea66 in Shizuku-API (“server-shared: revert *Pass Application instead of Context to UserService*”,
2026-11-19) avoids the crash. For reference, an alternative that keeps the `Application` object is to
fill `AppBindData` (`processName`, `appInfo`, `compatInfo`, `info`) before calling `makeApplication()` and
to fall back to the package context if that fails – tested here for several days without problems.

It would be great to get a Shizuku release that includes the API fix. Thanks for Shizuku!

(My patches and test notes: [shizuku-hyperos-autostart](https://github.com/Zmuggi/shizuku-hyperos-autostart))
