<div align="center">

# Antigravity Pause / Play & Window Utility

Pause and resume active prompts in Google Antigravity while keeping queued messages and your input draft intact, plus window geometry persistence for builds older than v2.29.0.

<a href="https://github.com/amiltonjr/Antigravity-IDE-WindowSize" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-24292e?style=for-the-badge&logo=apple&logoColor=white" alt="Platform: macOS | Windows | Linux" /></a>
<a href="https://www.python.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.8+" /></a>
<a href="https://www.python.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-2ea44f?style=for-the-badge" alt="Standard Library Only" /></a>
<a href="https://comandanteamilton.com.br/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Author-Amilton%20Camargo%20Junior-blueviolet?style=for-the-badge" alt="Author: Amilton Camargo Junior" /></a>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#pause-and-play-controls">Pause and play controls</a> •
  <a href="#quick-start">Quick start</a> •
  <a href="#cli-reference">CLI reference</a> •
  <a href="#updating-antigravity-and-this-tool">Updates</a> •
  <a href="#restoring-stock-files">Restore</a> •
  <a href="#macos-codesigning-and-keychain-prompt">macOS notice</a> •
  <a href="#author">Author</a>
</p>

</div>

## Overview

By default, Google Antigravity only provides `Cancel` and `Queue message` while an agent prompt is running. Cancelling a prompt stops the run immediately and can consume or disrupt follow-up messages you already queued.

Running `patch_antigravity_window.py` with `--add-pause` injects a contextual Pause / Play controller into the composer footer inside `app.asar` (or `resources/app` for unpacked Linux builds). When you pause a turn, the tool captures in-flight context from `trajectorySlice`, pulls pending items out of the backend queue into local storage so they do not fire early, and replaces the cancellation banner with `The process has been paused.` When you click Play, execution continues through an internal turn that stays hidden from the timeline, your input draft remains untouched, and your held queue is re-submitted in order.

For Antigravity builds older than v2.29.0, running the script without flags also patches `dist/utils.js` to save and restore window width, height, display coordinates, and maximized state. On v2.29.0 and newer, Antigravity persists window state natively through `windowState.js`, so the script leaves that part untouched.

Everything runs on Python 3.8+ with standard library modules only.

## Pause and play controls

The injected controls sit directly beside Antigravity's native `Cancel` and `Queue message` actions and stay hidden whenever a session is idle.

### 1. Active run with Pause button

While a prompt is running, an amber Pause button appears next to the native Stop button.

<p align="center">
  <img src="assets/pause-running.png" alt="Antigravity running prompt with the injected amber Pause button" width="760" />
</p>

### 2. Paused state with held queue and draft preserved

Clicking Pause halts the active invocation, replaces the cancellation text with `The process has been paused.`, and moves any pending `Queued Messages` into a managed card where you can send any item immediately, move it back to the editor, or delete it. A red-square Cancel button lets you discard only the paused run while keeping those queued items, and the green Play button shows a counter badge for how many messages are waiting.

<p align="center">
  <img src="assets/paused-queue.png" alt="Antigravity paused state showing held Queued Messages card, Play button with badge, and Cancel paused button" width="760" />
</p>

### 3. Resumed run with hidden continuation turn

Clicking Play dispatches an internal continuation prompt with the partial context captured before pausing. The continuation message and the intermediate turn toolbar are hidden from the conversation view, and your queued items are restored in their original order.

<p align="center">
  <img src="assets/resume-seamless.png" alt="Antigravity resumed state with hidden continuation prompt and restored native queue" width="760" />
</p>

```mermaid
flowchart LR
    A["Prompt running"] --> B["Click Pause"]
    B --> C["Snapshot context and hold queue"]
    C --> D["Paused ('The process has been paused.')"]
    D --> E["Click Play"]
    E --> F["Resume hidden turn and restore queue"]
```

## Quick start

Run the script from your terminal (`python` on Windows, `python3` on macOS and Linux):

```bash
# Inject or update the Pause/Play controls and close Antigravity automatically if running
python3 patch_antigravity_window.py --add-pause --kill

# Or run interactively (asks before closing Antigravity)
python3 patch_antigravity_window.py --add-pause

# Check patch status, Antigravity version, and pending updates
python3 patch_antigravity_window.py --status
```

You can also use the wrapper scripts included in the repository:

- macOS and Linux: `./run.sh --add-pause --kill` (use `sudo ./run.sh` only if Antigravity lives in a system directory like `/opt`)
- Windows: `.\run.bat --add-pause --kill` (or `.\run.ps1 --add-pause --kill` in PowerShell)

<p align="center">
  <img src="assets/cli-status.png" alt="Terminal output from patch_antigravity_window.py --status on Antigravity v2.42.0" width="760" />
</p>

## CLI reference

| Option | Argument | What it does |
|---|---|---|
| `--add-pause` | - | Injects or updates the contextual Pause / Play controller beside `Queue message` and `Cancel`. |
| *(none)* | - | Applies window geometry persistence on builds older than v2.29.0, or confirms native persistence on v2.29.0+. |
| `--status` | - | Shows whether `--add-pause`, window persistence, backups, and pending updates are present. |
| `--update` | - | Applies a pending official update (or checks online for Antigravity IDE on Linux) and re-applies your patches. |
| `--selfupdate`, `--self-update` | - | Updates `patch_antigravity_window.py` to the latest version from GitHub. |
| `--restore`, `--undo` | - | Restores `app.asar` (or `utils.js` in unpacked installs) from the factory backup. |
| `--force`, `--force-restore` | - | Forces `--restore` even if Antigravity updated after the patch was recorded. |
| `--kill` | - | Closes running Antigravity processes before patching, updating, or restoring. |
| `--shortcut`, `--create-shortcut` | - | Creates or refreshes the Linux `.desktop` launcher and icon in `~/.local/share/applications`. |
| `--app` | `<path>` | Targets a custom Antigravity folder, executable, or `app.asar` path. |
| `-v`, `--version` | - | Prints the script version and exits. |

## Updating Antigravity and this tool

When Antigravity downloads a new release into its local updater cache, apply the update and re-inject `--add-pause` in one command:

```bash
# macOS / Linux
./run.sh --update --add-pause --kill

# Windows
.\run.bat --update --add-pause --kill
```

If `--add-pause` was already active before the update, `--update` reads `app.asar.patch_info.json` (or the previous `utils.js` marker) and keeps it enabled automatically. If Google's updater already finished installing the new version when you restarted the app, `--update` detects that the cached installer is not newer, cleans up the leftover cache, and patches the current build directly.

To update `patch_antigravity_window.py` itself from GitHub:

```bash
python3 patch_antigravity_window.py --selfupdate
```

<p align="left">
  <a href="https://antigravity.google/download" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Download-Official%20Google%20Antigravity%20IDE-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Download Official Google Antigravity IDE" />
  </a>
</p>

## Restoring stock files

To revert Antigravity back to its unmodified state:

```bash
python3 patch_antigravity_window.py --restore
```

On Windows, run `.\run.bat --restore` or `python patch_antigravity_window.py --restore`. Before overwriting `app.asar`, the script compares SHA-256 hashes against `app.asar.patch_info.json`. If Google updated Antigravity after you patched it, `--restore` aborts instead of downgrading your app with an older backup; pass `--force` only if you intentionally want to override that check.

## macOS codesigning and Keychain prompt

Modifying `app.asar` on macOS updates the `ElectronAsarIntegrity` header hash in `Info.plist` and re-signs the app bundle with an ad-hoc signature (`codesign --force --deep -s -`) so Gatekeeper allows it to launch. Because macOS ties Keychain permissions to the app signature, the first launch after patching may ask once for Keychain access (`"Antigravity wants to access key '...' in your keychain"`). Choose "Always Allow" to continue.

## Author

Amilton Camargo Junior (Comandante), <a href="https://comandanteamilton.com.br/" target="_blank" rel="noopener noreferrer">comandanteamilton.com.br</a>
