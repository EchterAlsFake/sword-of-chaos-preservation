# Sword of Chaos Preservation Project

> [!WARNING]
> **Active Development & AI-Assisted Project**
> This project is in early, active development and is **heavily AI-assisted**. Expect rapid changes, rough edges, and incomplete components while we build out the client patches, patcher, and clean-room private server.

> [!IMPORTANT]
> **Legal & Copyright Notice**
> - This repository **does not host, distribute, or link to any copyrighted game content**, including APKs, OBBs, native game libraries (`libGame.so`), assets, artwork, audio, or third-party proprietary files.
> - This repository contains **only original source code, compatibility/performance patches, documentation, and clean-room server tooling**.
> - To use anything in this project, **you must supply your own legally obtained copy** of the game APK.
> - This project does **not** bypass DRM, does **not** provide cheats, exploits, or unfair modifications for official servers, and is **not** affiliated with, endorsed by, or connected to AllStar Games or Kunlun.

## Mission

*Sword of Chaos – Machtklinge* (`com.allstargames.ggplay.wsjjde`) is an aging ARMv7-only Android MMORPG whose official servers are nearly empty and inevitably headed toward shutdown. Modern 64-bit-only Android phones can no longer install 32-bit-only APKs, and even when run through an ARM32 compatibility layer, latent bugs in the game's OGRE render loop lock it to ~10 FPS.

The goal of this project is to preserve the game's story and gameplay for modern hardware with a clean, self-hosted workflow:

1. **Standalone Private Server (`server/`)** — run a single local CLI binary / executable to start your own clean-room server.
2. **User-Side APK Patcher (`patcher/`)** — supply your own game APK to a patch script that applies the ARM64 compatibility/FPS fixes and redirects AllStar's server endpoints to your own server address.
3. **Play on Modern ARM64 Android** — smooth 60/120 FPS gameplay without P2W walls or reliance on dying official infrastructure.

## Current Status & Verified Test Hardware

- **Test Device:** **Xiaomi 15** (Snapdragon 8 Elite, HyperOS / Android 16, 120 Hz display)
- **Tested Client:** Sword of Chaos – Machtklinge `9.0.2` (`com.allstargames.ggplay.wsjjde`, `libGame.so` SHA-256 `712e4fc23a6aa76709b17794a2074b7ec418c6e189aeea0d65c4e0f103a8608c`)
- **Compatibility Layer:** [arm32-bridge](https://github.com/braxten509/arm32-bridge)

### Verified On-Device Benchmarks (Xiaomi 15, 120 Hz)

| Configuration | Submitted / Displayed FPS | Frame Interval (p50 / p90) | Notes |
|---|---:|---:|---|
| Baseline (`surface_cache=1` only) | **10.71 FPS** | 98.8 ms / 98.8 ms | Game's `clock()` + `select(µs)` spin loop starves itself |
| + `soc.wall_clock=1` | **24.41 FPS** | 41.2 ms / 41.3 ms | Fixes CPU-time vs wall-time pacing (hits game's 25 FPS cap) |
| + `soc.target_fps=60` | **61.47 FPS** | 16.5 ms / 16.5 ms | Smooth 60 FPS lock |
| + `soc.target_fps=120` | **117.67 FPS** | **8.2 ms / 8.3 ms** | Near-locked native 120 Hz |

> [!TIP]
> **Xiaomi / HyperOS Fullscreen & Touch Alignment:** Enable HyperOS's per-app **"Notch immer anzeigen"** ("Always show notch") setting for Sword of Chaos so the game fills the full display without a black strip and touches align accurately.

## Repository Layout

- [`patches/arm32-bridge/`](patches/arm32-bridge/README.md) — Migrated, verified patches for `arm32-bridge`:
  - `0001-legacy-bionic-file-descriptor.patch`: Exposes legacy bionic `FILE` descriptors to ARM32 guests (fixes the world-entry crash).
  - `0002-soc-surface-cache-and-ogre-pacing.patch`: Opt-in window-surface dimension cache, monotonic wall-clock pacing for `Ogre::Timer`, and opt-in `Ogre::Root` FPS target override (`60` / `120` FPS).
- [`patcher/`](patcher/README.md) — Planned user-side APK patch script (replaces official server endpoints with a user-supplied server address and packages the compatibility bridge).
- [`server/`](server/README.md) — Planned clean-room private server CLI binary.

## License

Licensed under the [GNU General Public License v2.0](LICENSE) (matching `arm32-bridge`).
