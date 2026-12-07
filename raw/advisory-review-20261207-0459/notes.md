# Advisory review 2026-12-07 — evidence

Run started 2026-12-07 04:59 UTC. Public-information-only pass.

## Lead selection
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.04, unchanged since the 2026-12-06 pass; no in-scope entries)
- WebSearch "open source security advisory CVE December 2026": only undated IBM Support bulletins (for example https://www.ibm.com/support/pages/node/7297409); no confirmed new in-scope lead.
- Sparse shallow clone of https://github.com/github/advisory-database (advisories/github-reviewed/2017–2026), HEAD commit 2026-12-07 03:37 UTC. Counted GitHub-reviewed records published since 2026-11-25 by package. Highest-impact packages in KB ecosystems with no page: PyPI filelock (31 new), npm websocket-driver (8 new). Others with no page or not taken: npm vue-i18n / @intlify/* (15), Maven http4s (4), npm engine.io (2), isomorphic-git (2); Packagist symfony / laravel and RubyGems rack / addressable are outside the KB's ecosystems.

## npm websocket-driver
- GHSA records (github/advisory-database clone): GHSA-xv26-6w52-cph6, GHSA-mp7j-qc5w-4988, GHSA-v36f-rjg3-3v46, GHSA-c4gv-fww2-jp3r, GHSA-9g4r-f5gq-qjrr, GHSA-7487-9gcw-9w8w, GHSA-v674-7268-hvqh, GHSA-j7r2-xppq-m353, GHSA-pgmr-8h6h-x8vv, GHSA-mxfr-rg9v-vp3c
- https://registry.npmjs.org/websocket-driver (latest 0.8.3; release dates 0.7.4 2020-05-22, 0.7.5 2026-06-04, 0.8.0 2026-11-16, 0.8.1 2026-11-26, 0.8.2 2026-11-28, 0.8.3 2026-12-01)
- https://raw.githubusercontent.com/faye/websocket-driver-node/main/CHANGELOG.md
- https://raw.githubusercontent.com/faye/websocket-driver-node/main/SECURITY.md and /master/SECURITY.md (HTTP 404)
- https://registry.npmjs.org/faye-websocket/latest (0.12.0, websocket-driver >=0.8.0)
- https://registry.npmjs.org/sockjs/latest and https://registry.npmjs.org/sockjs (0.3.24, websocket-driver ^0.7.4, modified 2023-02-07)
- https://registry.npmjs.org/webpack-dev-server (4.15.2 and 5.2.7 depend on sockjs ^0.3.24; 6.2.0 does not)
- Ruby gem advisories seen but not mapped (RubyGems out of scope): GHSA-pf93-24xc-xgxc, GHSA-5qm2-87xf-x3ff, GHSA-7c6x-34q5-4g2j, GHSA-q3c8-h5pg-2836, GHSA-xr87-hm5c-qpwp, GHSA-2x63-gw47-w4mm, GHSA-33ph-fccm-39pj, GHSA-8j3g-f24p-4mpw, GHSA-ghhp-3qvg-889p

## PyPI filelock
- 51 GHSA records for PyPI filelock in the github/advisory-database clone (IDs listed in wiki/python/filelock.md), published 2025-12-16 to 2026-12-04.
- https://pypi.org/pypi/filelock/json (latest 4.3.3, 2026-12-04; release dates and requires_python per release)
- https://raw.githubusercontent.com/tox-dev/filelock/main/.github/SECURITY.md
- https://pypi.org/pypi/virtualenv/json, https://pypi.org/pypi/tox/json, https://pypi.org/pypi/huggingface-hub/json (filelock requirement ranges)

## Blocked / not used
- api.npmjs.org downloads API and pypistats.org: not retried (documented as blocked); download counts left unknown.
- api.osv.dev: not used.
