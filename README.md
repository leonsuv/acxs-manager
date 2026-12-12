# ACXS Manager — Open-Source Assetto Corsa Content Manager Alternative

[![Latest Release](https://img.shields.io/github/v/release/leonsuv/acxs-manager?label=Release&color=f97316)](https://github.com/leonsuv/acxs-manager/releases/latest)
![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white)
![Stack: Rust + Tauri v2](https://img.shields.io/badge/Stack-Rust%20%2B%20Tauri%20v2-orange)

[Download](#download--install) · [Screenshots](#screenshots) · [Features](#feature-overview) · [Build from Source](#building--running) · [Changelog](CHANGELOG.md)



https://github.com/user-attachments/assets/2b90ce90-c847-478d-a6f1-ad7bebb1667b



**ACXS Manager** is a fast, open-source desktop launcher and mod manager for **Assetto Corsa** on **Windows 10/11** — built in Rust and Tauri v2 as a standalone alternative to Content Manager. Manage cars, tracks, skins, and archives, configure Custom Shaders Patch (CSP), Sol/Pure WeatherFX, VR/Triple-screen, and Force Feedback, browse Kunos lobby & community online servers, host dedicated servers with live RCON, inspect KN5 models in a 3D showroom, and analyze `.acreplay` and live lap telemetry — all in one frameless dark-glass window.

*(The legacy `egui`/`eframe` binary remains buildable from the root crate; the primary v0.4.0 desktop app is `src-tauri/` + `ui/`.)*

## Screenshots

| | |
|---|---|
| ![ACXS Manager Paddock dashboard for Assetto Corsa showing featured car, quick launch, and driving statistics](docs/screenshots/v04-paddock.png) | ![ACXS Manager Drive cockpit for Assetto Corsa Quick Race and Practice with 3D track preview and AI grid](docs/screenshots/v04-drive.png) |
| **Paddock**: featured car, quick launch, and content & driving stats at a glance | **Drive**: Quick Race & Practice with 2D/3D rotating track corridor preview, layout selector, and AI grid |
| ![ACXS Manager 3D KN5 Showroom rendering an Assetto Corsa car with skin switcher and telemetry radar](docs/screenshots/v04-showroom.png) | ![ACXS Manager Cars browser for Assetto Corsa with searchable car grid, skins, favorites, and class filters](docs/screenshots/v04-cars.png) |
| **3D Showroom**: KN5 renderer with `ksPerPixelMultiMap` paint compositing, skin switcher, and 6-axis radar | **Cars**: searchable card grid with previews, skins, favorites, and class/tag filters |
| ![ACXS Manager Tracks browser for Assetto Corsa showing track layouts, surface details, and circuit maps](docs/screenshots/v04-tracks.png) | ![ACXS Manager Online Server Browser for Assetto Corsa with car and track ownership badges and driver inspector](docs/screenshots/v04-servers.png) |
| **Tracks**: layout previews, surface details, and track maps | **Online**: live server browser with track/car ownership badges, multi-filter bar, and driver inspector |
| ![ACXS Manager Custom Shaders Patch (CSP) Config Editor for Assetto Corsa with searchable INI sections](docs/screenshots/v04-csp-config.png) | ![ACXS Manager Live Telemetry and Corner Coach for Assetto Corsa showing lap delta traces and corner analysis](docs/screenshots/v04-telemetry.png) |
| **CSP Config**: searchable INI sections, modified-value indicators, and one-click save | **Telemetry & Corner Coach**: lap telemetry, delta traces, and corner-by-corner driving analysis |

Press `Ctrl+K` anywhere to jump to a page, tool, car, or track. Drop any `.zip`, `.7z`, `.tar.gz`, or `.rar` mod archive onto the window to install it. Quick Race and online server joining launch Assetto Corsa directly; Content Manager is not required.

## Download & Install

1. Download the latest Windows release from **[GitHub Releases](https://github.com/leonsuv/acxs-manager/releases/latest)**.
2. Extract and run `ACXS Manager` on **Windows 10/11** — your **Steam Assetto Corsa** installation and `Documents/Assetto Corsa` configuration folder are auto-detected on first launch.
3. **Install mods** by dragging and dropping `.zip`, `.7z`, `.tar.gz`, or `.rar` archives (cars, tracks, skins, PP filters, or JSGME `MODS/`) directly onto the window.
4. **One-click server links:** Register `acmanager://` and `acxs://` URI protocol handling to join online Assetto Corsa servers directly from browser links.

## Feature Overview

- **Frameless Dark-Glass Desktop Shell:** Custom Minimize / Maximize / Close window controls, themed right-click context menus, command palette (`Ctrl+K`), Steam auto-detection, and universal drag-and-drop mod installation (`.zip`, `.7z`, `.tar.gz`, `.rar`, PP filters, and JSGME `MODS/`).
- **Drive:** Quick Race, Practice, Weekend, Track Day (CSP AI Flood), Hotlap, Drift, Drag, and Time Attack with 2D/3D rotating track corridor preview, direct layout selector, searchable Car/Track pickers, Sol/Pure WeatherFX & time-of-day presets, driver aids, and AI grid builder.
- **Garage:**
  - **3D KN5 Showroom:** Real-time Three.js KN5 viewer with `ksPerPixelMultiMap` car-paint compositing, Car Chooser, skin switcher, CSP `.vao-patch` ambient occlusion baker, and 6-axis telemetry radar.
  - **Cars & Tracks:** Fast scanning, filtering, favorites, collections, metadata editing, content health checks & repairs, opt-in `data.acd` unpack/repack, car/track comparison, and CSV/JSON export.
  - **Setups, Livery Painter & Car Tuning:** Setup browser/editor/3-way merge, skin recolouring & licence plates, and engine/mass/fuel/gearing tuning.
- **Online:** Live server browser (Kunos lobby, community directories, LAN, Watchlist, Recent) with immediate track & car ownership badges, `acmanager://` & `acxs://` URI protocol join links, multi-filter bar, and live driver/car inspector.
- **Server, Telemetry & Setup:**
  - **Dedicated Server Manager:** Edit `server_cfg.ini`, CSP `extra_cfg`, & entry lists, start/stop server processes, live UDP RCON admin, and live server status.
  - **Lap Telemetry, Replay Viewer & Corner Coach:** Live UDP telemetry & Windows shared memory reader, standalone 2D/3D `.acreplay` Replay Viewer & clipper, lap delta traces, track map trouble spots, setup suggestions, and CSV export.
  - **Game Settings & CSP:** Display, VR/Triple-screen, Force Feedback (FFB LUT & Per-Car FFB), CSP Lights Patch installer/switcher (with rollback), CSP INI Config Editor, and Sol / Pure WeatherFX.

### Supported Formats & Ecosystem

- **Platform & Discovery:** Windows 10/11 native desktop app with automatic Steam Assetto Corsa & `Documents/Assetto Corsa` detection
- **Mod Archives & Overlays:** `.zip`, `.7z`, `.tar.gz`, `.rar`, post-processing (PP) filters, and JSGME `MODS/` folder management
- **Assetto Corsa Data & 3D Tools:** `.kn5` 3D showroom & export, `data.acd` unpack/repack, CSP `.vao-patch` baker, and 2D/3D `.acreplay` Replay Viewer
- **Shaders, Weather & Controls:** Custom Shaders Patch (CSP), Sol & Pure WeatherFX, VR/Triple-screen rig profiles, FFB LUT, and Per-Car FFB
- **Online & Server Integration:** Kunos lobby & community server browsers, `acmanager://` & `acxs://` URI protocol links, and Dedicated Server + RCON

The full feature coverage matrix is in [ROADMAP.md](ROADMAP.md).

## Architecture

ACXS Manager pairs a pure-Rust core library (`acxs_manager`, **118 modules**, **1,221 unit tests**) with a **Tauri v2 + React 19 + TypeScript + Tailwind CSS v4 + Three.js** desktop UI (`src-tauri/` + `ui/`).

```
acxs-manager/
  src-tauri/            Tauri v2 Rust backend, IPC commands, window & native integrations
  ui/                   React 19 + TypeScript + Tailwind CSS v4 + Three.js frontend
  src/                  Pure-Rust core library (`acxs_manager`: 118 modules, 1,221 tests) + legacy eframe binary
  scripts/              Release packaging & Windows cross-compile helpers
  docs/                 Architecture notes & v0.4.0 screenshots
  BUILD.md              Detailed build instructions for Windows & macOS
  ROADMAP.md            Feature coverage matrix
```

## Building & Running

### Prerequisites

- **Rust** (stable toolchain via `rustup`)
- **Node.js** (LTS) & **npm**
- **Tauri v2 system dependencies** (WebView2 on Windows; Xcode Command Line Tools on macOS)

### Build Tauri v2 Desktop App (Release)

```sh
cd ui && npm install && npm run build
cd ../src-tauri && cargo build --release
```

Output binary: `src-tauri/target/release/acxs-tauri.exe` (Windows) or `src-tauri/target/release/acxs-tauri` (macOS/Linux). You can also run `npx tauri build` from `ui/`/`src-tauri/` to bundle a Windows NSIS/MSI installer.

### Dev Mode

```sh
npm --prefix ui run dev -- --port 1420 --strictPort
cargo run --manifest-path src-tauri/Cargo.toml
```

### Core Library Tests

```sh
cargo test --lib
```

*(See [BUILD.md](BUILD.md) for platform-specific details.)*
