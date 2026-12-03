# Advisory review 2026-12-03 (run started 05:00 UTC)

## Lead selection
- CISA KEV catalog 2026.11.30 (https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json): no additions since the 2026-12-02 pass (latest: TYPO3 CVE-2026-125160, Rejetto HFS CVE-2026-61500, both 2026-11-30, outside the KB's ecosystems). No Django entry.
- Web search ("open source security advisory vulnerability December 2026"): IBM bundle bulletins with undated component entries; no confirmed new in-scope lead.
- Django 2026-12-02 security release (lead carried since 2026-11-26): now released. Tags 5.2.20, 6.0.11, 6.1.4 present (git ls-remote --tags https://github.com/django/django). PyPI uploads 2026-12-02 12:54-12:55 UTC, latest 6.1.4 (https://pypi.org/pypi/Django/json). Taken.

## Django sources
- https://raw.githubusercontent.com/django/django/main/docs/releases/5.2.20.txt
- https://raw.githubusercontent.com/django/django/main/docs/releases/6.0.11.txt
- https://raw.githubusercontent.com/django/django/main/docs/releases/6.1.4.txt
  (all three list the same 7 CVEs: CVE-2026-124827 high, CVE-2026-132092 high, CVE-2026-115868 moderate, CVE-2026-125673 low, CVE-2026-119642 low, CVE-2026-127929 low, CVE-2026-132809 low)
- https://raw.githubusercontent.com/django/django/main/docs/releases/security.txt (December 2, 2026 entries with 6.1 / 6.0 / 5.2 patch commits; full description link https://www.djangoproject.com/weblog/2026/dec/02/security-releases/)
- github/advisory-database sparse clone (advisories/github-reviewed/2026/12, advisories/unreviewed/2026/12), HEAD 2026-12-03T03:35:41Z. All unreviewed, no package mapping, published 2026-12-02T15:32Z:
  - GHSA-fh3p-824r-m74q (CVE-2026-124827, HIGH)
  - GHSA-c7wh-8726-4mmj (CVE-2026-132092, CRITICAL)
  - GHSA-2q44-jvmf-fqjp (CVE-2026-115868, MODERATE)
  - GHSA-6v66-qxmf-99r3 (CVE-2026-125673, MODERATE)
  - GHSA-q4vj-h54x-h77f (CVE-2026-119642, MODERATE)
  - GHSA-863v-qwvv-xg3r (CVE-2026-127929, MODERATE)
  - GHSA-hp5x-9rj6-742r (CVE-2026-132809, MODERATE)
- cvelistV5: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/132xxx/CVE-2026-132092.json returned 200; CVE-2026-124827 not checked at its correct path. CVSS not recorded on the page.

## Blocked / not used
- www.djangoproject.com weblog not fetched (cited as the upstream link from security.txt).
