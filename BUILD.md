# Build

Requirements: Git, JDK 21, Android SDK with NDK 28.2 and CMake 3.22.1.

```sh
git clone https://github.com/RikkaApps/Shizuku.git
cd Shizuku
git checkout b844bc49            # v13.6.0 + 5 commits
git submodule update --init      # api -> a27f6e4

# API submodule: HyperOS fix + two rish fixes
cd api
git apply ../../patches/01_fix_userservice_hyperos.patch
git apply ../../patches/04_api_rish_stderr_fix.patch
git apply ../../patches/05_api_rish_release_build_fix.patch
cd ..

# Manager: build adjustments + autostart (+ everything else)
git apply ../patches/06_shizuku_hyperos_autostart.patch

./gradlew :manager:testReleaseUnitTest :manager:assembleRelease
# APK: out/apk/shizuku-*-release.apk
```

Notes

- `02_build_anpassungen.patch` and `03_autostart.patch` are older intermediate steps; `06_…` contains
  the complete manager changes (it already includes 02 and 03).
- Windows: keep the source path short (e.g. map it with `subst`), otherwise the NDK build hits the
  260-character path limit.
- Without `signing.properties` the build is signed with your local debug key. Use your own key and
  keep it safe; an update must be signed with the same key as the installed app.
- Install the first time with `adb install`, later **update through the phone's package installer**
  (HyperOS keeps the autostart permission only then).

After installing: pair Shizuku once via *Wireless debugging* as usual, then open
*Settings → Auto start via wireless debugging* and check that `WRITE_SECURE_SETTINGS` is granted.
