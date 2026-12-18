# Privacy & Security Architecture

FocusNotch is built to stay **100% local on your Mac**. There are no user accounts, no cloud sync, no analytics SDKs, no crash telemetry, and no third-party ad trackers.

## What Stays 100% Local (Never Uploaded)
- Study Mode timers, active app breakdowns, browser study-tab labels, streaks, and 7-day charts
- Stored in `~/Library/Application Support/FocusNotch/study_fallback.json` with strict `0600` owner-only POSIX permissions (directory `0700`)
- Optional PostgreSQL storage is strictly restricted to loopback / local Unix sockets (`localhost`, `127.0.0.1`, `::1`); remote database URLs are rejected automatically
- Pomodoro sessions, stopwatch state, procedural ambient Focus Sounds (`AVAudioEngine`), On-Device Vision OCR text, Hidden Bar state, and Apple Calendar events

## Complete Inventory of Outbound Network Requests
All optional outbound requests use a **cookie-less, cache-less ephemeral HTTPS session** (`URLSessionConfiguration.ephemeral`):

| Destination | When it runs | Data sent | Purpose |
| :--- | :--- | :--- | :--- |
| `https://api.polar.sh/v1/customer-portal/license-keys/*` | Only when activating, deactivating, or during a silent 7-day offline-safe check of a Pro key | License key, public `organization_id`, Mac label | Pro license activation & refund revocation check (never locks out when offline) |
| `https://i.ytimg.com` / `https://www.youtube.com/watch?v=<id>` | Only when YouTube plays in your browser | Validated 11-char video ID only | Display video thumbnail & duration in the Audio tab |
| `https://itunes.apple.com/search`, `*.mzstatic.com`, `i.scdn.co` | Only when displaying album cover art for Spotify / local players | Public track/cover URL lookup | Display album cover art in the Audio tab |

## License Keychain Storage
Activated Pro licenses are stored in the local macOS Keychain using `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` (never synced via iCloud Keychain).

## Contact (Art. 13 GDPR)
Dominik Schenitzki · D-Tech Solutions · Eiserne Hand 31 · 60318 Frankfurt am Main · Germany  
Email: `dominiksi@dtechsolutions.eu` · Web: [focusnotch.dev](https://focusnotch.dev)
