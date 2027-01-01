# Advisory review 2027-01-01 04:59 UTC (notes)

Packages: npm `js-yaml` (update, +9 GHSA), npm `minimatch` (update, +5 GHSA), npm `glob` (update, +4 GHSA).

## Selection
- CISA KEV catalog 2026.12.31 (released 2026-12-31 16:00 UTC): one addition on 2026-12-31, CVE-2026-160777 (HaloPSA, commercial, outside KB ecosystems). 2026-12-30 additions handled in the 2026-12-31 pass.
- github/advisory-database sparse clone (HEAD commit 2027-01-01 03:40 UTC): no GitHub-reviewed records published after 2026-12-31 00:30 UTC, so nothing newer than the 2026-12-31 pass for priority (a).
- Took carried leads with existing pages under priority (b): minimatch (5 records 2026-12-30 / 12-31), glob (4 records), js-yaml (carried lead named 2 records; a full check against the page found 9 unmapped 2026 records, the page was last mapped 2026-04-20).
- Not web-searched this pass: the 2026-12-31 pass's search returned nothing newer than 2026-12-22, and the advisory-database clone showed no new records since.

## URLs consulted
- https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (none of the 18 CVEs below is listed)
- https://github.com/github/advisory-database (sparse clone, advisories/github-reviewed/2026)
- https://registry.npmjs.org/js-yaml (latest 5.6.2 2026-12-28; v4-legacy 4.3.3 and v3-legacy 3.15.3 2026-12-06; release dates for 3.15.0-3.15.3, 4.2.0-4.3.3, 5.0.0-5.4.1)
- https://registry.npmjs.org/minimatch (latest 11.0.33 2026-12-31; 11.0.11/12/14/23/25 release dates)
- https://registry.npmjs.org/glob (latest 15.0.21 2027-01-01; v14-legacy 14.0.9; dependency ranges for 14.0.9, 15.0.14, 15.0.21)
- js-yaml: https://github.com/advisories/GHSA-2xrw-5p2q-h55j , GHSA-r3ph-w7gj-g6xm , GHSA-2883-xcg3-v3hh , GHSA-5p4m-2wfm-xmqj , GHSA-pm4m-ph32-ghv5 , GHSA-52cp-r559-cp3m , GHSA-g796-fgmg-93mv , GHSA-724g-mxrg-4qvm , GHSA-h67p-54hq-rp68 (each cites https://github.com/nodeca/js-yaml/security/advisories/<id>)
- minimatch: https://github.com/advisories/GHSA-69rp-mmxg-f33g , GHSA-x3pc-7mcg-p4r2 , GHSA-2mvf-44v5-7m6v , GHSA-49wm-jrhm-7jr8 , GHSA-p9q2-3w37-w9wr (each cites https://github.com/isaacs/minimatch/security/advisories/<id>)
- glob: https://github.com/advisories/GHSA-w4g8-mp59-hhc3 , GHSA-ph72-6qx5-m2gq , GHSA-c2rc-mfgr-7g6v , GHSA-hp5p-9wvv-f553 (each cites https://github.com/isaacs/node-glob/security/advisories/<id>)

## Not done
- Download counts not refreshed (api.npmjs.org blocked per CLAUDE.md).
- Leads carried: npm html-minifier / html-minifier-terser (8-9 records each, no page), mongoose (2 unmapped: GHSA-5cx5-32j5-vrmm 2026-12-30, GHSA-5554-xpxf-j3jr 2026-12-09), ua-parser-js (2 unmapped: GHSA-xmcr-vgrj-vxj8, GHSA-9h5v-pfqq-x599), OpenTelemetry-Go OTLP exporters, Rust smallvec / brotlic-sys, Go andybalholm/brotli, Maven brotli4j.
