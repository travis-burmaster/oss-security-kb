# Advisory review 2026-12-30 04:59 UTC — evidence

Pass: nightly maintenance (scheduled). Targets: nu.validator / vnu-jar (new page, CISA KEV), node-forge (update).

## Selection
- CISA KEV catalog 2026.12.29 (released 2026-12-29T17:48Z): https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
  - Added 2026-12-29: CVE-2026-161211 (Validator Nu.Validator, due 2027-01-01, forensicTriage Yes, ransomware Unknown), CVE-2026-52728 (pluginsGLPI GenericObject), CVE-2020-15175 (GLPI), CVE-2026-149358 (CAREL boss). Only Nu.Validator is in a KB ecosystem (Maven / npm).
- github/advisory-database sparse clone (`advisories/github-reviewed/2026/12`, `advisories/unreviewed/2026/12`), HEAD commit 2026-12-30T03:36:49Z: https://github.com/github/advisory-database
  - GitHub-reviewed records published since 2026-12-28 04:00 UTC by KB package: node-forge 30 (23 after the 2026-12-29 pass), npm tar 15, mongoose 1, minimatch 1, ua-parser-js pro packages 1, Rust smallvec 1, OpenTelemetry-Go OTLP exporters 2.

## nu.validator:validator / vnu-jar
- GHSA-h42g-x9f9-rgvr (CVE-2026-161211): https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/12/GHSA-h42g-x9f9-rgvr/GHSA-h42g-x9f9-rgvr.json (via sparse clone)
  - Upstream: https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr
  - Fix commits cited: cf8fa88594121556003c3cd852aab6e014b925c1, d604c23c94a5430b094d41c2497657cb58ce3671, f180e4c48fecf49e4d19f5d87a5f93d16fc4abba; release https://github.com/validator/validator/releases/tag/26.12.22
- GHSA-fccg-7w3p-w66f (CVE-2025-15104): https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/01/GHSA-fccg-7w3p-w66f/GHSA-fccg-7w3p-w66f.json ; Fluid Attacks: https://fluidattacks.com/advisories/europe (not fetched)
- CVE records (cvelistV5):
  - https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/161xxx/CVE-2026-161211.json (GitHub_M, published 2026-12-28T21:11Z, CVSS 3.1 9.8, affected < 26.12.22 for validator, nu.validator, vnu-jar; CISA ADP SSVC Exploitation active, KEV 2026-12-29)
  - https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2025/15xxx/CVE-2025-15104.json (Fluid Attacks, published 2026-01-16, CVSS 4.0 6.9; CISA ADP SSVC Exploitation poc)
- `gh api -X GET search/code` queries in repo:github/advisory-database: `"vnu-jar"`, `"nu.validator"`, `"validator/validator"` (only the two records above)
- npm registry: https://registry.npmjs.org/vnu-jar (latest 26.12.22 published 2026-12-22T09:44Z; next 21.7.12; MIT)
- Maven Central: https://repo1.maven.org/maven2/nu/validator/validator/maven-metadata.xml (latest/release 26.12.22, lastUpdated 20261222112806); directory listing https://repo1.maven.org/maven2/nu/validator/validator/26.12.22/ returned HTTP 429
- Upstream README: https://raw.githubusercontent.com/validator/validator/main/README.md (caution banner: upgrade self-hosted service to 26.12.22); SECURITY.md and CHANGELOG.md returned 404
- Tags: `git ls-remote --tags https://github.com/validator/validator`

## node-forge (23 records added)
All via the sparse clone, path advisories/github-reviewed/2026/12/<id>/<id>.json, each with an upstream https://github.com/digitalbazaar/forge/security/advisories/<id>:
GHSA-7v6x-962f-pq9p, GHSA-wh4r-fjr5-fj52, GHSA-54mv-5qqw-jjmg, GHSA-6jp5-wpxx-g65c, GHSA-fmgx-xj44-xhxr, GHSA-6pgf-8pq2-6hv6, GHSA-hvfg-x766-5wj9, GHSA-4f2g-8g52-xpr2, GHSA-3749-gxg9-4qm7, GHSA-m29p-c7xq-xwj3, GHSA-g43v-85q5-vxpx, GHSA-v534-89xw-5wvm, GHSA-gf9w-p28v-g2cc, GHSA-w9q8-q27m-pgqx, GHSA-fx9c-v7fv-x2gr, GHSA-7748-3pxh-4r6r, GHSA-mvv2-m5qf-cfcc, GHSA-x728-49rf-gm68, GHSA-c2f4-jhh5-6jxf, GHSA-2c5r-wgj8-9fr5, GHSA-2j99-9xr9-8qvj, GHSA-c8g7-6j84-27x3, GHSA-ch2x-r546-f75q
- Severity: 12 High, 7 Moderate, 4 Low. Fixed: 16 in 1.4.5, 5 in 1.4.6, 2 in 1.5.0.
- npm registry: https://registry.npmjs.org/node-forge (latest 1.6.0; 1.4.5 2026-12-14, 1.4.6 2026-12-27T03:01Z, 1.5.0 2026-12-27T18:29Z, 1.6.0 2026-12-29T00:21Z)

## Environment
- git push and `gh api` REST worked; OSV.dev not used.
