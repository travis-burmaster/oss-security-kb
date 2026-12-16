# Advisory review 2026-12-16 04:59 UTC

Targets: npm/semver (new advisory published 2026-12-15), npm/next (stale page: 42 unmapped GitHub-reviewed 2026 records).

## Selection evidence
- CISA KEV catalog: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalogVersion 2026.12.11; newest addition CVE-2026-140097 Vite, already mapped 2026-12-13; no Vercel / Next.js or semver entries).
- github/advisory-database sparse clone (`git clone --depth 1 --filter=blob:none --sparse https://github.com/github/advisory-database`, `advisories/github-reviewed/2026`), HEAD commit date 2026-12-16 03:37:44 UTC. GitHub-reviewed records published 2026-12-14 / 12-15: @convex-dev/auth, convex, parse-nested-form-data, tedious, network-ai, coder.coder-remote, Hex mint / hpax / mpp, go.qbee.io/transport, and npm semver (GHSA-rfgr-cjwv-66j6). semver is the only high-download package with an existing KB page.
- WebSearch "open source security advisory December 2026 vulnerability exploited": Action1 December 2026 third-party digest (https://www.action1.com/patch-tuesday/vulnerability-digest-december-2026-third-party-updates/), The Exploit Bulletin 2026-12-12 (https://buttondown.com/exploit-bulletin/archive/the-exploit-bulletin-saturday-december-12-2026-3/, Magnolia CMS in VulnCheck KEV), IBM bulletins (undated). No in-scope open source package lead beyond items already mapped (GeoServer 2026-11-28, TeamCity is proprietary).
- Stale backlog from log 2026-12-15: npm/next (42 unmapped) was the top item.

## semver
- advisories/github-reviewed/2026/12/GHSA-rfgr-cjwv-66j6/GHSA-rfgr-cjwv-66j6.json (https://github.com/advisories/GHSA-rfgr-cjwv-66j6), CVE-2026-137201, Moderate, published 2026-12-15T21:16:58Z, NVD published 2026-12-15T18:17:52Z. Fixed 7.8.6 / 6.3.2 / 5.7.3. References: https://github.com/npm/node-semver/security/advisories/GHSA-rfgr-cjwv-66j6, PRs #918 #925 #927.
- npm registry: https://registry.npmjs.org/semver — dist-tags latest 7.8.6, latest-6 6.3.2, legacy 5.7.3; 7.8.6 published 2026-11-02T17:05:43Z, 6.3.2 2026-11-02T19:47:36Z, 5.7.3 2026-11-02T19:47:44Z.
- No other 2026 GitHub-reviewed semver record.

## next
- 51 non-withdrawn GitHub-reviewed 2026 records name npm `next`; 9 (2026-01-27 to 2026-04-10) were already on the page; 42 published 2026-05-11 to 2026-11-19 added. Severity: 5 Critical, 13 High, 21 Moderate, 3 Low. Each row links https://github.com/advisories/<GHSA-id>; record files at advisories/github-reviewed/2026/<MM>/<GHSA-id>/<GHSA-id>.json.
- Critical record details read: GHSA-2xp9-vwfh-vxw4, GHSA-p293-qw3h-jr36, GHSA-vcvr-r3jv-pc5j, GHSA-2464-fhr4-w9xw, GHSA-673q-mjm6-r5xr.
- npm registry: https://registry.npmjs.org/next — latest 16.5.2, backport 15.5.31, next-14 14.2.35 (2025-12-11), next-13 13.5.11 (2025-03-27); 15.5.29 and 16.4.5 published 2026-11-03.
- Fixed versions in the GHSA ranges exist only on 15.5.x and 16.x for all 42 records.

## Not reached
- api.npmjs.org downloads (blocked per CLAUDE.md, not retried); download counts left at prior values with a note.
