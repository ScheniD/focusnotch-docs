# FocusNotch — Documentation & Releases

**Your MacBook notch. Finally useful.**  
Official Website: **[focusnotch.dev](https://focusnotch.dev)** · Support: `dominiksi@dtechsolutions.eu`

FocusNotch is a native SwiftUI/AppKit macOS utility that turns the MacBook notch — and the top-center edge of external displays — into a minimalist deep-work command center for **Study Tracking**, **Audio Controls**, **Pomodoro + Live-Synth Focus Sounds**, **Apple Calendar**, and **Hidden Bar** menu bar cleanup.

> This public repository hosts FocusNotch's user documentation, changelog, privacy overview, issue tracker, and public release downloads. The FocusNotch application source code is proprietary and maintained privately by D-Tech Solutions.

---

## Requirements

- **macOS 14.0 (Sonoma)** or newer
- **Apple Silicon** (M1, M2, M3, M4)
- **Storage:** Zero setup required — all study data is stored locally in `~/Library/Application Support/FocusNotch/` (`0600` permissions), with optional local loopback PostgreSQL (`postgresql://localhost/focusnotch`).

---

## Installation & First Launch

1. Download the signed & notarized `FocusNotch-3.0.0-AppleSilicon.dmg` from [focusnotch.dev](https://focusnotch.dev) or the [Releases](https://github.com/ScheniD/focusnotch-docs/releases) tab.
2. Open the DMG and drag **FocusNotch** into **Applications**.
3. Launch **FocusNotch** — the interactive Welcome Guide introduces the notch hover trigger, customizable shortcuts, and optional macOS permissions.

---

## Core Tabs & Workflows

| Tab | Shortcut | What it does |
| :--- | :---: | :--- |
| **Home** | `⌘1` | Unified dashboard for Study Mode, live Media, Pomodoro, Caffeine, On-Device Vision OCR Shot, Hidden Bar, and system telemetry |
| **Study** | `⌘2` | Intentional Study Mode timer, daily goal ring, focus score, multi-day streak, per-app donut breakdown (Pro), and 7-day history (Pro) |
| **Audio** | `⌘3` | Artwork/thumbnail, live seekbar, play/pause/skip, and native CoreAudio volume for Spotify, YouTube / browsers, and Apple Music |
| **Pomodoro** | `⌘4` | 25/5, 50/10, and 90/20 presets, stopwatch, auto-Study-Mode sync, and offline procedural Focus Sounds (Pro: Brown Noise, Soft Rain, Focus Wind, 10 Hz Alpha Waves) |
| **Calendar** | `⌘5` | Upcoming classes and meetings directly from Apple Calendar via native EventKit (Pro) |

### Global Shortcuts (All Customizable in Settings `⌘,`)
- `⌃⌥K` — Open Smart Command Palette / Search
- `⌃⌥B` — Toggle Hidden Bar (hide/reveal cluttered macOS menu bar icons)
- `⌘1` – `⌘5` — Jump directly to tabs while FocusNotch is open
- `⌘,` — Open Settings window

---

## Optional Permissions & Privacy

FocusNotch is engineered **100% local-first** with zero telemetry, zero analytics, and zero cloud accounts. Every macOS permission is strictly optional and only requested when you use the corresponding feature:

- **Automation (Apple Events):** Used locally to read active browser study tabs (Overleaf, Moodle, Docs, GitHub, PDFs) and control local media players (Spotify, Apple Music, browser media).
- **Apple Calendar (`EventKit`):** Used locally to display upcoming lectures/events in the Calendar tab.
- **Accessibility (optional):** Enhances Hidden Bar menu bar detection and custom global shortcuts.

Read the full outbound network inventory in [PRIVACY.md](./PRIVACY.md).

---

## Pro License Activation

- FocusNotch Free is free forever (no trial wall, no account required) and includes multi-monitor support, Hidden Bar, OCR Shot, Caffeine, Study Mode, Audio Controls, and Pomodoro.
- **FocusNotch Pro** is a one-time purchase at [focusnotch.dev/#pricing](https://focusnotch.dev/#pricing) (valid for **1 Mac** at a time, transferable anytime, includes all v3.x updates).
- To activate: open **Settings (`⌘,`) → Pro License**, paste your `FN-…` key, and click **Activate**.
- Once activated, your license is stored device-locally in your macOS Keychain and works offline. Moving to a new Mac? Click **Deactivate This Mac** in Settings to free up the activation slot immediately.

---

## Feedback & Bug Reports

- Send quick suggestions directly from [focusnotch.dev/#feedback](https://focusnotch.dev/#feedback).
- Or open a public issue right here in the **[Issues](https://github.com/ScheniD/focusnotch-docs/issues)** tab (include your macOS version, display setup, and steps to reproduce).

© 2026 D-Tech Solutions · [focusnotch.dev](https://focusnotch.dev)
