# Advisory review 2026-12-28 (UTC run 2026-12-28 04:59)

## Selection
- CISA KEV catalog 2026.12.23 (https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json): no entries added after 2026-12-23; the six 2026-12-22 / 12-23 additions are outside KB ecosystems. No vm2 CVE in KEV.
- github/advisory-database sparse clone (https://github.com/github/advisory-database, `advisories/github-reviewed/2017`..`2026`), HEAD 2026-12-28 03:35:58 UTC: no GitHub-reviewed records published 2026-12-24 to 12-28; the three 2026-12-23 records (wsgidav, @line/liff, @novu/application-generic) were already noted on 2026-12-26.
- WebSearch "open source vulnerability advisory December 2026 critical CVE": IBM bulletins and an Action1 December digest (https://www.action1.com/patch-tuesday/vulnerability-digest-december-2026-third-party-updates/); nothing newer than items already handled (Apache httpd 2.4.72 on 2026-12-17, GeoServer earlier).
- Chosen: npm vm2, carried lead since the 2026-12-22 batch (CVE-2026-93603, CVE-2026-93606, both Critical, published 2026-12-22), no KB page. The master index listed `npm/vm2` with no page behind it; that entry is replaced.

## vm2 sources
- GitHub Advisory Database records for npm `vm2`: 112 records, 80 not withdrawn (mapped), 32 withdrawn duplicates (published 2026-09-17..09-27, withdrawn 2026-10-01..12-22). Record URLs: https://github.com/advisories/<GHSA-id> (listed per row on the page); raw JSON under https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/<YYYY>/<MM>/<GHSA-id>/<GHSA-id>.json
- npm registry metadata: https://registry.npmjs.org/vm2 (latest 3.12.2, 2026-09-08; 3.9.17-3.9.19 deprecated message; 3.10.0 on 2025-10-24; 3.12.2 dependencies acorn ^8.15.0, acorn-walk ^8.3.4)
- Upstream SECURITY.md: https://raw.githubusercontent.com/patriksimek/vm2/main/SECURITY.md (3.x actively maintained; private reporting)
- Upstream README: https://raw.githubusercontent.com/patriksimek/vm2/main/README.md
- Severity tally: 53 Critical, 14 High, 12 Moderate, 1 Low. 68 records published in 2026.
- GHSA-g644-9gfx-q4q4 (CVE-2023-37903) lists no patched version (last_affected 3.9.19).

## Not reached / blocked
- api.npmjs.org (download counts) not tried; documented as blocked.
