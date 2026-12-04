# Advisory review 2026-12-04 (run started 04:59 UTC)

## Lead selection
- CISA KEV catalog 2026.11.30 (https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json): no additions since 2026-11-30. No tar, cross-spawn or ws entry.
- Web search ("open source security advisory vulnerability December 2026"; "CVE-2026 critical vulnerability patched this week npm OR PyPI OR Go OR Rust OR Java"): IBM bundle bulletins and undated roundups; no confirmed new lead.
- github/advisory-database sparse shallow clone (https://github.com/github/advisory-database, `advisories/github-reviewed/2025` and `/2026`), HEAD 2026-12-04 03:36:48 UTC. Listed every reviewed advisory published 2026-11-27 or later (212). In-scope hits on existing KB pages: npm `tar` (20 records 2026-12-01/02), npm `cross-spawn` (2, one Critical), npm `ws` (1). Taken: tar, cross-spawn, ws.
- Leads not taken (existing npm pages with new 2026-12 records): react-router (6), minimatch (3), node-forge (2), http-proxy-middleware (2), dompurify (2 plus 1 duplicate), mongoose (3), vite (1, beta only), glob (1). Also Go `github.com/pion/dtls` (2 Critical) and Maven http4s (no KB pages).

## tar (npm)
- GHSA records (github/advisory-database clone, github-reviewed/2026/06, /07, /12):
  GHSA-vmf3-w455-68vh, GHSA-23hp-3jrh-7fpw, GHSA-8x88-c5mf-7j5w, GHSA-gvwx-54wh-qm9j, GHSA-w8wr-v893-vjvp, GHSA-r292-9mhp-454m,
  GHSA-25mm-r35j-6hgm, GHSA-3wwj-8j6r-q339, GHSA-4pf9-5fpx-xmr6, GHSA-6wwr-g865-f46r, GHSA-72fp-85cc-g945, GHSA-7c32-79xj-j3jp,
  GHSA-98v3-7xjr-fg83, GHSA-9hmx-4f52-v64x, GHSA-ffhw-4r4q-5cwv, GHSA-gvrf-jx37-rjv5, GHSA-hqgx-p3r3-2cfg, GHSA-jmj2-9c5q-vw73,
  GHSA-mhqm-9wj8-w7r4, GHSA-mpg7-vg3p-wc3m, GHSA-p96f-8xj2-g85p, GHSA-ph3c-p786-j4rp, GHSA-qv2w-fc3h-pm27, GHSA-rgjp-p5j7-w36x,
  GHSA-wpwg-r92p-fjjh, GHSA-xm6h-2993-3ch9
  Fixed versions and introduced versions taken from each record's `affected[].ranges`. References point to node-tar commits 23b3681, f351e5b, 73b352e, da66090, de87900, 6b815b7 and releases v8.0.0, v8.0.2, v7.5.24.
- npm registry: https://registry.npmjs.org/tar (latest 8.1.2; 8.0.0 published 2026-11-28; 7.5.24 2026-11-26; engines node >=22 for 8.0.0)
- Upstream changelog: https://raw.githubusercontent.com/isaacs/node-tar/main/CHANGELOG.md (8.0 breaking changes; no statement on 7.x backports)

## cross-spawn (npm)
- GHSA-ghv9-86vm-4v8m (CVE-2026-137199, Critical, published 2026-12-01) and GHSA-m6qr-m48x-3xhh (CVE-2026-137198, High, published 2026-12-04), github-reviewed/2026/12; fixed 7.1.0 / 6.0.7.
- npm registry: https://registry.npmjs.org/cross-spawn (latest 8.0.0 2026-11-29; 7x 7.1.2; 6x 6.0.10; 7.1.0 and 6.0.7 2026-11-28)
- Upstream changelog: https://raw.githubusercontent.com/moxystudio/node-cross-spawn/master/CHANGELOG.md (8.0.0 requires Node.js 22.13+)

## ws (npm)
- GHSA-58qx-3vcg-4xpx (CVE-2026-45736), GHSA-96hv-2xvq-fx4p (CVE-2026-48779), GHSA-37g9-w4hg-h9qr (CVE-2026-140009), github-reviewed/2026/05, /06, /12.
- npm registry: https://registry.npmjs.org/ws (latest 8.23.1; 8.23.0 / 7.5.14 / 6.2.7 / 5.2.8 published 2026-11-12)

## Blocked / not used
- https://api.npmjs.org/downloads/point/last-week/<pkg> returned an empty body for tar, cross-spawn and ws; download counts left at earlier values and marked not refreshed.
- OSV not used.
