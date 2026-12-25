# Advisory review 2026-12-25 04:59 UTC

Targets: npm/domutils (new), npm/sanitize-html (update), npm/axios (update).

## Selection
- CISA KEV catalog 2026.12.23: added 2026-12-22/23 Quantum CatDV (2), Six Apart Movable Type (2), ServiceNow AI Platform, Apple iOS/iPadOS. None in KB ecosystems.
  https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
- github/advisory-database sparse clone (git clone --depth 1 --filter=blob:none --sparse https://github.com/github/advisory-database), HEAD 2026-12-25 03:39 UTC. GitHub-reviewed records published 2026-12-22 to 12-25 touched two KB pages (axios GHSA-6746-99mh-37fc, sanitize-html GHSA-8g6g-w2rq-xcmc) and six records for domutils (no page; high transitive reach via htmlparser2/css-select/cheerio).
- Full GitHub-reviewed scan by package name then found 7 more unmapped sanitize-html records (2026-05 to 2026-10) and 1 more axios record (GHSA-26pv-57r2-4g6r, 2026-12-04).
- No web search run this pass; KEV and the advisory DB supplied in-scope items.

## Records (GitHub Advisory Database JSON, advisories/github-reviewed/2026/<MM>/<GHSA>/<GHSA>.json)
axios: GHSA-6746-99mh-37fc (CVE-2026-139876), GHSA-26pv-57r2-4g6r (CVE-2026-144616)
- https://github.com/axios/axios/security/advisories/GHSA-6746-99mh-37fc
- https://github.com/advisories/GHSA-26pv-57r2-4g6r (references axios PRs #11476, #11517, commit 644097e)
sanitize-html: GHSA-rpr9-rxv7-x643, GHSA-vccv-cmxp-4j9h, GHSA-jxwj-j7wr-gfrw, GHSA-g8qq-57p8-ggw5, GHSA-374f-7chj-9948, GHSA-cv27-6wvh-8x7j, GHSA-x3q4-9hxx-gx8m, GHSA-c9rx-x947-fp3h, GHSA-8g6g-w2rq-xcmc
- https://github.com/apostrophecms/apostrophe/security/advisories/<GHSA>
- Withdrawn, excluded: GHSA-cq98-hmj7-924x
domutils: GHSA-42h4-gpjh-8xhf, GHSA-67qx-9g9r-35qr, GHSA-5pwf-qwq7-cwxj, GHSA-f3vc-4w2g-4762, GHSA-pvqx-4ghw-x6gp, GHSA-qx47-vpjg-465w
- https://github.com/fb55/domutils/security/advisories/<GHSA>
- Withdrawn duplicates, excluded: GHSA-2882-6qf8-39v6, GHSA-2ww3-39g3-hf3x, GHSA-446c-3835-9qww, GHSA-7qxh-jj2g-65rc, GHSA-fxr6-p9fv-8hh3, GHSA-gvm7-35px-v4r9
- Withdrawn axios records (excluded, already not mapped): GHSA-32c9-gh73-v4mq and 2026-08-01 batch

## Registry metadata
- https://registry.npmjs.org/domutils (latest 4.1.2 2026-12-04; 4.1.0 2026-12-03; last 3.x 3.2.2 2025-01-06)
- https://registry.npmjs.org/sanitize-html (latest 2.19.0 2026-12-16; 2.18.2 2026-11-11; repository apostrophecms/apostrophe packages/sanitize-html)
- https://registry.npmjs.org/axios (latest 1.23.0; 1.21.0 2026-10-27; 1.22.0 and 0.36.0 2026-12-02)
- api.npmjs.org downloads: blocked (not retried)

## Environment
git push dry-run OK; gh api REST used for PR. kev-data, advisory-database sparse clone, registry.npmjs.org worked as documented in CLAUDE.md.
