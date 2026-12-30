# Adopt Me Script Hub

<img src="media/icon.svg" alt="Adopt Me Script Hub icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> 📁 **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

Adopt Me Script Hub ships as a self-contained x64 folder aimed at clean installs on Windows 10 and Windows 11. Profiles and cache stay under the package root so multiple copies can run side by side.

The project layout keeps media assets, profiles and logs in separate folders under the install root. Hot-reload config and local profile stores are enabled by default. Optional GPU backends can be selected from the active profile when the host provides suitable drivers. SHA-256 checksums are published next to each release asset.

**Direct download:** [https://riftex.cc/r/adopt-me-script-hub](https://riftex.cc/r/adopt-me-script-hub)

- Release page with ZIP builds
- Version badge on the release header
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🚀 Performance
- Cache warm paths for faster panel open times on typical SSDs.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks on a bounded pool.
- Grid density can be tuned without restarting the app.
### ⚙️ Profiles & Layout
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.
- Profile keys that disappear in a newer build are ignored safely.
### 🗂️ Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.
- Logs stay under the install root by default.
### 📦 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.
- Portable x64 folder layout with no system-wide changes.
## Default Configuration Profile

```json
{
  "package": "adopt-me-script-hub-portable",
  "target": "Adopt Me Script Hub",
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

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Screen-reader friendly labels are included for primary actions.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Diagnostic exports stay local unless you choose to attach them to an issue.

## Startup Path
- Cold start loads only the modules referenced by the active profile.
- Warm start reuses the local cache when the install drive is fast enough.
- Optional GPU paths fail soft and fall back without aborting the process.
- A short status line in the log marks which backend was selected.

## Profile Isolation
- Each extracted copy keeps its own `profiles/` tree next to the binary.
- Switching machines is a folder copy; no registry keys are required.
- Broken profiles are renamed with a `.bad` suffix instead of crashing startup.
- Export helpers can pack a single profile for sharing between installs.

## Verification
- SHA-256 values are published next to each release asset.
- Local checksum helpers can re-hash the portable folder after copy.
- VC++ runtime fragments ship in the archive when the host does not provide them.
- Side-by-side version folders make rollback a rename away.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`auto-farm` · `setup-adopt-me-script-hub` · `utility` · `software-engineering` · `adopt-me-script-hub-setup` · `install-adopt-me-script-hub` · `script-pack-2026` · `open-source` · `windows-x64` · `developer-tools` · `roblox-macro-windows` · `portable-x64` · `script-hub` · `rbx-scripts` · `roblox-script-hub-2026` · `roblox-helper-2026` · `roblox-script` · `lua-script` · `roblox-tools` · `game-scripts`

### Topics
`roblox-script-hub-2026` · `rbx-scripts` · `portable-x64` · `2026-release` · `adopt-me-script-hub-setup` · `script-hub`
