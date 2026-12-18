# Changelog

Notable releases of **FocusNotch** for macOS (Apple Silicon, macOS 14+).

## [3.0.0] - Initial Public Release
### Added
- **5-Tab Notch UI:** Home (`⌘1`), Study (`⌘2`), Audio (`⌘3`), Pomodoro (`⌘4`), and Apple Calendar (`⌘5`) with spring transitions.
- **Study Tracking:** Live Study Mode timer with idle/sleep detection, focus score, streak, per-app donut chart (Pro), 7-day history (Pro), and optional browser study-tab detection (Pro).
- **Audio Controls:** Album artwork / YouTube thumbnails, live seekbar, play/pause/skip, and native CoreAudio system volume for Spotify, YouTube/browsers, and Apple Music.
- **Pomodoro & Focus Sounds:** 25/5, 50/10, and 90/20 presets, stopwatch, automatic Study Mode sync, and offline `AVAudioEngine` ambient sounds (Brown Noise, Soft Rain, Focus Wind, 10 Hz Alpha Waves).
- **Hidden Bar (Multi-Monitor):** Hide menu bar icons across both MacBook notch displays and external monitors (`⌃⌥B` or chevron toggle, no hover gap).
- **Customizable Shortcuts:** Rebind global shortcuts directly in Settings (`⌘,`) → Shortcuts & Gestures.
- **Local-First Security & Pro Licensing:** Strict 1-Mac device-bound Keychain activation (transferable anytime in Settings), loopback-only PostgreSQL guard, `0600` local storage permissions, and cookie-less ephemeral HTTPS requests.
