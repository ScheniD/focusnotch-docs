# Executive Summary: EU Cyber Resilience Act (CRA) & BSI TR-03183 in der Praxis

**Live-Referenzprojekt: FocusNotch (macOS) · D-Tech Solutions (Frankfurt am Main)**  
**Stand:** Januar 2027 · **Rechtsgrundlage:** Verordnung (EU) 2024/2847 (CRA) · **Leitlinien:** BSI TR-03183-1 / -2 (v2.1.0) / -3

---

## 1. Warum dieses Referenzprojekt existiert

Seit dem **11. September 2026** sind die Meldepflichten des EU Cyber Resilience Act (**Art. 14 CRA** — 24h-Frühwarnung über die ENISA Single Reporting Platform) rechtskräftig — und ab dem **11. Dezember 2027** gelten sämtliche Pflichten (Anhang I, SBOM, 5-Jahres-Supportperiode, Technical File nach Anhang VII, CE-Kennzeichnung).

Statt über Compliance nur theoretisch zu sprechen, hat **D-Tech Solutions** den kompletten CRA- & BSI-TR-03183-Stack am eigenen kommerziellen Produkt **FocusNotch** (`focusnotch.dev`, kommerzielle Closed-Source-macOS-App, Default-Kategorie / Modul A) real durchdekliniert — öffentlich prüfbar für B2B-Kunden und Auditoren.

---

## 2. Der größte Aha-Effekt: „Zero Dependencies“ war eine Illusion

FocusNotch ist eine 100 % native SwiftUI/AppKit-App mit **0 externen SwiftPM-Paketen** (keine `Package.resolved`). Ein klassischer Lockfile-Scanner meldet schlicht *„0 Abhängigkeiten – alles sauber“*.

Erst die echte Build-Time-Inspektion des ausgelieferten `.app`-Bundles (`otool -L` + Homebrew-Metadaten) deckte die reale Supply Chain auf:
- In `Contents/Frameworks/` wurden bei `v3.0.3` **8 native Mach-O-C-Bibliotheken (~7,6 MB)** mitgeliefert — darunter **`libpq 18.6`**, **`OpenSSL 3.6.3`** (`libssl`, `libcrypto`) und **MIT Kerberos 5 (`krb5 1.22.2`)**.
- Der erste Lauf unseres neuen **Anchore-Grype-CPE-Scans** gegen die erzeugte CycloneDX-1.6-SBOM fand **sofort über 50 CVE-Treffer inkl. Critical (`CVE-2026-75803`) und High (`CVE-2026-116325`)** — während `trivy sbom` allein bei `pkg:brew/`-Dylibs „0 Targets gescannt“ meldete!
- **Direkte Behebung im Live-Release `v3.0.4`:** Durch das Upgrade auf **`libpq 19.0`**, **`openssl@4 4.1.1`** und **`krb5 1.22.5`** (Apple-notarisiertes Release `v3.0.4`) sanken die Befunde auf **0 Critical CVEs**; die 3 verbleibenden, nicht erreichbaren Upstream-CPE-Treffer (`CVE-2026-120664`, `CVE-2007-3149`, `CVE-2017-8806`) wurden sauber über das öffentliche **OASIS-CSAF-2.0-VEX-Dokument (`dtech-fn-2027-0002.json`)** als `known_not_affected` dokumentiert.

---

## 3. Vorher vs. Nachher — Was konkret an FocusNotch umgesetzt wurde

| Handlungsfeld (CRA / BSI) | Vorher (v3.0.3 Baseline) | Nachher (CRA-Musterpipeline live) | Messbarer Nachweis |
| :--- | :--- | :--- | :--- |
| **BSI TR-03183-2 v2.1.0 (SBOM)** | Keine SBOM; 8 gebündelte C-Dylibs unsichtbar; Versionen an 4 Stellen manuell gepflegt | Single-Source-`VERSION` + deterministischer Generator (`generate_sbom.py`): **CycloneDX 1.6 JSON** inkl. **SHA-512**, `bsi:component:*`, SPDX-Lizenzen (`declared` + `concluded`), PURL/CPE, `otool -L`-Graph & `compositions: complete` | **`10.0 / 10.0` Required & Additional Score** in `sbomqs compliance --bsi-v21` |
| **Kontinuierliches CVE-Monitoring (Anhang I Teil II)** | Kein automatisierter CVE-Scan; keine CI/CD-Workflows | GitHub Actions (`ci.yml`, `release.yml`, `security-monitor.yml`): **Grype (CPE+PURL)** + **Trivy**, wöchentlicher Cron-Scan + Auto-Issue + optionaler **OWASP Dependency-Track**-Upload | `v3.0.3` → `v3.0.4`: **0 Critical CVEs**, >85 % Reduktion + VEX-Triage |
| **BSI TR-03183-3 (CVD, `security.txt`, CSAF/VEX)** | Kein Meldekanal, keine `security.txt`, keine VEX-Aussagen | `SECURITY.md` (5-Jahres-Support bis `2031-12-31`), **OpenPGP-clearsigned** RFC 9116 `/.well-known/security.txt` + `pgp-key.asc`, **OASIS CSAF 2.0 `provider-metadata.json`** & reale **VEX-Advisories** (`dtech-fn-2027-0001/0002`) | Live & OpenPGP-verifiziert unter `focusnotch.dev/.well-known/security.txt` |
| **CRA Art. 14 (24h-Meldepflicht seit 11.09.2026)** | Kein Notfallprozess für ENISA SRP / BSI CSIRT | Kompaktes **24h-ENISA-CRA-SRP-Playbook** mit Entscheidungsbaum, Fristen-Checkliste (24h / 72h / 14d / 1m) und vorbefüllten Melde-Templates | Sofort einsatzbereites Runbook (`ENISA-SRP-24h-Playbook.md`) |
| **BSI TR-03183-1 (Threat Model & Technical File)** | Verstreute Audit-Notizen; kein formales Anhang-VII-Dossier | **STRIDE Threat Model** inkl. Mermaid-DFD & Code-Verlinkung + **CRA Anhang VII Technical File Blueprint** + **Anhang V DoC-Entwurf** (Modul A) | Vollständige Audit-Struktur in `focusnotch-docs/cra/` |
| **Anhang I & II (Sichere Updates & App-Härtung)** | Kein In-App-Update-Hinweis; fehlende Support-Info in Settings | Schlanker, cookie-freier HTTPS-`UpdateChecker` (`/releases/latest.json` inkl. SHA-512 & Opt-out), Supportperiode direkt in Settings, `lineBuffer`-Cap & `libpq`-Service-Härtung, CI-fähige `--self-test --skip-pg` | Alle Security-Self-Tests grün in GitHub Actions |
| **Kunden- & Markt-Transparenz** | Nur Datenschutz-Notiz; Closed-Source-Blackbox | Dediziertes Security-Portal **`focusnotch.dev/security`** + öffentliches B2B-Starter-Template **`ScheniD/cra-bsi-tr03183-starter`** | Live klickbar für Einkauf, CISO & Auditoren |

---

## 4. Übertragbarkeit auf B2B-Kundenprojekte (Modul A)

Über 90 % aller kommerziellen SaaS-Clients, Desktop-Tools, Industrie-Gateways und B2B-Softwareprodukte fallen wie FocusNotch in die **CRA-Default-Kategorie (Modul A — Selbstbewertung ohne Benannte Stelle)**.

- **Closed Source bleibt Closed Source:** Der Quellcode bleibt vollständig privat; nur SBOM, CSAF/VEX, `security.txt` und Kundeninfos werden kontrolliert nach außen bereitgestellt.
- **Kein Enterprise-Overhead:** Die gesamte Pipeline basiert auf offenen Standards (CycloneDX 1.6, OASIS CSAF 2.0, RFC 9116, `sbomqs`, `Grype`, `Trivy`, GitHub Actions, optional OWASP Dependency-Track) ohne teure Vendor-Lock-ins.
- **Sofort startklar mit unserem Starter-Template:** Über `github.com/ScheniD/cra-bsi-tr03183-starter` lässt sich das identische Fundament für Swift/macOS, Node/TypeScript, Python, Go, Java oder Container in **wenigen Tagen statt Monaten** einführen.

**Kontakt für CRA- & BSI-TR-03183-Umsetzung:**  
Dominik Schenitzki · **D-Tech Solutions** · `dominiksi@dtechsolutions.eu` · [dtechsolutions.eu](https://www.dtechsolutions.eu) · Live-Demo: [focusnotch.dev/security](https://focusnotch.dev/security)
