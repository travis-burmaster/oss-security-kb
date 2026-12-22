# Advisory-review pass 2026-12-22 (UTC 04:59)

Public-information-only pass. Targets: go/github.com/moby/moby (2 new GHSA), python/pillow (1 new GHSA), python/tornado (17 unmapped GHSA, top of stale backlog).

## Triage
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.18, released 2026-12-18; nothing added since the 2026-12-21 pass; no Tornado, Pillow or Moby Engine entry. CVE-2019-15752 is Docker Desktop, not Moby Engine).
- github/advisory-database sparse clone (`git clone --depth 1 --filter=blob:none --sparse https://github.com/github/advisory-database`, sparse set advisories/github-reviewed/2025 and /2026), head commit 2026-12-22T03:35:03Z. GitHub-reviewed records published 2026-12-19 to 12-22: Vaadin (5), probe-image-size (3), shellhub, minder, ultrajson (Low), mysql2 (High), cron-parser, numcodecs, pillow GHSA-rr9w-vmjp-9cg9, moby GHSA-7cfq-22r6-qp73. Existing KB pages hit: pillow, moby. Scan of all 2025/2026 reviewed records for moby/docker modules found one more unmapped record (GHSA-6m9p-4h64-m6vh, 2026-12-03).
- No web search this pass (prior four passes returned only undated IBM bulletins); KEV and the advisory database were used as the news signal.

## moby/moby
- advisories/github-reviewed/2026/12/GHSA-7cfq-22r6-qp73/GHSA-7cfq-22r6-qp73.json (CVE-2026-92543, High, CWE-295, CVSS 4.0 AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N; moby/moby/v2 fixed 2.0.0-beta.25; github.com/docker/docker last_affected 28.5.2; NVD published 2026-10-07; GHSA published 2026-12-21)
- advisories/github-reviewed/2026/12/GHSA-6m9p-4h64-m6vh/GHSA-6m9p-4h64-m6vh.json (CVE-2026-92542, Moderate, CWE-290/441, CVSS 4.0 AV:L/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H; v2 fixed 2.0.0-beta.25; v1 fixed pseudo-version 25.0.19-0.20260930191804-250d0dd1b699; v1 26.0.0-rc1 to 28.5.2 last_affected; GHSA published 2026-12-03)
- https://github.com/moby/moby/security/advisories/GHSA-7cfq-22r6-qp73 and /GHSA-6m9p-4h64-m6vh (cited from the GHSA references; github.com HTML not fetched)
- `git ls-remote --tags https://github.com/moby/moby`: docker-v29.8.2 and v2.0.0-beta.25 tags exist (release date not read).

## pillow
- advisories/github-reviewed/2026/12/GHSA-rr9w-vmjp-9cg9/GHSA-rr9w-vmjp-9cg9.json (CVE-2026-137940, Moderate, CWE-190, last_affected 13.0.0, fix PR #10641 commit f1d7ae17507a9131ee5f7599dd045a6ef4d40e08; GHSA published 2026-12-22)
- advisories/github-reviewed/2026/11/GHSA-fmhg-jj2c-g77v/GHSA-fmhg-jj2c-g77v.json (withdrawn duplicate, excluded)
- https://pypi.org/pypi/pillow/json (latest 13.0.0, released 2026-10-16; no later release)

## tornado
- 17 records under advisories/github-reviewed/2026/: GHSA-3x9g-8vmp-wqvf, GHSA-cx3h-4qpv-8hc9, GHSA-mgf9-4vpg-hj56, GHSA-pw6j-qg29-8w7f, GHSA-c98p-7wgm-6p64, GHSA-jhmp-mqwm-3gq8, GHSA-pr2v-jx2c-wg9f, GHSA-3hv7-mjh2-fv65, GHSA-8423-8fgw-73vq, GHSA-c2m8-h5v5-343r, GHSA-chx6-46f5-w4vp, GHSA-mpf4-983q-p7j4, GHSA-wwv5-g3v4-889x, GHSA-pcg2-g6cj-q92c, GHSA-pw9p-v7r6-gx4p, GHSA-r4j5-9xpp-3985, GHSA-5cjw-f85j-cv6r. Each references https://github.com/tornadoweb/tornado/security/advisories/<GHSA-id>. Fixed versions, severities and CVSS taken from the records.
- https://pypi.org/pypi/tornado/json (latest 6.6.2, 2026-12-02; 6.5.9 2026-09-14 is the last 6.5 release; 6.6 2026-10-21; 6.6.1 2026-11-09)

## Not refreshed
- pypistats.org (download counts) not tried; unreachable in earlier passes.
