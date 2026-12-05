# Advisory review 2026-12-05 (run started 04:59 UTC)

## Lead selection
- CISA KEV catalog 2026.12.04 (https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json): additions since 2026-11-30 are Acronis Backup CVE-2026-87887, Azure API Management CVE-2026-139934, PingIDM CVE-2026-80325 / CVE-2026-80326. None in the KB's ecosystems. No react-router or mongoose entry.
- Web search ("open source security advisory vulnerability December 2026"): IBM bundle bulletins, undated; mentioned React Router, containerd, pgx, Spring Security, Tomcat. Secondary sources only; not used for rows.
- github/advisory-database sparse shallow clone (https://github.com/github/advisory-database, `advisories/github-reviewed/2025` and `/2026`), HEAD 2026-12-04 17:19:40 UTC. Listed reviewed advisories published 2026-12-03 or later and matched existing KB pages; then listed all 2025-2026 records for react-router / @remix-run/router / react-router-dom / mongoose / dompurify.
- Taken: npm react-router (19 unmapped, 6 published 2026-12-01; page last updated 2026-04-23) and npm mongoose (8 unmapped, 3 published 2026-12-03/04; page last updated 2026-09-07). Both carried as leads in the 2026-12-04 log.
- Leads not taken: npm dompurify (page last updated 2026-04-23; about 28 newer GHSA records incl. High CVE-2026-144292 published 2026-12-03 and CVE-2026-47423), minimatch (3), node-forge (2), http-proxy-middleware (2); Go pion/dtls (2 Critical, no page), moby/moby (1); PyPI lxml-html-clean (2, no page).

## react-router (npm)
GHSA records (github/advisory-database, github-reviewed/2026/06, /07, /12):
- https://github.com/advisories/GHSA-2j2x-hqr9-3h42 (CVE-2026-40181)
- https://github.com/advisories/GHSA-49rj-9fvp-4h2h (CVE-2026-42211)
- https://github.com/advisories/GHSA-8646-j5j9-6r62 (CVE-2026-33245)
- https://github.com/advisories/GHSA-8x6r-g9mw-2r78 (CVE-2026-42342)
- https://github.com/advisories/GHSA-f22v-gfqf-p8f3 (CVE-2026-33244)
- https://github.com/advisories/GHSA-rxv8-25v2-qmq8 (CVE-2026-34077)
- https://github.com/advisories/GHSA-84g9-w2xq-vcv6 (CVE-2026-53663)
- https://github.com/advisories/GHSA-337j-9hxr-rhxg (CVE-2026-53666)
- https://github.com/advisories/GHSA-chx6-hx7r-mcp5 (CVE-2026-55685)
- https://github.com/advisories/GHSA-h8fp-f39c-q6mh (CVE-2026-53667)
- https://github.com/advisories/GHSA-jjmj-jmhj-qwj2 (CVE-2026-53668)
- https://github.com/advisories/GHSA-wrjc-x8rr-h8h6 (CVE-2026-53669)
- https://github.com/advisories/GHSA-qwww-vcr4-c8h2 (no CVE)
- https://github.com/advisories/GHSA-2rq8-3rm6-2w8f (CVE-2026-139995)
- https://github.com/advisories/GHSA-qhgm-jj2j-75wj (CVE-2026-139996)
- https://github.com/advisories/GHSA-7m2v-44vx-v55w (CVE-2026-139997)
- https://github.com/advisories/GHSA-x8j4-g9rr-8j87 (CVE-2026-139998)
- https://github.com/advisories/GHSA-8wpx-2pj4-ggvx (CVE-2026-139999)
- https://github.com/advisories/GHSA-mjj8-rxh9-q8f5 (CVE-2026-139994)
Sibling packages (noted, not rows): https://github.com/advisories/GHSA-9583-h5hc-x8cw (@react-router/node, CVE-2025-61686), https://github.com/advisories/GHSA-4q56-crqp-v477 (@react-router/express, CVE-2025-31137).
Severity, CVSS vectors, affected ranges and fixed versions from each record's `database_specific.severity`, `severity[]` and `affected[].ranges`.
- npm registry: https://registry.npmjs.org/react-router (latest 8.5.3, version-7 7.18.7, version-6 6.30.6; release dates from `time`)
- Upstream changelogs: https://raw.githubusercontent.com/remix-run/react-router/main/packages/react-router/CHANGELOG.md and https://raw.githubusercontent.com/remix-run/react-router/v6/packages/react-router/CHANGELOG.md (6.30.5: double-slash normalization fix for `useNavigate`; no CVE named)

## mongoose (npm)
GHSA records (github-reviewed/2026/11, /12):
- https://github.com/advisories/GHSA-pcrw-h46h-c93h (CVE-2026-125120)
- https://github.com/advisories/GHSA-8332-j7wj-wjw4 (CVE-2026-125117)
- https://github.com/advisories/GHSA-gg4r-jv3p-qx3c (CVE-2026-125119)
- https://github.com/advisories/GHSA-6972-9mcm-vhwj (CVE-2026-125118)
- https://github.com/advisories/GHSA-wr5m-5jph-8m96 (CVE-2026-125116)
- https://github.com/advisories/GHSA-rxm2-55pg-68q6 (CVE-2026-142608)
- https://github.com/advisories/GHSA-25v4-hrwm-qj9f (CVE-2026-142595)
- https://github.com/advisories/GHSA-xfcm-rmv3-crmq (CVE-2026-142596)
- npm registry: https://registry.npmjs.org/mongoose (latest 9.13.2, 8x 8.24.12, 7x 7.8.14, 6x 6.13.13, 5x 5.13.23 dated 2024-12-17)

## Blocked / not used
- https://api.npmjs.org/downloads/point/last-week/<pkg>: HTTP 403 from the egress proxy; download counts not refreshed.

## Lint finding (not fixed this pass)
- wiki/index.md npm section: 33 `[[npm/...]]` entries have no page file (for example underscore, dayjs, pg, socket.io, vm2) and 35 npm page files had no master-index entry (react-router added this pass; still missing include dompurify, undici, js-yaml, postcss, vue). The "npm (94)" header matches the file count but not the entry list.
