# OASIS CSAF 2.0 & VEX — FocusNotch (BSI TR-03183-3)

FocusNotch publishes machine-readable security advisories and **VEX (Vulnerability Exploitability Exchange)** statements using the **OASIS CSAF 2.0** standard as recommended by **BSI TR-03183-3**.

## Live Discovery Endpoints (`focusnotch.dev`)
- **RFC 9116 `security.txt`:** `https://focusnotch.dev/.well-known/security.txt`
- **CSAF 2.0 Provider Metadata:** `https://focusnotch.dev/.well-known/csaf/provider-metadata.json`
- **TLP:WHITE Directory:** `https://focusnotch.dev/csaf/v2/white/`
  - `index.txt` — machine-readable list of all advisories
  - `changes.csv` — chronological change feed for automated CSAF downloaders
  - `2027/dtech-fn-2027-0002.json` — **v3.0.4 security upgrade & VEX triage** (`libpq 19.0`, `openssl@4 4.1.1`, `krb5 1.22.5` — 0 Critical CVEs)
  - `2027/dtech-fn-2027-0001.json` — baseline VEX assessment for FocusNotch v3.0.3 bundled libraries (`openssl@3` 3.6.3, `krb5` 1.22.2)

## Why VEX Matters for FocusNotch (and B2B Customers)
FocusNotch ships zero external SwiftPM dependencies, yet bundles 8 transitive Mach-O dylibs (`libpq`, `openssl@3`, `krb5`) in `Contents/Frameworks/` for optional local loopback PostgreSQL persistence. When enterprise vulnerability scanners or OWASP Dependency-Track flag upstream OpenSSL or Kerberos CVEs against the CycloneDX 1.6 SBOM, our CSAF 2.0 VEX feed lets downstream users programmatically verify whether FocusNotch is actually affected (`known_not_affected` with justification flags) without manual guesswork.

## Publishing a New CSAF 2.0 / VEX Advisory
1. Copy `website/csaf/v2/white/2027/dtech-fn-2027-0001.json` to `website/csaf/v2/white/<YEAR>/dtech-fn-<YEAR>-<SEQ>.json`.
2. Update `document.tracking.id`, timestamps, `product_tree`, and `vulnerabilities[]`.
3. Add the relative path to `website/csaf/v2/white/index.txt` and prepend `"<path>","<ISO8601Z>"` to `website/csaf/v2/white/changes.csv`.
4. Update `last_updated` in `website/.well-known/csaf/provider-metadata.json`.
5. Validate JSON syntax and CSAF required fields via CI (`ci.yml`) and deploy to `focusnotch.dev`.
