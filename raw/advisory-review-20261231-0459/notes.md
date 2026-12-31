# Advisory review 2026-12-31 04:59 UTC (notes)

Packages: npm `ws` (update, +4 GHSA), npm `tar` (update, +15 GHSA).

## Selection
- CISA KEV catalog 2026.12.30: 2026-12-30 additions (Trellix HX, VMware vCenter, PaperCut) are commercial products outside KB ecosystems. 2026-12-29 Nu.Validator handled in the 2026-12-30 pass.
- github/advisory-database sparse clone (HEAD commit 2026-12-31 03:34 UTC), GitHub-reviewed records published 2026-12-29 to 2026-12-31 by package: node-forge 23 (done 2026-12-30), tar 17 affected entries / 15 advisories, ws 16 affected entries / 4 advisories.
- WebSearch for the past week's open source advisories: newest results 2026-12-22 (Vite CVE-2026-140097, httpd 2.4.72), both already in the KB.

## URLs consulted
- https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
- https://github.com/github/advisory-database (sparse clone, advisories/github-reviewed/2026)
- https://registry.npmjs.org/ws (latest 8.23.4; 5.2.9/6.2.8/7.5.15/8.23.2 on 2026-12-09; 5.2.10/6.2.9/7.5.16/8.23.4 on 2026-12-18)
- https://registry.npmjs.org/tar (latest 8.2.3, 2026-12-28; 8.2.2 2026-12-27; legacy tags v3 3.2.3, v4 4.4.19, v5 5.0.11)
- ws: https://github.com/advisories/GHSA-rx28-c24h-x234 , GHSA-w7p6-25gg-jppr , GHSA-8862-65x6-997w , GHSA-25qv-j4h4-x525 (each also cites https://github.com/websockets/ws/security/advisories/<id>)
- tar: GHSA-q6pp-gp3x-fc7h, GHSA-qxp6-2fh7-hvwj, GHSA-4fq2-59rh-c7cw, GHSA-fv35-hr65-fh5c, GHSA-5vw7-xqq4-x9hg, GHSA-qm2x-gh7j-rqqf, GHSA-5mp5-f8vr-fwgg, GHSA-8282-h5g3-523j, GHSA-844h-fxvq-x544, GHSA-p4w4-63wp-74wq, GHSA-2h56-6pjq-xv8m, GHSA-9pfw-68pj-348w, GHSA-hjrx-998g-jwmr, GHSA-q375-c72j-q2hj, GHSA-h4px-73qx-fmc4 (all at https://github.com/advisories/<id>)
- WebSearch "open source vulnerability advisory December 29 2026 ..." (aggregator results only; not used as row sources)

## Not done
- Download counts not refreshed (api.npmjs.org blocked per CLAUDE.md).
- Leads carried: npm html-minifier / html-minifier-terser (8-9 records each), glob (6), minimatch (5), mongoose (4), js-yaml (2), RubyGems puma (5, no Ruby ecosystem), OpenTelemetry-Go OTLP exporters, Rust smallvec / brotlic-sys, Go andybalholm/brotli, Maven brotli4j.
