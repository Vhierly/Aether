# AetherDesk (Vhierly Fork)

AetherDesk is a Windows desktop app built with Tauri and React for browsing the Steam store, managing game manifests and Lua scripts, tracking DRM, crack, and online-compatibility status across your library, and launching installed titles with a pre-launch RAM optimizer.

This fork tracks selected fixes from upstream ([michelegoku3/Aether](https://github.com/michelegoku3/Aether)) while focusing on store browsing, DRM detection accuracy, library tools, and pre-launch game handling.

## How this fork differs from upstream

| Area | Vhierly fork | Upstream |
|------|--------------|----------|
| Store pagination | Numbered windowed pages (`1 2 3 4 5 … 12`) with unreachable pages disabled | Prev / Next with `Page X of Y` |
| Store filters & sorting | Denuvo, UCO2, Cracked, DRM-Free, and Hide in Library filters; Discount and Price Low-High sorts; DLC toggle; synced storefront filter | Search and basic sort |
| DRM & crack detection | Steam `drm_notice`, concurrent PCGamingWiki fallback with negative cache, isitcracked status, Steam Deck status in Game Info | Denuvo detector with 30-day cache and circuit breaker |
| Library view | Combined status badge (`UCO2 \| Cracked \| Denuvo`), Installing state, badge counters, Fix Pins filter chip, sort selector | Per-game badges |
| Pre-launch Play | RAM optimizer modal with app-level closing, Win32 termination, persisted exclusions, and automatic missing Game Bar prompt suppression | Not included |
| Backup & Logs | Backup search, sort, disk sizes, achievements flag, Prune, and two-step Delete; Log Pause/Resume, Copy filtered lines, clickable WARN/ERROR counters | Basic backup and log views |
| Auto-update | AetherDesk updates from `Vhierly/Aether`; AetherDLL stays on upstream `michelegoku3/Aether` | Both from upstream |

## Features

### Store browsing and DRM info
- Search Steam by name or numeric AppID (with direct `GetItems` fallback when `storesearch` misses an ID, and hub-linked full games preserved).
- Filter by genre, storefront, DLC toggle, badge chips (Denuvo, UCO2, Cracked, DRM-Free), and Hide in Library, with filter-aware trending auto-load and In Library indicators.
- Open Game Info for full DRM notices, Steam Deck compatibility status, and quick links to Steam, SteamDB, and PCGamingWiki.

### Library, backups, and online tools
- Scan Steam libraries with parallel metadata enrichment, badge counters, Fix Pins filtering, per-game Lua/manifest install, pin repair, and Lua + manifest ZIP export.
- Manage backups with resolved game names, disk sizes, achievements flags, search, sorting, Prune, and two-step Delete.
- Run Steamless on supported titles, toggle per-game UCO2 / Online Aether modes (opening the Online panel is read-only until you choose a mode), and repair Steam Workshop manifests with per-item reports.

### Play with pre-launch RAM optimizer
- Preview live system RAM usage, reclaimable memory, and grouped background apps before closing anything, with configurable Min RAM thresholds (`100`, `150`, `250`, `500` MB), Refresh, Select all / Select none, and a collapsible Protected / Kept audit list.
- Unchecked apps persist across launches and are excluded by both PID and app name. You can also choose Play Directly to skip closing background apps.
- Steam, AetherDesk, WebView2, anti-cheat, overlays, other launchers, running Steam games, and session-critical Windows host processes stay protected.
- Multi-process apps (such as browsers and Electron apps) are evaluated by combined group memory so main and worker processes close together, using native Win32 `WM_CLOSE`, `TerminateProcess`, a batched `taskkill /F /T` fallback, and post-kill liveness verification. Generic runtimes (`node.exe`, `python.exe`, `powershell.exe`, etc.) stay per-PID.
- Launches games via `steam.exe -applaunch <appid>` (falling back to `rundll32.exe` URL handling without opening Explorer). When Xbox Game Bar (`Microsoft.XboxGamingOverlay`) is not installed for the current Windows user, AetherDesk disables HKCU GameDVR hooks and neutralizes unhandled `ms-gamebar` protocol prompts before launch.

### Logs, settings, and updates
- View merged, dated logs (`YYYY-MM-DD HH:MM:SS.mmm`) with Pause/Resume, clickable WARN/ERROR filters, filtered copy, and ZIP bundle export (`AetherLog` + `SteamLog`).
- Customize themes (Cyberpunk, Goldmine, Frieren, Halo, plus the Wonderland stylesheet), presence injection, Steam diversion mode, HTTP allowlist, and Hubcap API key, with confirmation before Reset Settings or Steam-closing DLL operations.

## Getting started

1. Remove any other Lua tools installed inside your Steam directory before using AetherDesk.
2. Download the latest portable `AetherDesk-*.zip` from the Releases page of this repository and extract it.
3. Open `AetherDesk.exe` and install AetherDLL from the Aether tab.
4. Scan your Steam library to load installed games and DRM/UCO2 badges.
5. Browse the Store tab to filter titles, inspect DRM info, and download manifests, or use Play from the Library tab.

## Build from source

Prerequisites on Windows: Node.js (22.12+ or 24+), the Rust stable toolchain, and Visual Studio C++ Build Tools.

Build the desktop app directly:

```bash
cd AetherDesk
npm ci
npm run tauri build
```

Run the full verification and portable packaging pipeline (dependency audit, format, lint, tests, release build, and portable ZIP):

```cmd
build_desk.cmd
```

Pass `/skipaudit` or `/skiptests` to skip those stages during local iteration.

## Releases

- Stable AetherDesk releases use `desk-v*` tags (for example `desk-v1.9.9`). Test releases use `tdesk-v*` tags and appear only when Enable test updates is turned on in Settings.
- AetherDLL releases remain upstream (`dll-*` on `michelegoku3/Aether`); this fork does not publish DLL tags.
- Pushing a `desk-v*` or `tdesk-v*` tag triggers GitHub Actions (`.github/workflows/build.yml`), which runs the frontend and Rust quality gates, compiles the release binary, and publishes `AetherDesk-<version>.zip` alongside `latest-desk.json`.
- Update all five Desk version files consistently before tagging with `Tools/bump_version.cmd Desk <X.Y.Z>` (or `Tools/bump_version.ps1 -Component Desk -Version <X.Y.Z>`).
- Override the updater target repository at build time with `AETHER_RELEASE_OWNER` and `AETHER_RELEASE_NAME`.

## Repository layout

- `AetherDesk/` — Tauri desktop app (React/TypeScript frontend in `src/`, Rust backend in `src-tauri/`)
- `AetherDLL/` — C++ payload injected into Steam
- `Tools/` — Maintenance scripts (version bumping, proto regeneration, DLL verification)
- `docs/` — Shared contracts, updater testing notes, and quality gates
- `build_desk.cmd`, `build_dll.cmd` — Local end-to-end build scripts

## Credits

Original project by [michelegoku3](https://github.com/michelegoku3/Aether). Fork maintained by [Vhierly](https://github.com/Vhierly).
