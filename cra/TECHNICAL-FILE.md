# CRA Technical Documentation (Annex VII Blueprint) — FocusNotch

**Regulation:** Regulation (EU) 2024/2847 (EU Cyber Resilience Act — CRA)  
**Supporting Technical Guidelines:** BSI TR-03183-1, BSI TR-03183-2 (v2.1.0), BSI TR-03183-3  
**Manufacturer:** Dominik Schenitzki · D-Tech Solutions · Eiserne Hand 31 · 60318 Frankfurt am Main · Germany  
**Product:** FocusNotch (macOS Desktop Application, Bundle ID `com.dominik.focusnotch`)  
**Product Version Covered:** v3.0.x (Current Release: `v3.0.4`, Build `404`, macOS 14.0+ Apple Silicon `arm64`)  
**Retention Period:** Minimum **10 years** from placing on the market (Art. 13(13) CRA)  
**Status:** Living Technical File — Readiness Baseline (Art. 14 active since 2026-09-11; full conformity mandatory 2027-12-11)

---

## 1. General Description of the Product (CRA Annex VII, Section 1)

- **Product Name & Identifiers:** FocusNotch (`com.dominik.focusnotch`), PURL `pkg:github/ScheniD/focusnotch-docs@3.0.4`, CPE `cpe:2.3:a:dtechsolutions:focusnotch:3.0.4:*:*:*:*:macos:*:*`.
- **Intended Purpose:** Native macOS menu-bar/notch productivity hub providing 100% local study time tracking, media playback controls (Spotify, Apple Music, browser media), Pomodoro timer with procedural offline `AVAudioEngine` focus sounds, Apple Calendar agenda (`EventKit`), on-device Apple Vision OCR screenshots, Caffeine keep-awake, and Hidden Bar menu bar management.
- **Commercial Model:** Freemium commercial software distributed in the EU market via `https://focusnotch.dev`, GitHub Releases (`ScheniD/focusnotch-docs`), and Homebrew Cask (`schenid/tap/focusnotch`). Pro upgrade (€9.99 one-time) processed via Polar.sh (Merchant of Record).
- **CRA Risk Classification:** **Default Category** (Product with Digital Elements not listed in Annex III Important Products Class I/II or Annex IV Critical Products).
- **Conformity Assessment Procedure:** **Module A — Internal Control** (Art. 32(1) & Annex VIII Part I; manufacturer self-assessment, no Notified Body required).
- **User Information & Instructions (Annex II):** Provided via [focusnotch.dev](https://focusnotch.dev), [focusnotch.dev/security](https://focusnotch.dev/security), `ScheniD/focusnotch-docs` (`README.md`, `PRIVACY.md`, `SECURITY.md`), and inside **Settings (`⌘,`) → Pro License / Security & Support**.

---

## 2. Design, Architecture & Development Lifecycle (CRA Annex VII, Section 2)

- **Architecture:** Single native Swift 5.9 / SwiftUI / AppKit executable (`Contents/MacOS/FocusNotch`), one isolated signed helper (`Contents/Helpers/mediaremote_daemon`), and 8 transitive Mach-O C shared libraries (`libpq 19.0`, `openssl@4 4.1.1`, `krb5 1.22.5`) bundled in `Contents/Frameworks/` with rewritten `@executable_path/../Frameworks/` install names.
- **Build & Code Integrity Pipeline:**
  - Single-source versioning via `VERSION` (`build_app.sh` + `build_dmg.sh`).
  - Developer ID Application code signing (`74T82RW9AF`) with Apple Hardened Runtime (`--options runtime --timestamp`) and strict Library Validation.
  - Apple Notarization (`xcrun notarytool`) and ticket stapling (`xcrun stapler`) for every public DMG.
  - Automated GitHub Actions CI (`ci.yml`), Release SBOM & Attestation (`release.yml`), and weekly CVE & `security.txt` monitoring (`security-monitor.yml`).
- **Source Code Visibility:** Proprietary closed-source repository (`ScheniD/FocusNotch`); public compliance evidence, SBOMs, advisories, and release binaries published to `ScheniD/focusnotch-docs` and `focusnotch.dev`.

---

## 3. Cybersecurity Risk Assessment & Annex I Mapping (CRA Annex VII, Section 3)

The complete threat analysis, Data Flow Diagram (DFD), trust boundaries, and threat-to-control traceability are maintained in **[THREAT-MODEL.md](./THREAT-MODEL.md)**.

### Mapping Against CRA Annex I, Part I (Essential Cybersecurity Properties)

| Annex I Part I Clause | Requirement | FocusNotch Implementation & Evidence |
| :--- | :--- | :--- |
| **(1)** Appropriate level of cybersecurity | Risk-proportionate design without known exploitable vulnerabilities at release | Built-in security self-tests (`--self-test`), Hardened Runtime, automated Grype/Trivy SBOM CVE scanning prior to release |
| **(2)(a)** Secure by default configuration | Minimal privileges & no unnecessary exposure out of the box | Zero cloud accounts/telemetry; all macOS TCC permissions opt-in; `knowledgeC.db` requires explicit confirmation; `0600` local file permissions |
| **(2)(b)** Protection from unauthorized access | Authentication / access control where applicable | Pro license stored device-locally in macOS Keychain (`ThisDeviceOnly`, no iCloud sync); Polar.sh key validation via cookie-less HTTPS |
| **(2)(c)** Secure updates & vulnerability mitigation | Mechanisms to deliver security updates & inform users | Developer ID signed & Apple notarized DMGs + SHA-512 checksums + Homebrew Cask + privacy-friendly opt-out `UpdateChecker` (`focusnotch.dev/releases/latest.json`) |
| **(2)(d)-(e)** Confidentiality & integrity of data | Protect stored & transmitted personal/system data | Ephemeral HTTPS (`URLSessionConfiguration.ephemeral`), `0600` file perms, Keychain protection, parameterized SQL (`PQexecParams`) |
| **(2)(f)-(g)** Availability & attack surface minimization | Minimal external interfaces and resilience | Local-first (works 100% offline), strict loopback-only PostgreSQL guard, SSRF & CDN host allowlist, AppleScript escaping & serial timeout queue, `lineBuffer` cap |
| **(2)(l)** Local data deletion / reset | Allow users to securely remove data | In-app Reset Today's Stats, Deactivate License (deletes Keychain entry), documented `zap` paths in Homebrew Cask |

### Mapping Against CRA Annex I, Part II (Vulnerability Handling Requirements)

| Annex I Part II Clause | Requirement | FocusNotch Implementation & Evidence |
| :--- | :--- | :--- |
| **(1)** Identify & document components (SBOM) | Machine-readable SBOM covering at least top-level dependencies | Automated **BSI TR-03183-2 v2.1.0 CycloneDX 1.6 JSON SBOM** (`scripts/generate_sbom.py`) covering root app, helper, and all 8 bundled C dylibs with **SHA-512** hashes, PURL/CPE, licenses, and `otool -L` dependency graph |
| **(2)-(4)** Address & remediate without delay; regular testing | Continuous CVE tracking & security testing | Automated `--self-test` in `ci.yml`, weekly `security-monitor.yml` (Grype/Trivy SBOM CVE scan + `security.txt` check), optional OWASP Dependency-Track upload |
| **(5)-(6)** Coordinated Vulnerability Disclosure (CVD) | Public contact & policy for reporting vulnerabilities | `SECURITY.md`, RFC 9116 `https://focusnotch.dev/.well-known/security.txt` (BSI TR-03183-3), GitHub Private Vulnerability Reporting, OASIS CSAF 2.0 / VEX directory (`https://focusnotch.dev/.well-known/csaf/provider-metadata.json`) |
| **(7)-(8)** Secure & free security update distribution | Free security updates with advisories & integrity verification | Free v3.x security updates throughout support period; signed/notarized DMG + SHA-512 + CSAF 2.0 advisory + `latest.json` alert |

---

## 4. Determination of the Support Period (CRA Art. 13(8) & Annex VII, Section 4)

- **Declared Support Period for FocusNotch v3.x:** **5 years** — guaranteed at least until **2031-12-31** (5 full years from commercial v3.0 launch in December 2026).
- **Rationale:**
  1. Meets the **5-year minimum baseline** stipulated by CRA Article 13(8) for desktop productivity software.
  2. Aligns with typical Apple Silicon MacBook hardware lifecycles (5–7 years) and Apple macOS security support windows.
  3. One-time commercial licensing model ("Lifetime v3.x updates") creates a clear user expectation of multi-year compatibility and security maintenance without forced subscription renewals.
- **User Disclosure:** Communicated prominently prior to purchase on `focusnotch.dev/security`, in `SECURITY.md`, in `latest.json` (`supportPeriodEnd`), and inside FocusNotch **Settings → Pro License / Security & Support**.

---

## 5. Standards, Technical Guidelines & Specifications Applied (CRA Annex VII, Section 5)

> *Note: Until formal harmonized European standards (hEN) under the CRA are cited in the Official Journal of the EU, D-Tech Solutions aligns with established German BSI Technical Guidelines and international security standards as state-of-the-art best practice.*

- **BSI TR-03183-1:** Cyber Resilience Requirements for Manufacturers and Products — General Requirements (risk assessment & lifecycle)
- **BSI TR-03183-2 (v2.1.0):** Software Bill of Materials (SBOM) — CycloneDX 1.6 JSON, SHA-512 hashes, BSI component properties
- **BSI TR-03183-3:** Vulnerability Reports and Notifications — RFC 9116 `security.txt`, OASIS CSAF 2.0 & VEX
- **ECMA-424 / OWASP CycloneDX 1.6:** Machine-readable SBOM specification
- **OASIS CSAF 2.0 (VEX Profile):** Machine-readable security advisories and exploitability statements
- **IETF RFC 9116:** `security.txt` vulnerability disclosure metadata
- **CRA Art. 14 Playbook:** Internal 24h/72h/14d ENISA Single Reporting Platform (SRP) procedure (`docs/cra/ENISA-SRP-24h-Playbook.md`)

---

## 6. Verification & Test Reports (CRA Annex VII, Section 6)

Verification evidence is generated per build/release and archived for 10 years:
1. **Automated Unit & Security Regression Suite:** `swift run FocusNotch --self-test` (SSRF blocking, YouTube ID validation, loopback-only PostgreSQL enforcement, update version/URL validation, Free/Pro feature gating).
2. **Code Signing & Notarization Evidence:** `codesign --verify --deep --strict`, `xcrun notarytool submit --wait`, `xcrun stapler validate`, `spctl -a -vv`.
3. **SBOM BSI Compliance Report:** `scripts/validate_sbom.sh` + `sbomqs compliance --bsi-v2` JSON report archived as CI artifact.
4. **Vulnerability Scan Report:** `grype sbom:` / `trivy sbom` scan report archived per release and monitored weekly.

---

## 7. SBOM Reference (CRA Annex VII, Section 7)

- **Generator:** `scripts/generate_sbom.py` (deterministic build-time inspection of `FocusNotch.app` + `otool -L` + Homebrew formula metadata + optional `swift package generate-sbom` merge).
- **Published Release SBOM (v3.0.4):** `https://github.com/ScheniD/focusnotch-docs/releases/download/v3.0.4/FocusNotch-3.0.4-sbom.cdx.json`
- **SHA-512 Integrity Manifest:** `https://github.com/ScheniD/focusnotch-docs/releases/download/v3.0.4/FocusNotch-3.0.4-SHA512SUMS.txt`

---

## 8. Draft EU Declaration of Conformity (CRA Annex V — Readiness Template)

> **[!IMPORTANT] Pre-Enforcement Draft Notice:** Full CRA conformity assessment & CE marking obligations take legal effect on **11 December 2027**. This section serves as the prepared Annex V conformity template and will be formally signed and dated upon final pre-enforcement verification against harmonized CRA standards prior to 11 December 2027.

```text
EU DECLARATION OF CONFORMITY (DRAFT — CRA ANNEX V)

1. Product with Digital Elements:
   FocusNotch (macOS Desktop Application, v3.x, Bundle ID: com.dominik.focusnotch)
   Unique Identifier: pkg:github/ScheniD/focusnotch-docs@3.x

2. Manufacturer:
   Dominik Schenitzki — D-Tech Solutions
   Eiserne Hand 31, 60318 Frankfurt am Main, Germany
   Email: dominiksi@dtechsolutions.eu | Web: https://focusnotch.dev

3. Responsibility:
   This declaration of conformity is issued under the sole responsibility of the manufacturer.

4. Object of the Declaration:
   FocusNotch v3.x native macOS application (Apple Silicon, macOS 14.0+), distributed as
   Apple-notarized DMG installer and Homebrew Cask.

5. Conformity Statement:
   The object of the declaration described above is in conformity with the relevant Union
   harmonisation legislation:
   - Regulation (EU) 2024/2847 (Cyber Resilience Act), Annex I (Parts I and II)

6. References to Harmonised Standards / Technical Specifications Applied:
   - [To be finalized with OJEU-cited CRA harmonised standards prior to 2027-12-11]
   - Supporting specifications: BSI TR-03183-1, BSI TR-03183-2 (v2.1.0), BSI TR-03183-3,
     ECMA-424 CycloneDX 1.6, OASIS CSAF 2.0, RFC 9116

7. Conformity Assessment Procedure:
   Module A — Internal Control (Annex VIII, Part I of Regulation (EU) 2024/2847)

8. Signed for and on behalf of:
   D-Tech Solutions, Frankfurt am Main, Germany
   [Place & Date of Formal Issuance — prior to 2027-12-11]
   Dominik Schenitzki, Founder & Managing Owner
```
