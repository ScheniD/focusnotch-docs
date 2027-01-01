# Security Policy

## Product & Manufacturer Information (EU CRA — Regulation (EU) 2024/2847)

- **Product:** FocusNotch (macOS Desktop Application, Bundle ID `com.dominik.focusnotch`) & `focusnotch.dev`
- **Manufacturer:** Dominik Schenitzki · D-Tech Solutions · Eiserne Hand 31 · 60318 Frankfurt am Main · Germany
- **CRA Risk Classification:** Default Category (Standard Product with Digital Elements — Conformity Assessment Module A)
- **CRA Transparency & SBOM Portal:** [https://focusnotch.dev/security](https://focusnotch.dev/security)
- **RFC 9116 `security.txt`:** [https://focusnotch.dev/.well-known/security.txt](https://focusnotch.dev/.well-known/security.txt)
- **OASIS CSAF 2.0 Provider Metadata:** [https://focusnotch.dev/.well-known/csaf/provider-metadata.json](https://focusnotch.dev/.well-known/csaf/provider-metadata.json)

---

## Supported Versions & Support Period (CRA Art. 13(8))

D-Tech Solutions commits to a **minimum 5-year security support period** for FocusNotch v3.x in accordance with Article 13(8) of Regulation (EU) 2024/2847. During this support period, security vulnerabilities affecting supported releases are assessed and remediated free of charge.

| Version Line | Security Support Status | Guaranteed Support Until | Notes |
| :--- | :--- | :--- | :--- |
| **3.0.x** (latest) | :white_check_mark: **Supported** | **2031-12-31** | Active security updates, CycloneDX 1.6 SBOMs, CSAF/VEX advisories |
| `< 3.0.0` | :x: **End of Life** | — | Pre-release / legacy builds; upgrade to latest `3.0.x` |

---

## Reporting a Vulnerability (Coordinated Vulnerability Disclosure — BSI TR-03183-3)

**Please do not report security vulnerabilities via public GitHub issues, social media, or public forums.**

Use one of the following private channels:

1. **PSIRT Email (Preferred):** `dominiksi@dtechsolutions.eu`  
   - Subject prefix: `[SECURITY][FocusNotch]`
   - OpenPGP encryption: see [https://focusnotch.dev/.well-known/security.txt](https://focusnotch.dev/.well-known/security.txt) (key setup via `/.well-known/pgp-key.asc`)
2. **GitHub Private Vulnerability Reporting:** Open a private Security Advisory on [`ScheniD/focusnotch-docs`](https://github.com/ScheniD/focusnotch-docs/security/advisories/new).

### What to Include in a Report
- Affected component and version (e.g., FocusNotch `3.0.3`, bundled dylib in `Contents/Frameworks/`, `mediaremote_daemon`, or `focusnotch.dev/api/feedback`)
- macOS version and hardware architecture (e.g., macOS 15 / Apple Silicon)
- Step-by-step reproduction instructions or minimal proof of concept
- Perceived security impact (e.g., local privilege escalation, SSRF, injection, license bypass, XSS)

---

## Response & Disclosure SLAs

| Milestone | Target SLA |
| :--- | :--- |
| **Acknowledgement of receipt** | Within **48 hours** (2 business days) |
| **Initial triage & severity assessment (CVSS v4.0 / v3.1)** | Within **5 business days** |
| **Regulatory check (CRA Art. 14 — actively exploited / severe incident)** | **< 24 hours** early warning to ENISA SRP / BSI CSIRT |
| **Remediation target — Critical / High** | **7–14 days** |
| **Remediation target — Medium / Low** | **30–90 days** (next scheduled maintenance release) |
| **Coordinated public disclosure** | Standard **90 days** from report (or earlier once fix is published, extendable upon mutual agreement) |

When a security update is published, D-Tech Solutions distributes:
1. A Developer ID–signed and Apple-notarized DMG release with **SHA-256 and SHA-512** checksums
2. An updated **BSI TR-03183-2 v2.1.0 CycloneDX 1.6 SBOM** attached to the GitHub Release
3. An **OASIS CSAF 2.0** security advisory or **VEX** statement at `https://focusnotch.dev/csaf/v2/white/`
4. An update to `https://focusnotch.dev/releases/latest.json` (triggering the in-app update notification) and `ScheniD/homebrew-tap`

---

## Scope & Safe Harbor

### In Scope
- FocusNotch macOS application (`FocusNotch.app`, `Contents/Helpers/mediaremote_daemon`, bundled libraries in `Contents/Frameworks/`)
- Release distribution pipeline & artifacts (DMG, Homebrew Cask, CycloneDX SBOMs, `latest.json`)
- Official website `https://focusnotch.dev` and serverless API `https://focusnotch.dev/api/feedback`

### Out of Scope
- Third-party payment & license backend infrastructure operated by Polar.sh (`api.polar.sh`, `buy.polar.sh`) — please report directly to Polar.sh
- Third-party media providers (`youtube.com`, `itunes.apple.com`) and Apple macOS OS-level vulnerabilities
- Denial-of-service / volumetric load testing against `focusnotch.dev` or Web3Forms

### Safe Harbor
D-Tech Solutions welcomes good-faith security research. If you follow this policy, avoid accessing or modifying other users' data, and give us a reasonable window to remediate before public disclosure, we will not pursue legal action against you for your research.
