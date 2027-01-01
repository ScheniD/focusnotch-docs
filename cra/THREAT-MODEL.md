# Cybersecurity Threat Model (STRIDE) — FocusNotch

**Normative Reference:** EU Cyber Resilience Act (Regulation (EU) 2024/2847 — Art. 13(2), Annex I Part I) & **BSI TR-03183-1**  
**Product:** FocusNotch v3.0.x (macOS 14+ Apple Silicon, `com.dominik.focusnotch`) & `focusnotch.dev`  
**Manufacturer:** Dominik Schenitzki · D-Tech Solutions · Frankfurt am Main, Germany  
**Review Cycle:** Per major/minor release or architectural change (at least annually)  
**Document Version:** 1.0 (2027-01-01)

---

## 1. System Context & Data Flow Diagram (DFD)

FocusNotch is a **local-first** native macOS utility (`NSApplication.ActivationPolicy.accessory`, Hardened Runtime, Developer ID signed & Apple notarized). It intentionally avoids user accounts, cloud sync, and analytics SDKs.

```mermaid
flowchart TB
    subgraph TB1["Trust Boundary 1: macOS User Session (Local UID, Hardened Runtime)"]
        User(("macOS User"))
        App["FocusNotch.app\n(SwiftUI / AppKit / CoreAudio / Vision OCR)"]
        Helper["Contents/Helpers/mediaremote_daemon\n(PrivateFramework MediaRemote Bridge)"]
        Keychain[("macOS Keychain\nThisDeviceOnly\n(Pro License Record)")]
        JSONStore[("study_fallback.json\nchmod 0600 in 0700 dir")]
        Prefs[("UserDefaults &\nLaunchAgent plist")]
        KDB[("macOS knowledgeC.db\nRead-Only, Opt-In + FDA")]
        Browser["Local Browsers & Players\n(Safari, Chrome, Spotify, Music)\nApple Events / AXUIElement"]
        PG[("Optional Local PostgreSQL\nLoopback Only: 127.0.0.1 / Unix Socket")]
        Dylibs["Contents/Frameworks/*.dylib\n(libpq 19.0, openssl@4 4.1.1, krb5 1.22.5)"]
    end

    subgraph TB2["Trust Boundary 2: Public Internet (Ephemeral Cookie-less HTTPS)"]
        Polar["api.polar.sh\n(Pro License Activate/Validate/Deactivate)"]
        MediaCDN["YouTube / iTunes / Spotify CDNs\n(Allowlisted HTTPS Artwork & Duration)"]
        WebSite["focusnotch.dev (Vercel)\nStatic Site + /releases/latest.json +\n/.well-known/security.txt + CSAF"]
        FeedbackAPI["focusnotch.dev/api/feedback\n(Vercel Function -> Web3Forms)"]
        GHReleases["github.com/ScheniD/focusnotch-docs\n(Notarized DMG + CycloneDX 1.6 SBOM)"]
    end

    User --> App
    App <-->|"stdin/stdout JSON pipe"| Helper
    App <-->|"SecItem API"| Keychain
    App <-->|"Atomic File I/O"| JSONStore
    App <--> Prefs
    App -->|"SQLITE_OPEN_READONLY"| KDB
    App <-->|"Serial AppleScript + AX"| Browser
    App -->|"CLibPQ (PQexecParams)"| Dylibs
    Dylibs <-->|"Loopback Only"| PG

    App <-->|"HTTPS (ephemeral URLSession)"| Polar
    App -->|"HTTPS (SSRF + Host Allowlist)"| MediaCDN
    App -->|"HTTPS GET (opt-out update check)"| WebSite
    User -->|"Browser / DMG / Homebrew"| WebSite
    User -->|"Feedback Form"| FeedbackAPI
    User -->|"Signed DMG Download"| GHReleases
```

---

## 2. Critical Assets to Protect

| Asset ID | Asset | Security Objective | Storage / Transit |
| :--- | :--- | :--- | :--- |
| **A1** | Pro License Key & Activation ID | Confidentiality, Integrity | macOS Keychain (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`); HTTPS to `api.polar.sh` |
| **A2** | User Study Logs & App Activity | Confidentiality, Integrity | `~/Library/Application Support/FocusNotch/study_fallback.json` (`0600`) or local loopback PostgreSQL |
| **A3** | Local Code Execution / macOS TCC Privileges | Integrity, Privilege Isolation | Hardened Runtime + Library Validation; minimal Entitlements (`apple-events`, `calendars`) |
| **A4** | Software Supply Chain & Distribution Integrity | Integrity, Authenticity | Developer ID signing (`74T82RW9AF`), Apple Notarization, SHA-512 manifests, CycloneDX 1.6 SBOM |
| **A5** | Website & Update Discovery (`focusnotch.dev`) | Integrity, Availability | Vercel HTTPS + HSTS Preload + CSP + `/releases/latest.json` + RFC 9116 `security.txt` |

---

## 3. STRIDE Threat & Mitigation Matrix (Traceability: Threat → Control)

| ID | STRIDE | Threat Scenario | Target | Existing Technical Mitigation (Code Evidence) | Residual Risk | Status / Follow-up |
| :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **T1** | **T / E** | **AppleScript Command Injection** via maliciously named foreground app (`appName`) interpolated into `NSAppleScript` | A3 | Backslash, double-quote, CR, and LF strictly escaped in `StudyAndScreenTimeManager.swift`; all scripts serialized through `AppleScriptBridge` off-main-thread with 2s timeout. | Low | Mitigated & covered by code review |
| **T2** | **S / I** | **SSRF or HTTP Downgrade** via spoofed browser URL / YouTube watch link / AX artwork image URL | A2, A3 | `NowPlayingAndAudioManager.isValidHTTPSMediaURL` enforces HTTPS and blocks loopback, RFC1918, CGNAT (`100.64/10`), link-local, IPv6 ULA & IPv4-mapped addresses; `isTrustedArtworkHost` pins CDN allowlist; `isValidYouTubeVideoID` restricts IDs to `[A-Za-z0-9_-]{8,16}`; max payload caps (`2.5 MB` HTML, `5 MB` image). Verified by `--self-test`. | Low | Mitigated & unit-tested |
| **T3** | **I / T** | **Remote Database Exfiltration / Hijack** via manipulated `FOCUSNOTCH_PG_URL` or `UserDefaults` or inherited `PGHOST` env vars | A2, A3 | `StudyAndScreenTimeManager.isLocalLoopbackPostgresURL` allows only `localhost`, `127.0.0.1`, `::1`, or local Unix sockets (verified in `--self-test`); all SQL queries use parameterized `PQexecParams` in `PostgresStore.swift`; Phase 2 hardens against `PGHOST`/`PGSERVICE` env-var overrides. | Low | Mitigated + hardened |
| **T4** | **E / T** | **Supply-Chain Compromise in Bundled C Libraries** (`libpq 19.0`, `openssl@4 4.1.1`, `krb5 1.22.5` in `Contents/Frameworks/`) | A3, A4 | Hardened Runtime + Library Validation prevents unsigned dylib injection; automated **BSI TR-03183-2 v2.1.0 CycloneDX 1.6 SBOM** with **SHA-512** + weekly automated **Grype/Trivy CVE monitoring** (`security-monitor.yml`) + OASIS CSAF 2.0 VEX triage (`dtech-fn-2027-0002.json`); v3.0.4 remediated all Critical/High v3.0.3 CVEs. | Low (controlled via weekly monitor) | Controlled via continuous SBOM + CVE monitor |
| **T5** | **T / S** | **Tampered Installer DMG / Update Spoofing** (MITM or compromised release host) | A4, A5 | Developer ID signature (`--options runtime --timestamp`) + Apple Notarization + Stapling; SHA-256 pinned in Homebrew Cask + SHA-512 manifest published per release; Option A `UpdateChecker` uses strict HTTPS-only `focusnotch.dev` host check, never auto-executes binaries, and surfaces SHA-512 checksum for verification. | Low | Mitigated |
| **T6** | **I** | **Local Multi-User Disclosure of Study Data or License Key** | A1, A2 | License stored in Keychain with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` (never synced to iCloud); `study_fallback.json` created atomically with `0600` POSIX mode inside `0700` directory; `knowledgeC.db` read-only and strictly opt-in. | Low | Mitigated |
| **T7** | **D** | **Local Memory Exhaustion via `mediaremote_daemon` Stdout Pipe** | A3 | Signed helper bundled inside `Contents/Helpers/mediaremote_daemon` (Release builds refuse external script fallback); Phase 2 adds a 10 MB upper bound on `MediaRemoteBridge.lineBuffer`. | Very Low | Mitigated |
| **T8** | **I / T** | **Website XSS, Clickjacking, or Feedback Endpoint Abuse (`focusnotch.dev`)** | A5 | `website/vercel.json` sets strict CSP (`script-src 'self'`), `HSTS` preload, `X-Frame-Options: DENY`, `CORP`/`COOP`, `Permissions-Policy`; `website/main.js` uses 0× `innerHTML`; `website/api/feedback.mjs` enforces Origin allowlist, 4 KB body cap, IP rate-limiting (5 req / 10 min), honeypot, and control-char stripping. | Low | Mitigated |
| **T9** | **R** | **Undetected Exploitation / Missed CRA 24h Reporting Window** | A4, A5 | Phase 0 establishes RFC 9116 `security.txt`, `SECURITY.md`, CSAF 2.0 VEX directory, and the operational 24h ENISA SRP Playbook (`docs/cra/ENISA-SRP-24h-Playbook.md`). | Low | Mitigated (requires quarterly `security.txt` check — automated in CI) |

---

## 4. Known Accepted Architectural Trade-Offs (Documented per CRA Annex I)

1. **No macOS App Sandbox:** FocusNotch requires non-sandboxed macOS APIs (`AXUIElement` for fullscreen & media progress, `CGEventSource` for idle detection, `/usr/sbin/screencapture` for Vision OCR, `LaunchAgents` for login autostart, and optional `libpq`). Compensating controls: Apple Hardened Runtime with default Library Validation (zero insecure entitlement exceptions), minimal entitlements, strict input validation, and Apple Notarization.
2. **PrivateFramework Helper (`MediaRemote.framework`):** Isolated inside a dedicated minimal signed child process (`Contents/Helpers/mediaremote_daemon`) communicating exclusively via line-delimited JSON over `stdin`/`stdout`. If Apple alters the private API in a future macOS release, failure is contained to the helper without crashing the main application.
3. **Optional Outbound Media Metadata Requests:** Strictly cookie-less/cache-less ephemeral HTTPS sessions (`URLSessionConfiguration.ephemeral`), zero tracking headers, documented transparently in `PRIVACY.md` and `focusnotch.dev/security`.
