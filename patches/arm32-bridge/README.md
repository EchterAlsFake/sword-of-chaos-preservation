# `arm32-bridge` Patches for Sword of Chaos 9.0.2

These patches apply cleanly on top of [`braxten509/arm32-bridge`](https://github.com/braxten509/arm32-bridge) (`main` at commit `8343836`).

## Patches Included

1. **`0001-legacy-bionic-file-descriptor.patch`**
   - Exposes legacy bionic `FILE` descriptors to ARM32 guests.
   - Fixes the world-entry crash in Sword of Chaos 9.0.2.
2. **`0002-soc-surface-cache-and-ogre-pacing.patch`**
   - Strictly scoped to `com.allstargames.ggplay.wsjjde` and `libGame.so` / `libGame-arm32.so` with prologue verification and fallback on mismatch.
   - All features are **opt-in** via Android system properties:
     - `debug.arm32bridge.soc.surface_cache=1`: Caches coherent `(EGL_WIDTH, EGL_HEIGHT)` pairs for active window surfaces queried from `libGame` (with immediate invalidation on surface/lifecycle changes + 250 ms bounded refresh). Eliminates ~30,000 redundant host `eglQuerySurface` calls/sec.
     - `debug.arm32bridge.soc.wall_clock=1`: Overrides `clock()` strictly inside `Ogre::Timer::{reset, getMillisecondsCPU, getMicrosecondsCPU}` with monotonic wall-clock microseconds, fixing the CPU-time starvation loop (10.7 FPS -> 24.4 FPS).
     - `debug.arm32bridge.soc.target_fps=<15..240>`: Verifies `Ogre::Root::sleep(unsigned long)`'s Thumb-2 prologue and raises `Ogre::Root`'s `mFrameRate` (`[this + 0xbc]`) from the game's 25 FPS cap to `60` or `120` FPS.

## Applying to `arm32-bridge`

```bash
git clone https://github.com/braxten509/arm32-bridge.git
cd arm32-bridge
git am /path/to/sword-of-chaos-preservation/patches/arm32-bridge/0001-legacy-bionic-file-descriptor.patch
git am /path/to/sword-of-chaos-preservation/patches/arm32-bridge/0002-soc-surface-cache-and-ogre-pacing.patch
```

## Enabling on Device (ADB)

```bash
adb shell setprop debug.arm32bridge.soc.surface_cache 1
adb shell setprop debug.arm32bridge.soc.wall_clock 1
adb shell setprop debug.arm32bridge.soc.target_fps 120   # or 60
```

> [!NOTE]
> If reinstalling a freshly converted APK on Android 16 / HyperOS resets runtime storage permissions and the in-game updater reports *"Schreiben fehlgeschlagen"*, grant storage access:
> ```bash
> adb shell pm grant com.allstargames.ggplay.wsjjde android.permission.READ_EXTERNAL_STORAGE
> adb shell pm grant com.allstargames.ggplay.wsjjde android.permission.WRITE_EXTERNAL_STORAGE
> ```
