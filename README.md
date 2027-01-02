# FocusNotch Documentation & Releases

**Your MacBook notch. Finally useful.**  
Website: **[focusnotch.dev](https://focusnotch.dev)** · Support: `dominiksi@dtechsolutions.eu`

FocusNotch is a native SwiftUI/AppKit macOS app that turns the MacBook notch (and the top-center edge of external displays) into a compact hub for **Study Tracking**, **Audio Controls**, **Pomodoro + Focus Sounds**, **Apple Calendar**, and **Hidden Bar** menu bar cleanup.

> This public repository hosts user documentation, changelog, privacy details, bug reports, and signed release downloads. The FocusNotch app source code is closed-source and maintained by D-Tech Solutions.

## Requirements

- **macOS 14.0 (Sonoma)** or newer
- **Apple Silicon** (M1, M2, M3, M4)
- **Storage:** Works out of the box with local storage in `~/Library/Application Support/FocusNotch/` (`0600` permissions), plus optional local loopback PostgreSQL (`postgresql://localhost/focusnotch`).

## Installation

### Option 1: Homebrew (Apple Silicon)
```zsh
brew install --cask schenid/tap/focusnotch
```

### Option 2: Direct DMG Download
1. Download the signed and Apple-notarized `FocusNotch-3.0.4-AppleSilicon.dmg` (plus its CycloneDX 1.6 SBOM and `SHA512SUMS.txt`) from [focusnotch.dev](https://focusnotch.dev) or the [Releases](https://github.com/ScheniD/focusnotch-docs/releases) tab.
2. Open the DMG and drag **FocusNotch** into **Applications**.
3. Launch **FocusNotch**. On first start, a short welcome guide walks through the hover trigger, shortcuts, and optional macOS permissions.

## Core Tabs & Shortcuts

| Tab | Shortcut | What it does |
| :--- | :---: | :--- |
| **Home** | `⌘1` | Quick overview of Study Mode, Media, Pomodoro, Caffeine, On-Device Vision OCR Shot, Hidden Bar, and system stats |
| **Study** | `⌘2` | Study Mode timer, daily goal ring, focus score, streak, per-app donut breakdown (Pro), and 7-day history (Pro) |
| **Audio** | `⌘3` | Cover artwork or video thumbnail, seekbar, play/pause/skip, and native CoreAudio volume for Spotify, YouTube / browsers, and Apple Music |
| **Pomodoro** | `⌘4` | 25/5, 50/10, and 90/20 presets, stopwatch, auto-Study-Mode sync, and offline ambient Focus Sounds (Pro: Brown Noise, Soft Rain, Focus Wind, 10 Hz Alpha Waves) |
| **Calendar** | `⌘5` | Upcoming classes and meetings from Apple Calendar via native EventKit (Pro) |

### Default Global Shortcuts (Customizable in Settings `⌘,`)
- `⌃⌥K`: Open Command Palette / Search
- `⌃⌥B`: Toggle Hidden Bar (hide/reveal menu bar icons)
- `⌘1` – `⌘5`: Switch tabs while FocusNotch is open
- `⌘,`: Open Settings

## Permissions & Privacy

FocusNotch keeps your data local on your Mac, with no user accounts, no cloud sync, and no app telemetry. Every macOS permission is optional and only requested when you turn on the matching feature:

- **Automation (Apple Events):** Used locally to detect study tabs in your browser (Overleaf, Moodle, Docs, GitHub, PDFs) and control local media players (Spotify, Apple Music, browser media).
- **Apple Calendar (`EventKit`):** Used locally to show upcoming events in the Calendar tab.
- **Accessibility (optional):** Used for Hidden Bar menu bar detection and custom global shortcuts.

See the full outbound network list in [PRIVACY.md](./PRIVACY.md).

## EU Cyber Resilience Act (CRA) & BSI TR-03183 Transparency

FocusNotch is a live public **EU CRA (Regulation (EU) 2024/2847) & BSI TR-03183** reference showcase by D-Tech Solutions (Default Category · Conformity Assessment Module A · Support guaranteed until at least **2031-12-31**):

- **Security Portal:** [focusnotch.dev/security](https://focusnotch.dev/security)
- **Vulnerability Disclosure (BSI TR-03183-3):** [SECURITY.md](./SECURITY.md) · [`/.well-known/security.txt`](https://focusnotch.dev/.well-known/security.txt) · [OASIS CSAF 2.0 / VEX](./cra/csaf/README.md)
- **SBOMs (BSI TR-03183-2 v2.1.0, CycloneDX 1.6 + SHA-512):** Attached to every [GitHub Release](https://github.com/ScheniD/focusnotch-docs/releases)
- **Threat Model & Technical File (BSI TR-03183-1 / CRA Annex VII):** [STRIDE Threat Model](./cra/THREAT-MODEL.md) · [CRA Technical File Blueprint](./cra/TECHNICAL-FILE.md) · [24h ENISA SRP Playbook](./cra/ENISA-SRP-24h-Playbook.md)
- **B2B Executive Summary & Reusable Starter Template:** [Executive Summary (DE)](./cra/EXECUTIVE-SUMMARY-CRA-SHOWCASE.md) · [ScheniD/cra-bsi-tr03183-starter](https://github.com/ScheniD/cra-bsi-tr03183-starter)

## Pro License Activation

- FocusNotch Free is free forever (no trial wall, no account required) and includes multi-monitor support, Hidden Bar, OCR Shot, Caffeine, Study Mode, Audio Controls, and Pomodoro.
- **FocusNotch Pro** is a one-time purchase at [focusnotch.dev/#pricing](https://focusnotch.dev/#pricing) (valid for **1 Mac** at a time, transferable anytime, includes all v3.x updates).
- To activate: open **Settings (`⌘,`) → Pro License**, paste your `FN-…` key, and click **Activate**.
- Once activated, the key is stored locally in your macOS Keychain and works offline. Moving to a new Mac? Click **Deactivate This Mac** in Settings to free up the license right away.

## Feedback & Bug Reports

- Send quick ideas from [focusnotch.dev/#feedback](https://focusnotch.dev/#feedback).
- Or open an issue in the **[Issues](https://github.com/ScheniD/focusnotch-docs/issues)** tab (include your macOS version, display setup, and steps to reproduce).

## License

- **Repository Documentation & Compliance Artifacts (`focusnotch-docs`):** All Markdown documentation, CycloneDX SBOM examples, CSAF/VEX advisories, and compliance templates in this repository are licensed under the [MIT License](./LICENSE).
- **FocusNotch macOS Application Binary (`FocusNotch.app` / `.dmg`):** Proprietary Freemium software © 2026–2027 D-Tech Solutions (not open-source; distributed as signed & Apple-notarized binaries via [focusnotch.dev](https://focusnotch.dev) and GitHub Releases).

© 2026–2027 D-Tech Solutions · [focusnotch.dev](https://focusnotch.dev)
