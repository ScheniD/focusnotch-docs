# Changelog

Notable releases of **FocusNotch** for macOS (Apple Silicon, macOS 14+).

## [3.0.5] — 2027-01-02

### Added
- **Pomodoro Completion Chimes:** Built-in, subtle synthesized stereo PCM chimes when a Focus session completes (`F4 → A4 → C5`) and when a Break ends (`C5 → G4 → E5`), generated 100% locally with zero external audio assets.

## [3.0.4] - 2027-01-01

### Security & EU CRA / BSI TR-03183 Compliance
- **Bundled Native Library Security Upgrade:** Upgraded transitive C libraries in `Contents/Frameworks/` to `libpq 19.0`, `openssl@4 4.1.1`, and `krb5 1.22.5` (eliminating all Critical CVEs flagged in v3.0.3; remaining 3 upstream CPE matches triaged via OASIS CSAF 2.0 VEX `DTECH-FN-2027-0002`).
- **BSI TR-03183-2 v2.1.0 SBOM:** Automated CycloneDX 1.6 JSON SBOM (`10.0 / 10.0` via `sbomqs --bsi-v21`) + `SHA512SUMS.txt` attached to every release.
- **In-App CRA Update Checker & Support Card:** Privacy-preserving, cookie-less HTTPS update check (`focusnotch.dev/releases/latest.json`, opt-out in Settings) plus visible 5-year security support commitment (`until 2031-12-31`).
- **Runtime Hardening:** Added 10 MB cap on `MediaRemoteBridge` stdout buffer and blocked `libpq` `service`/`passfile` override parameters.
- **BSI TR-03183-3 CVD & Transparency:** Published OpenPGP-signed `/.well-known/security.txt`, OASIS CSAF 2.0 VEX directory, `SECURITY.md`, STRIDE Threat Model, and `https://focusnotch.dev/security`.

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
