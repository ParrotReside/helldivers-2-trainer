# Helldivers 2 Trainer

<img src="media/icon.svg" alt="Helldivers 2 Trainer icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Compact x64 release focused on local presets, clean extract flow and optional GPU backends.**

This package delivers Helldivers 2 Trainer as a compact portable build. Layout and settings are stored locally, which makes it easy to move the folder or keep several working versions on the same machine.

Config files are plain JSON next to the executable. Redirecting cache via an environment variable is supported when the install drive is constrained, and profile switches do not require a restart of the whole shell.

**Direct download:** [https://riftex.cc/r/helldivers-2-trainer](https://riftex.cc/r/helldivers-2-trainer)

- Version badge on the release header
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Release page with ZIP builds

### 🎮 & Runtime Status
| Item | State | Detail |
| --- | --- | --- |
| Win10 / Win11 | Supported | 22H2 / 23H2 / 24H2 |
| x64 portable | Supported | No system installer |
| Profile store | Supported | Local JSON |
| Hot reload | Supported | Built-in |
| Optional GPU | Supported | Per profile |

Drop extra backends into `extensions` when needed.

## Key Features
### 🛠️ Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.

### 📡 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

### 🧪 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 📊 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Install Notes

1. Grab the archive from the [release page](https://riftex.cc/r/helldivers-2-trainer).
2. Unzip to a local directory you control.
3. Run the main binary; no elevated installer step is required for the base path.
4. Persist a profile after the first successful session.

Side-by-side testing is supported: keep older folders intact until the new build is verified. Profiles stay local unless you move them yourself.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `helldivers-2-trainer` | Release archive |

## Default Configuration Profile

```json
{
  "package": "helldivers-2-trainer-portable",
  "target": "Helldivers 2 Trainer",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Search Tags & Compatibility

`setup-helldivers-2-trainer` · `helldivers-2-trainer-download` · `guide-helldivers-2-trainer` · `helldivers-2-trainer-x64` · `helldivers-2-trainer-setup` · `hotkey-trainer` · `install-helldivers-2-trainer` · `game-trainer-2026` · `helldivers-2-trainer-for-pc` · `pc-trainer-2026` · `overlay-tool` · `trainer-pack` · `save-editor-tool` · `single-player-trainer` · `helldivers-2026` · `portable-trainer` · `helldivers-2-trainer-latest` · `helldivers-2-trainer-2026` · `helldivers-2-trainer-portable` · `download-helldivers-2-trainer`

### Topics
`guide-helldivers-2-trainer` · `helldivers-2-trainer-x64` · `helldivers-2-trainer-setup` · `hotkey-trainer` · `install-helldivers-2-trainer` · `game-trainer-2026` · `helldivers-2-trainer-for-pc`
