# Advisory review 2026-12-02 (run started 04:59 UTC)

## Lead selection
- CISA KEV catalog 2026.11.30 (https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json): additions since 2026-11-25 are TYPO3 CVE-2026-125160 (PHP CMS), Rejetto HFS CVE-2026-61500 (application), GeoServer x2 (mapped 2026-11-28), Drupal, Juniper, Xen Orchestra, Danfoss, Mitel. None new in the KB's ecosystems. Only OpenSSL KEV entry is CVE-2014-0160.
- Web search (past week's open source advisories): mostly IBM bundle bulletins with undated entries; no new in-scope lead confirmed.
- Django 2026-12-02 security release: not yet out at run time. docs/releases/5.2.20.txt, 6.0.11.txt, 6.1.4.txt exist on main (pre-announcement), but no 5.2.20 / 6.0.11 / 6.1.4 tags (git ls-remote https://github.com/django/django) and PyPI latest is 6.1.3 (https://pypi.org/pypi/Django/json). Not mapped.
- OpenSSL: tags openssl-3.5.10, openssl-4.0.4, openssl-4.1.1 present (git ls-remote --tags https://github.com/openssl/openssl). Taken.

## OpenSSL sources
- https://raw.githubusercontent.com/openssl/openssl/openssl-3.5/CHANGES.md ("Changes between 3.5.9 and 3.5.10 [1 Dec 2026]": 13 CVEs = 12 November advisories + CVE-2026-120666)
- https://raw.githubusercontent.com/openssl/openssl/openssl-4.0/CHANGES.md ("4.0.3 and 4.0.4 [1 Dec 2026]": 16 CVEs)
- https://raw.githubusercontent.com/openssl/openssl/openssl-4.1/CHANGES.md ("4.1.0 and 4.1.1 [1 Dec 2026]": 16 CVEs)
- https://raw.githubusercontent.com/openssl/openssl/openssl-3.0/CHANGES.md and openssl-3.6/CHANGES.md: 3.0.23 and 3.6.6 headings say "none yet"
- CVE records (published 2026-12-01, OpenSSL CNA, metrics.other severity, references openssl-library.org/news/secadv/20261201.txt):
  - https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/120xxx/CVE-2026-120665.json (Moderate; 4.0.0-<4.0.4, 4.1.0-<4.1.1)
  - https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/120xxx/CVE-2026-120666.json (Low; 3.0.0-<3.0.24, 3.5.0-<3.5.10, 4.0.0-<4.0.4, 4.1.0-<4.1.1)
  - https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/120xxx/CVE-2026-120667.json (Moderate; 4.0, 4.1)
  - https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/123xxx/CVE-2026-123780.json (Moderate; 4.0, 4.1)
- github/advisory-database sparse clone (advisories/unreviewed/2026/11 and /12), HEAD 2026-12-02T03:39:19Z: GHSA-qv5w-cr2g-2wfg (CVE-2026-120665), GHSA-jmxr-64pp-4vfg (CVE-2026-120666), GHSA-6qvh-54gx-q3g6 (CVE-2026-120667), GHSA-qmh5-x56h-9gfj (CVE-2026-123780), all published 2026-12-01T18:31Z.
- Homebrew formula: https://raw.githubusercontent.com/Homebrew/homebrew-core/master/Formula/o/openssl@3.rb (url openssl-3.5.10.tar.gz)

## Blocked / not used
- openssl-library.org (blocked per CLAUDE.md; advisory URLs cited from CVE records)
