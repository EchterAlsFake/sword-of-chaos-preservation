# User-Side APK Patcher (Planned)

> [!NOTE]
> **Status:** In design / active development.

## Goal

Allow users to bring their **own legally obtained** *Sword of Chaos* APK and run a single patch script:

```bash
# Planned CLI workflow
soc-patch --apk SwordOfChaos.apk --server http://192.168.1.50:8080 --out SwordOfChaos-Preservation.apk
```

The patcher will:
1. Verify the user-supplied APK matches a supported build (e.g., 9.0.2 `com.allstargames.ggplay.wsjjde`).
2. Replace AllStar / Kunlun server endpoints with the user-supplied private server address.
3. Package the ARM64 compatibility bridge (`arm32-bridge`) with the Sword of Chaos crash and FPS fixes enabled.
4. Re-sign the resulting APK locally for installation on modern ARM64 Android devices.

No game assets or copyrighted binaries are distributed by this repository.
