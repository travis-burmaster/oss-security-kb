# Advisory review 2027-01-02 (run started 2027-01-02 04:59 UTC)

## Target selection
- CISA KEV catalog 2026.12.31 (`https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json`): additions 2026-12-23 to 2026-12-31 are commercial products (Quantum CatDV, Movable Type, SonicWall, Trellix, VMware vCenter, PaperCut, HaloPSA), GLPI (PHP, outside KB ecosystems) and nu.validator (covered 2026-12-30). No KEV entry for glibc, orjson or fastcore.
- WebSearch (past week of open source advisories) surfaced: glibc CVE-2026-136270 (Wakefield, patched upstream 2026-12-08), orjson unfixed flaws (Trail of Bits, 2026-12-10), fastcore CVE-2026-65320 (unpatched path traversal). Press URLs seen in results (not used as row sources):
  - https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html
  - https://www.scworld.com/brief/researchers-identify-26-year-old-vulnerability-in-gnu-c-library
  - https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
  - https://www.bleepingcomputer.com/news/security/critical-python-fastcore-flaw-unpatched-5-months-after-disclosure/
- Picked: `linux/glibc` (update, page stopped at GLIBC-SA-2026-0032) and `python/orjson` (new page). fastcore deferred: its only record (GHSA-f27m-m9m6-cf77, CVE-2026-65320, unreviewed, no package mapping, "through 2.2.44") has no confirmed fixed version; the 2.3.48 release note mentions filesystem traversal changes but does not name the CVE.

## glibc
- Upstream advisories via GitLab mirror: `https://gitlab.com/gnutools/glibc/-/raw/master/advisories/GLIBC-SA-2026-<NNNN>`
  - New: 0033 (CVE-2026-136270), 0034 (CVE-2026-145112), 0035 (CVE-2026-146837), 0036 (CVE-2026-146838), 0037 (CVE-2026-148716). 0038 and 0039 returned 404 (0040 to 0045 also 404 or rate-limited; 0038 confirmed 404 twice).
  - Re-read for fix commits: 0009, 0010, 0011, 0012, 0013, 0014, 0016, 0025, 0027, 0028, 0029, 0031, 0032. All now list Fix-Commit lines (0009 to 0014 name 2.44; the rest name 2.45 with backports to release/2.34 to 2.44).
  - GitLab raw returned HTTP 429 frequently; retrying after 20 to 40 s worked.
- GHSA records (github/advisory-database sparse clone, unreviewed/2026/12):
  - GHSA-g874-wh2f-r32g (CVE-2026-136270, HIGH, published 2026-12-08)
  - GHSA-96c9-9hf6-38qm (CVE-2026-145112, LOW, 2026-12-09)
  - GHSA-6x5v-fg4j-mr8r (CVE-2026-146837, HIGH, 2026-12-09)
  - GHSA-rhjf-8fv9-8x68 (CVE-2026-146838, HIGH, 2026-12-09)
  - GHSA-7g79-267w-xr22 (CVE-2026-148716, LOW, 2026-12-12)

## orjson
- GitHub-reviewed GHSA records (sparse clone of https://github.com/github/advisory-database):
  - advisories/github-reviewed/2026/12/GHSA-x24x-6cph-g679 (CVE-2026-120506, CRITICAL, published 2026-12-08, last_affected 3.13.0)
  - advisories/github-reviewed/2026/12/GHSA-gxwc-9pfr-x84p (CVE-2026-111186, HIGH, 2026-12-10, 3.12.0 to 3.13.0)
  - advisories/github-reviewed/2026/12/GHSA-8w9h-qcf8-jg86 (CVE-2026-111182, HIGH, 2026-12-10, 2.0.10 to 3.13.0)
  - advisories/github-reviewed/2026/12/GHSA-xx49-6mph-j9xm (CVE-2026-111189, MODERATE, 2026-12-10, 3.5.0 to 3.13.0)
  - advisories/github-reviewed/2026/01/GHSA-hx9q-6w63-j58v (CVE-2025-67221, HIGH, 2026-01-22, fixed 3.11.6)
- References cited inside the GHSA records (not fetched directly): https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson, https://kb.cert.org/vuls/id/691395, PYSEC-2026-4403 to 4406 and PYSEC-2026-107 in pypa/advisory-database, https://github.com/ijl/orjson/commit/62bb185b70785ded49c79c26f8c9781f1e6fe370
- PyPI JSON: https://pypi.org/pypi/orjson/json (latest 3.13.0, uploaded 2026-10-07; requires_dist none)
- CHANGELOG: https://raw.githubusercontent.com/ijl/orjson/master/CHANGELOG.md (newest entry 3.13.0 dated 2026-08-17)

## fastcore (deferred)
- advisories/unreviewed/2026/11/GHSA-f27m-m9m6-cf77 (CVE-2026-65320)
- https://pypi.org/pypi/fastcore/json (latest 2.3.49, 2026-12-31)
- https://raw.githubusercontent.com/AnswerDotAI/fastcore/main/CHANGELOG.md

## Environment
- git push, `gh api` REST, raw.githubusercontent.com, gitlab.com raw (with 429 retries), pypi.org JSON and the advisory-database sparse clone worked as CLAUDE.md documents. pypistats.org not tried (documented blocked).
