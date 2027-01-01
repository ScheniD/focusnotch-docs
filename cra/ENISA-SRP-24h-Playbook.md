# 24h-ENISA-CRA-SRP-Playbook — FocusNotch (D-Tech Solutions)

**Gültig ab:** 11. September 2026 (Art. 14 Verordnung (EU) 2024/2847 — Cyber Resilience Act, CRA)  
**Bezug:** BSI TR-03183-3 (Schwachstellenmeldungen und Benachrichtigungen)  
**Hersteller:** Dominik Schenitzki · D-Tech Solutions · Eiserne Hand 31 · 60318 Frankfurt am Main  
**PSIRT-Kontakt:** `dominiksi@dtechsolutions.eu` · Tel.: `+49 151 64020000`  
**Produkt:** FocusNotch (`com.dominik.focusnotch`, macOS 14+ Apple Silicon, Default-Kategorie / Modul A)

---

## 1. Wann besteht eine gesetzliche Meldepflicht nach CRA Art. 14?

Die 24-Stunden-Meldepflicht gilt **seit dem 11. September 2026** — auch für bereits in Verkehr gebrachte Versionen (`v3.0.x`). Meldepflichtig sind **genau zwei Ereignistypen**:

```mermaid
flowchart TD
    Start["Schwachstelle oder Vorfall gemeldet / entdeckt (T = 0h)"]
    Q1{"1. Ist die Schwachstelle in FocusNotch\nAKTIV AUSGENUTZT\n(In-the-Wild / Exploit bekannt & genutzt)?"}
    Q2{"2. Handelt es sich um einen\nSCHWERWIEGENDEN VORFALL\nmit Auswirkung auf die Produktsicherheit\n(z. B. kompromittierte Release-Pipeline,\nSigning-Key-Leak, manipulierte DMG/Cask,\nkompromittierte focusnotch.dev/latest.json)?"}
    Report["SOFORT: CRA Art. 14 Meldeprozess starten!\nUhr läuft: <= 24h Frühwarnung an ENISA SRP"]
    CVD["Kein Art.-14-Pflichtfall.\nRegulärer CVD-Prozess (BSI TR-03183-3):\nTriage <= 5 WT, Fix, CSAF/VEX, SBOM-Update"]

    Start --> Q1
    Q1 -- "Ja" --> Report
    Q1 -- "Nein" --> Q2
    Q2 -- "Ja" --> Report
    Q2 -- "Nein" --> CVD
```

> **Wichtig:** Normale, nicht aktiv ausgenutzte Schwachstellen (z. B. ein neuer CVE in gebündeltem `OpenSSL 3` oder `krb5` ohne aktive Ausnutzung gegen FocusNotch, oder ein verantwortungsvoll gemeldeter lokaler Bug ohne In-the-Wild-Exploitation) sind **nicht** nach Art. 14 meldepflichtig, sondern durchlaufen den regulären CVD-/VEX-Prozess (BSI TR-03183-3). **Im Zweifel bei unklarer Ausnutzung: Frühwarnung fristgerecht absetzen.**

---

## 2. Verbindliche Fristen & Ablaufplan (T+0 bis Abschluss)

Alle Meldungen erfolgen zentral über die **ENISA Single Reporting Platform (SRP)** (`https://cra-srp.enisa.europa.eu` bzw. offizielles ENISA-Portal). Die SRP routet automatisch gleichzeitig an den deutschen **CSIRT-Koordinator (BSI / CERT-Bund)** und an **ENISA**.

| Phase | Frist ab Kenntnis (`T+0`) | Pflichtinhalt (CRA Art. 14) | Konkrete Aktion bei FocusNotch |
| :--- | :--- | :--- | :--- |
| **0. Triage & Eindämmung** | `T + 0h bis 4h` | Fakten prüfen, Reproduktion, Schadensbegrenzung | Betroffene Versionen (`v3.0.x`) & SBOM-Komponenten prüfen; bei Supply-Chain-/Build-Vorfall sofort betroffene DMG/Release aus `focusnotch-docs` zurückziehen, `latest.json` aktualisieren, Credentials/Keys rotieren |
| **1. Frühwarnung (Early Warning)** | **≤ 24 Stunden** | Betroffenes Produkt & Version, Art (aktiv ausgenutzte Schwachstelle vs. schwerwiegender Vorfall), betroffene EU-Mitgliedstaaten (soweit bekannt) | Über ENISA SRP absenden (Template A unten), Ticket-ID & Zeitstempel im Incident-Log sichern |
| **2. Zwischenmeldung (Notification)** | **≤ 72 Stunden** | Allgemeine Informationen zum Produkt, Art des Exploits/Vorfalls, erste Risikobewertung (Schweregrad, Auswirkung), ergriffene oder geplante Abhilfemaßnahmen, empfohlene Gegenmaßnahmen für Nutzer | Über ENISA SRP absenden (Template B); ggf. vorläufiges CSAF-Advisory unter `focusnotch.dev/csaf/v2/white/` veröffentlichen |
| **3. Nutzerbenachrichtigung (Art. 14 Abs. 8)** | **Unverzüglich** (sobald Schutzmaßnahmen/Kontext klar sind) | Information der betroffenen Nutzer über Vorfall/Schwachstelle + konkrete Schutzmaßnahmen | Veröffentlichen auf `focusnotch.dev/security`, in `ScheniD/focusnotch-docs` Release Notes, via `latest.json` (In-App-Hinweis) und bei kritischem Vorfall direkt per Polar.sh-Kundenmail |
| **4. Abschlussbericht (Final Report)** | **≤ 14 Tage** nach Verfügbarkeit des Patches *(bei Schwachstelle)* **bzw. ≤ 1 Monat** nach 72h-Meldung *(bei schwerwiegendem Vorfall)* | Detaillierte Beschreibung inkl. Schweregrad & Auswirkung, Angaben zu Angreifer/Vektor (falls bekannt), Beschreibung der Korrekturmaßnahme / gepatchten Version | Signierte & notarisierte Fix-Version + neue CycloneDX-1.6-SBOM + finales CSAF-2.0-Advisory publizieren; Abschlussbericht in ENISA SRP einreichen; Incident-Akte 10 Jahre archivieren |

---

## 3. Interne Notfall-Checkliste (Erste 60 Minuten)

- [ ] **Zeitstempel `T+0` dokumentieren** (UTC-Zeitpunkt der Kenntnisnahme im internen Incident-Log).
- [ ] **Scope bestimmen:** Welche FocusNotch-Version(en) sind betroffen? Aktuelle CycloneDX-1.6-SBOM (`FocusNotch-<ver>-sbom.cdx.json`) gegen den gemeldeten CVE/Vektor abgleichen.
- [ ] **Eindämmung bei Pipeline-/Key-Kompromittierung:**
  - [ ] GitHub PATs / Secrets / Vercel-Tokens / Polar-Dashboard prüfen & rotieren.
  - [ ] Falls Developer-ID-Zertifikat (`74T82RW9AF`) kompromittiert: sofortiger Widerruf über Apple Developer Portal + Apple Notarization-Support kontaktieren.
  - [ ] Betroffenes Release-Asset in `ScheniD/focusnotch-docs` & `ScheniD/homebrew-tap` markieren/ersetzen.
- [ ] **Art.-14-Entscheidung dokumentieren** (auch bei „Nein“ kurz begründen — Audit-Nachweis!).
- [ ] **24h-Timer setzen** (falls „Ja“): Frühwarnung spätestens bei `T+18h` finalisieren und über ENISA SRP absenden.

---

## 4. Vorbefüllte Melde-Templates (Copy-Paste für ENISA SRP)

### Template A — 24h-Frühwarnung (Early Warning, Art. 14 Abs. 2a / 4a)

```text
[CRA Art. 14 — Early Warning (24h)]
Manufacturer:        D-Tech Solutions (Dominik Schenitzki), Eiserne Hand 31, 60318 Frankfurt am Main, Germany
Contact (PSIRT):     dominiksi@dtechsolutions.eu | +49 151 64020000
Coordinator CSIRT:   BSI / CERT-Bund (Germany)
Product:             FocusNotch (macOS Desktop Application, Bundle ID: com.dominik.focusnotch)
CRA Category:        Default (Product with Digital Elements, Module A)
Affected Version(s): [z. B. FocusNotch 3.0.3 (Apple Silicon)]
Event Type:          [Actively Exploited Vulnerability | Severe Incident impacting product security]
Awareness Timestamp: [YYYY-MM-DDTHH:MM:SSZ]
CVE / Advisory ID:   [CVE-YYYY-NNNNN / DTECH-FN-YYYY-NNNN / Pending]
Affected Component:  [z. B. FocusNotch binary / bundled libcrypto.3.dylib (OpenSSL 3.5.10) / Release distribution]
Member States Known: EU-wide distribution (digital download via focusnotch.dev / GitHub Releases / Homebrew)
Initial Summary:     [2–4 präzise Sätze zum Sachverhalt und zum Nachweis der aktiven Ausnutzung / des Vorfalls]
Immediate Measures:  [z. B. Untersuchung läuft, Patch in Vorbereitung, betroffenes Asset geprüft/isoliert]
Next Update Due:     Within 72 hours ([YYYY-MM-DDTHH:MM:SSZ])
```

### Template B — 72h-Zwischenmeldung (Vulnerability / Incident Notification, Art. 14 Abs. 2b / 4b)

```text
[CRA Art. 14 — 72h Notification]
SRP Reference ID:    [SRP-ID aus Frühwarnung]
Product & Versions:  FocusNotch [3.0.x] (macOS 14+ arm64)
Vulnerability/Cause: [Technische Ursache, betroffene SBOM-Komponente inkl. PURL & SHA-512]
Severity Assessment: [CVSS v4.0 / v3.1 Vektor + Score + Auswirkung auf Vertraulichkeit/Integrität/Verfügbarkeit]
Exploitation Status: [Beobachteter Angriffsvektor / Indikatoren]
Mitigation / Patch:  [Status des Patches, geplante Release-Version v3.0.x, temporärer Workaround für Nutzer]
User Advisory:       [Link zu CSAF 2.0 Advisory unter https://focusnotch.dev/csaf/v2/white/... & https://focusnotch.dev/security]
```

### Template C — Nutzerbenachrichtigung (Art. 14 Abs. 8, DE/EN)

```text
Subject: [Security Update] Important security notice for FocusNotch v[X.Y.Z]

Summary:
We have identified and fixed a security issue ([CVE / DTECH-FN-ID]) affecting FocusNotch [versions].

Impact:
[1–2 klare Sätze ohne unnötige Exploit-Details]

Required Action:
1. Update immediately to FocusNotch v[X.Y.Z+1]:
   - Homebrew: brew upgrade --cask schenid/tap/focusnotch
   - Direct DMG: https://focusnotch.dev (verify SHA-512 against release checksums)
2. Full advisory (CSAF 2.0) & updated CycloneDX 1.6 SBOM:
   https://focusnotch.dev/security

Contact: dominiksi@dtechsolutions.eu
```

---

## 5. Kontakte & Ablage (10-Jahres-Nachweispflicht)

- **ENISA Single Reporting Platform (SRP):** Offizielles CRA-Meldeportal der ENISA (Zugang vorab testen & Zugangsdaten im Passwortmanager hinterlegen!).
- **Nationaler CSIRT-Koordinator (DE):** BSI / CERT-Bund — `https://www.bsi.bund.de` / `certbund@bsi.bund.de`
- **Öffentliche Produkt-Sicherheitskanäle:**
  - `https://focusnotch.dev/security`
  - `https://focusnotch.dev/.well-known/security.txt`
  - `https://focusnotch.dev/.well-known/csaf/provider-metadata.json`
  - `https://github.com/ScheniD/focusnotch-docs/security`
- **Aufbewahrung:** Jede Meldung, jeder Triage-Entscheid und jedes CSAF/VEX-Dokument wird revisionssicher mindestens **10 Jahre** aufbewahrt (CRA Art. 13 Abs. 13).
