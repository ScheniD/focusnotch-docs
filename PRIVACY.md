# Privacy & Security Architecture

FocusNotch is built to stay **100% local on your Mac**. There are no user accounts, no cloud sync, no analytics SDKs, no crash telemetry, and no third-party ad trackers.

## What Stays 100% Local (Never Uploaded)
- Study Mode timers, active app breakdowns, browser study-tab labels, streaks, and 7-day charts
- Stored in `~/Library/Application Support/FocusNotch/study_fallback.json` with strict `0600` owner-only POSIX permissions (directory `0700`)
- Optional PostgreSQL storage is strictly restricted to loopback / local Unix sockets (`localhost`, `127.0.0.1`, `::1`); remote database URLs and `service`/`passfile` overrides are rejected automatically
- Pomodoro sessions, stopwatch state, procedural ambient Focus Sounds (`AVAudioEngine`), On-Device Vision OCR text, Hidden Bar state, and Apple Calendar events

## Complete Inventory of Outbound Network Requests
All optional outbound requests use a **cookie-less, cache-less ephemeral HTTPS session** (`URLSessionConfiguration.ephemeral`):

| Destination | When it runs | Data sent | Purpose |
| :--- | :--- | :--- | :--- |
| `https://api.polar.sh/v1/customer-portal/license-keys/*` | Only when activating, deactivating, or during a silent 7-day offline-safe check of a Pro key | License key, public `organization_id`, Mac label | Pro license activation & refund revocation check (never locks out when offline) |
| `https://focusnotch.dev/releases/latest.json` | Optional daily check (can be disabled in Settings → Pro License / Security & Updates) | Standard `FocusNotch/<ver>` User-Agent only (no identifiers) | Privacy-friendly security & feature update notification with SHA-512 verification (CRA Annex I) |
| `https://i.ytimg.com`, `https://www.youtube.com/watch?v=<id>`, `https://www.youtube.com/oembed`, `https://www.youtube.com/results` | Only when YouTube / YouTube Music plays in your browser or Safari Web App | Validated video ID or public track title lookup (cookie-less) | Display video thumbnail, title, and duration in the Audio tab |
| `https://itunes.apple.com/search`, `*.mzstatic.com`, `i.scdn.co`, `*.spotifycdn.com`, `lh3.googleusercontent.com` | Only when displaying album cover art for Spotify / local / browser players without embedded local artwork | Public track/cover URL lookup (SSRF-filtered & host-allowlisted) | Display album cover art in the Audio tab |

## License Keychain Storage
Activated Pro licenses are stored in the local macOS Keychain using `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` (never synced via iCloud Keychain).

## EU Cyber Resilience Act (CRA) & Security Compliance
- **CRA & Security Transparency Portal:** [focusnotch.dev/security](https://focusnotch.dev/security)
- **Vulnerability Disclosure Policy:** [SECURITY.md](./SECURITY.md) & [`/.well-known/security.txt`](https://focusnotch.dev/.well-known/security.txt)
- **CycloneDX 1.6 SBOMs (BSI TR-03183-2 v2.1.0):** Attached to every [GitHub Release](https://github.com/ScheniD/focusnotch-docs/releases)
- **Threat Model & CRA Technical File Blueprint:** [`cra/`](./cra/)

## Contact (Art. 13 GDPR & CRA Manufacturer)
Dominik Schenitzki · D-Tech Solutions · Eiserne Hand 31 · 60318 Frankfurt am Main · Germany  
Email: `dominiksi@dtechsolutions.eu` · Web: [focusnotch.dev](https://focusnotch.dev)
