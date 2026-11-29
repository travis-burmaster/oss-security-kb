# Advisory-review pass 2026-11-29 04:59 UTC

Packages: python/gpustack (new), linux/git (update).

## Lead selection
- CISA KEV catalog 2026.11.27 (unchanged since the 2026-11-28 pass): https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
  - CVE-2026-102895 GPUStack (added 2026-11-09, due 2026-11-12) had no KB page.
  - CVE-2025-48384 Git (added 2025-08-25) was not on linux/git.
- WebSearch "open source vulnerability advisory November 2026 exploited" (extended). Results consulted for leads only:
  - https://www.helpnetsecurity.com/2026/11/06/openssh-sshole-cve-2026-123158-exploitation/ (already covered 2026-11-20)
  - https://thehackernews.com/2026/11/cisa-warns-of-active-exploitation-of.html (headline only; DNS blocked here)
  - https://www.helpnetsecurity.com/2026/11/25/drupal-installer-rce-cve-2026-132165-exploited/ (Drupal: outside KB ecosystems)
  - https://labs.cloudsecurityalliance.org/research/frontier-ready-daily-20261128 (unconfirmed Cacti exploit, no CVE; not mapped)
  - https://www.action1.com/patch-tuesday/vulnerability-digest-november-2026-third-party-updates/ (unreliable; not used)
- Stale page chosen: linux/git (last updated 2026-07-07, newest row 2024-05-14).

## GPUStack sources
- github/advisory-database sparse clone (`git clone --depth 1 --filter=blob:none --sparse`, sparse set advisories/github-reviewed + advisories/unreviewed/2026), HEAD dated 2026-11-29 03:36 UTC; grep -i gpustack -> 4 records. Cross-checked with `gh api search/code q='gpustack repo:github/advisory-database'` (same 4).
  - advisories/github-reviewed/2026/11/GHSA-gj9m-f8ph-pmhr/GHSA-gj9m-f8ph-pmhr.json (CVE-2026-102895)
  - advisories/github-reviewed/2026/11/GHSA-62m9-f875-rqw6/GHSA-62m9-f875-rqw6.json (CVE-2026-102894)
  - advisories/github-reviewed/2026/11/GHSA-3hch-x692-6qj3/GHSA-3hch-x692-6qj3.json (CVE-2026-103002)
  - advisories/unreviewed/2026/07/GHSA-26wv-hf3j-hjjh/GHSA-26wv-hf3j-hjjh.json (CVE-2026-58658)
- https://pypi.org/pypi/gpustack/json (current 2.3.1 uploaded 2026-11-11; 2.2.0 2026-06-18, 2.2.1 2026-07-03, 2.2.2 2026-07-24; requires_dist)
- https://raw.githubusercontent.com/gpustack/gpustack/main/SECURITY.md and .github/SECURITY.md -> 404

## git sources
- git/git sparse clone of Documentation/RelNotes (HEAD acba8bf, 2026-11-25): 2.39.4, 2.43.4-2.43.7, 2.44.1-2.44.4, 2.45.1-2.45.4, 2.46.3-2.46.4, 2.47.2-2.47.3, 2.48.1-2.48.2, 2.49.1, 2.50.1, 2.50.2, 2.51.3, 2.52.1, 2.53.1, 2.54.1, 2.55.1, 2.56.1 (.adoc)
  - https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc (Nov 2026 batch descriptions)
- `git ls-remote --tags https://github.com/git/git` (latest v2.56.1); tag dates via shallow tag fetch (v2.50.2 tagger date 2026-11-03; tags are made before the embargo lifts, so CVE publish dates are used instead).
- CVE JSON records from https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/<YYYY>/<NNN>xxx/<CVE>.json for:
  CVE-2023-25652, CVE-2024-32002, CVE-2024-32004, CVE-2024-32020, CVE-2024-32021, CVE-2024-32465, CVE-2024-50349, CVE-2024-52006,
  CVE-2025-27613, CVE-2025-27614, CVE-2025-46334, CVE-2025-46835, CVE-2025-48384 (KEV ADP entry 2025-08-25), CVE-2025-48385, CVE-2025-48386,
  CVE-2026-105437, CVE-2026-111760, CVE-2026-113408, CVE-2026-114466, CVE-2026-114467, CVE-2026-114469 (all HTTP 200).
- GHSA records found in the advisory-database clone for the 2026 batch: GHSA-64xm-x3j2-5g2g, GHSA-g587-3qh4-ghrx, GHSA-m7r7-8v36-j77r, GHSA-mmcj-rqpx-mw52, GHSA-pppp-mqpq-44j6 (all unreviewed). GHSA-vp2w-7xxj-jvxr (CVE-2026-111760) is a git/git repository advisory not yet in the database.
- Corrections: CVE-2024-32002 score 9.0 -> 9.1 (CNA record); CVE-2023-25652 GHSA resolved to GHSA-2hvf-7c8p-28fx.

## Blocked / not used
- pypistats.org (blocked per CLAUDE.md), github.com advisory HTML, thehackernews.com, api.osv.dev, nvd.nist.gov.
