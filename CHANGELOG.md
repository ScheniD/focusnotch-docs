# Changelog

All notable releases of **FocusNotch** for macOS (Apple Silicon, macOS 14+).

## [3.0.0] — Initial Public Release
### Added
- **5-Tab Core Notch Architecture:** Home (`⌘1`), Study (`⌘2`), Audio (`⌘3`), Pomodoro (`⌘4`), and Apple Calendar (`⌘5`) with spring transitions and trackpad haptics.
- **Intentional Study Tracking:** Live Study Mode timer with idle/sleep detection, focus score, multi-day streak, per-app donut chart (Pro), 7-day history (Pro), and optional browser study-tab recognition (Pro).
- **Audio Controls:** Seamless album artwork / YouTube thumbnails, live seekbar, play/pause/skip, and native CoreAudio system volume across Spotify, YouTube/browsers, and Apple Music.
- **Pomodoro & Procedural Focus Sounds:** 25/5, 50/10, and 90/20 presets, independent stopwatch, automatic Study Mode sync, and offline `AVAudioEngine` ambient synth (Brown Noise, Soft Rain, Focus Wind, 10 Hz Alpha Waves).
- **Hidden Bar (Multi-Monitor Ready):** Hide cluttered menu bar icons cleanly across both MacBook notch displays and external monitors (`⌃⌥B` or chevron toggle, zero hover gap).
- **Customizable Shortcuts & Bilingual UI:** Live English (default) / German switching in Settings (`⌘,`) and customizable keybinds.
- **Local-First Security & Pro Licensing:** Strict 1-Mac device-bound Keychain activation (transferable anytime via Settings), loopback-only PostgreSQL guard, `0600` local storage permissions, and cookie-less ephemeral HTTPS requests.
