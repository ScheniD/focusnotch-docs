# Changelog

Notable releases of **FocusNotch** for macOS (Apple Silicon, macOS 14+).

## [3.0.2] - 2026-12-23
### Fixed
- **Hidden Bar (macOS 26/27 MenuBarAgent):** Switched collapsed hiding on MacBook displays to a single permanent `494 pt` anchor spacer (and compact `494 pt`-only blocks on 16-inch / external displays, with classic `10,000 pt` on macOS 14/15). Eliminates macOS 27 `MenuBarAgent` item throttling so 100% of icons left of `<` stay hidden and macOS 27's `«` overflow chevron no longer appears while collapsed.

## [3.0.1] - 2026-12-23
### Fixed
- **Hidden Bar (Multi-Monitor & macOS 27):** Replaced the binary spacer chain with a compact hybrid chain (`494 pt` blocks + `15 × 18 pt` tiles) accounting for macOS menu bar item padding so icons stay completely hidden across MacBook notch, 1080p external, and ultrawide displays without MenuBarAgent throttling or peeking icons.
- **Hidden Bar Hover Stability:** Added smooth hover-reveal/collapse debouncing (`80 ms` open / `180 ms` close), suppressed accidental hover reopen right after clicking the toggle to collapse, and ensured pending settle timers cancel cleanly on rapid state toggles or disable.
- **Settings Version Display:** Settings sidebar now reads the active bundle version dynamically (`3.0.1`).

## [3.0.0] - Initial Public Release
### Added
- **5-Tab Notch UI:** Home (`⌘1`), Study (`⌘2`), Audio (`⌘3`), Pomodoro (`⌘4`), and Apple Calendar (`⌘5`) with spring transitions.
- **Study Tracking:** Live Study Mode timer with idle/sleep detection, focus score, streak, per-app donut chart (Pro), 7-day history (Pro), and optional browser study-tab detection (Pro).
- **Audio Controls:** Album artwork / YouTube thumbnails, live seekbar, play/pause/skip, and native CoreAudio system volume for Spotify, YouTube/browsers, and Apple Music.
- **Pomodoro & Focus Sounds:** 25/5, 50/10, and 90/20 presets, stopwatch, automatic Study Mode sync, and offline `AVAudioEngine` ambient sounds (Brown Noise, Soft Rain, Focus Wind, 10 Hz Alpha Waves).
- **Hidden Bar (Multi-Monitor):** Hide menu bar icons across both MacBook notch displays and external monitors (`⌃⌥B` or chevron toggle, no hover gap).
- **Customizable Shortcuts:** Rebind global shortcuts directly in Settings (`⌘,`) → Shortcuts & Gestures.
- **Local-First Security & Pro Licensing:** Strict 1-Mac device-bound Keychain activation (transferable anytime in Settings), loopback-only PostgreSQL guard, `0600` local storage permissions, and cookie-less ephemeral HTTPS requests.
