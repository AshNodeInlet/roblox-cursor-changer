# Roblox Cursor Changer

<img src="media/icon.svg" alt="Roblox Cursor Changer icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable Windows build for visual presets and local profiles. Self-contained x64 package with hot-reload config and a minimal dependency footprint.**

Roblox Cursor Changer targets a straightforward install flow on 64-bit Windows hosts. Settings are stored locally, updates arrive as full archives, and optional modules load only when the active profile asks for them.

Media assets, profiles and logs stay under the install root by default. Updates ship as full portable archives so you can keep side-by-side builds for testing, and optional modules load only when the active profile references them, which keeps idle memory lower on lighter machines.

**Direct download:** [https://riftex.cc/r/roblox-cursor-changer](https://riftex.cc/r/roblox-cursor-changer)

- Release page with ZIP / RAR builds
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header

### Software Support and Development Progress Overview
| Component                | Status           | Notes        |
| ---------------------- | ---------------- |  ----------- |
| Windows 10 (22H2) | Supported | Built-in |
| Windows 11 (23H2/24H2) | Supported | Built-in |
| Portable x64 runtime | Supported | Built-in |
| Local profile store | Supported | Built-in |
| Hot-reload config | Supported | Built-in |
| Isolated install folder | Supported | Built-in |

If you need additional backends or parsers, keep them under the `extensions` folder and enable them from the active profile.

## Key Features
### 🔥 Usage Modes
- Extract and run from any writable folder.
- Keep multiple versions side by side.
- Read-only review when required.

### 🔍 Performance
- Low overhead drawing path.
- Optional pre-cache of preview assets.
- Bounded workers for background tasks.

### 🖼️ Visual Presets
- Performance / balanced / quality style packs.
- Hotkey toggle between active presets.
- Per-place or per-game config slots when supported.
- Frame limit helpers for lighter GPUs.

## Installation / Running

### Portable Windows package
1. Open the [release page](https://riftex.cc/r/roblox-cursor-changer) and download the latest ZIP or RAR.
2. Extract to any writable folder (for example `Downloads\RobloxCursorChanger`).
3. Launch the main executable. Default panel toggle is configurable in settings.
4. Save a profile after the first successful start so the next run restores layout and paths.

### Side-by-side versions
Keep each version in its own folder. Profiles are not shared unless you copy the `profiles` directory yourself. This avoids mixing config keys between builds.

### Read-only review mode
Set the access permission flag in the environment or config file before start if the machine must not write into the library tree. Cached previews still work when the cache directory remains writable.

## Repository Structure

```
roblox-cursor-changer/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── index.html
├── robots.txt
├── media/
│   └── icon.png
├── files/
├── .github/
│   └── workflows/
└── profiles/
    └── default.json
```

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues can be filed with the host OS version and a short note about the active profile.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Delete the `cache` folder to reset generated previews without touching profiles.

## System Requirements

| Specification | Details |
| :--- | :--- |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-bit |
| **Memory** | 4 GB minimum (8 GB+ recommended) |
| **Disk** | SSD preferred for cache |
| **Dependencies** | Visual C++ Redistributable (bundled when needed) |
| **Network** | Optional; only for update checks you enable |



## Packaging / Batch Export
- Multi-select supports copy, move and pack download from grid and search results.
- Walk-style folder flattening helps long trees without manual paging.
- Drag-and-drop into folders keeps multi-select state when the lock control is enabled.
- Export lists can be saved next to the active profile for repeat runs.

## Trend & Library Stats
- Optional activity view when the local index is enabled.
- Totals for item count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.
- Refresh rebuilds counts without rewriting profiles.

## Multilingual UI
- Interface strings ship with English as the default pack.
- Additional language files can be dropped into the locale folder when provided.
- Tag translation helpers stay optional and disabled until configured.
- Profile labels remain in the language you type them in.

## Notes on Updates
- Prefer full portable archives over patching in place.
- Keep a previous folder until the new build is confirmed.
- Copy only the `profiles` directory when migrating settings.
- Checksums on the release page should match the downloaded assets.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime on the host.
- Delete `cache` if previews look stale after a major upgrade.
- Run from a writable path; system-protected folders can block profile saves.
- For attach-style tools, confirm the target process is running before inject.


## Additional Layout Notes
- Grid density and preview size are adjustable from settings.
- Profiles are ordinary JSON files and can be edited offline.
- Shortcuts can be rebound without restarting when hot-reload is on.
- The install folder can be moved if you keep relative paths inside profiles.


## Compatibility Matrix
| Area | Detail |
| :--- | :--- |
| OS | Windows 10 22H2+, Windows 11 23H2/24H2 |
| Arch | x86_64 portable |
| Install | Folder extract, no MSI |
| Config | `./profiles` JSON |
| Updates | Full archive replace |

## File Layout Tips
- Keep binaries and profiles on the same volume when possible.
- Avoid OneDrive-locked folders for the active install.
- Name version folders with the package tag for easier rollback.
- Document custom hotkeys in a text file next to the profile if you share setups.

## Search Tags & Compatibility

`roblox-script-hub-2026` · `game-scripts` · `roblox-cursor-changer-2026` · `esp-overlay` · `rbx-scripts` · `lua-script` · `setup-roblox-cursor-changer` · `roblox-macro-windows` · `roblox-cursor-changer-latest` · `roblox-cursor-changer-download` · `roblox-tools` · `roblox-cursor-changer-x64` · `roblox-cursor-changer-setup` · `script-hub` · `cursor-pack` · `roblox-script` · `roblox-cursor-changer-for-pc` · `roblox-cursor-changer-portable` · `roblox-helper-2026` · `guide-roblox-cursor-changer`


### Topics
`esp-overlay` · `rbx-scripts` · `lua-script` · `setup-roblox-cursor-changer` · `roblox-macro-windows` · `roblox-cursor-changer-latest` · `roblox-cursor-changer-download`
