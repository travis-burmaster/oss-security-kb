# Advisory review 2026-12-09 04:59 UTC

Packages: npm `tar` (update), npm `mongodb` (new page), npm `vue-i18n` (new page).

## Selection
- CISA KEV catalog 2026.12.08: entries added since 2026-12-04 are Microsoft Exchange CVE-2026-145693, Azure APIM CVE-2026-139934, PingIDM CVE-2026-80325 / -80326. None in a KB package.
  - https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
- GitHub-reviewed advisories published since 2026-12-04 12:00 UTC, counted by package from a sparse shallow clone of github/advisory-database (HEAD 2026-12-09 00:56 UTC):
  - https://github.com/github/advisory-database (git clone --depth 1 --filter=blob:none --sparse; sparse-checkout advisories/github-reviewed)
  - Leads chosen: tar (3 new High, carried from 2026-12-08), mongodb (2 new incl. Critical, no page), vue-i18n (4 new, no page, carried from 2026-12-07).
  - Not taken: django-cms (19), @wbce-d9/* (Directus 9 fork), terragrunt (3), portainer (3), dompurify backlog, node-forge, http-proxy-middleware.
- No web search run this pass; KEV and the advisory database clone gave no in-scope exploited-in-the-wild lead.

## tar (npm)
- https://github.com/advisories/GHSA-9239-v992-p74f (CVE-2026-140229, published 2026-12-05)
- https://github.com/advisories/GHSA-343g-5v7x-x325 (CVE-2026-140118, published 2026-12-07)
- https://github.com/advisories/GHSA-5qxq-cgm8-6j7r (CVE-2026-140119, published 2026-12-07)
- https://registry.npmjs.org/tar (latest 8.1.5 on 2026-12-07; latest 7.x 7.5.24)

## mongodb (npm)
- https://github.com/advisories/GHSA-qmhq-mh7j-xr7c (CVE-2026-126837, Critical, published 2026-12-08)
- https://github.com/advisories/GHSA-77w5-j825-v4qm (CVE-2026-119179, High, published 2026-12-08)
- https://github.com/advisories/GHSA-vxvm-qww3-2fh7 (CVE-2021-32050)
- https://github.com/advisories/GHSA-mh5c-679w-hh4r
- https://registry.npmjs.org/mongodb (7.8.0 2026-10-30, 6.22.0 2026-11-03, latest 7.10.0 2026-12-03)
- https://registry.npmjs.org/mongoose (latest per line pins: 9.13.3 ~7.9, 8.24.13 ~6.20.0, 7.8.15 5.9.2, 6.13.14 4.17.2)
- https://raw.githubusercontent.com/mongodb/node-mongodb-native/main/SECURITY.md (HTTP 404)

## vue-i18n (npm)
- https://github.com/advisories/GHSA-7356-3q55-jvxm (CVE-2026-144407)
- https://github.com/advisories/GHSA-9qc3-h48f-7h96 (CVE-2026-144408)
- https://github.com/advisories/GHSA-786j-gfwp-vhm5 (CVE-2026-144406)
- https://github.com/advisories/GHSA-mp7h-j8pr-w35w (CVE-2026-144409)
- https://github.com/advisories/GHSA-83rm-6c8r-g728 (CVE-2026-118257)
- https://github.com/advisories/GHSA-8rc2-428q-7ww3 (CVE-2026-118256)
- https://github.com/advisories/GHSA-x8qp-wqqm-57ph (CVE-2025-53892)
- https://github.com/advisories/GHSA-p2ph-7g93-hw3m (CVE-2025-27597)
- https://github.com/advisories/GHSA-9r9m-ffp6-9x4v (CVE-2024-52809)
- https://github.com/advisories/GHSA-hjwq-mjwj-4x6c (CVE-2024-52810)
- GHSA-473g-cvf6-mfxj: cited in GHSA-7356-3q55-jvxm, not in the advisory database clone; `gh api` code search returned 0 hits.
- https://registry.npmjs.org/vue-i18n (dist-tags: latest 11.4.27, stable 11.1.10, legacy9 9.14.5, legacy10 10.0.8, legacy 8.28.2, next 12.0.0-alpha.18)
- https://raw.githubusercontent.com/intlify/vue-i18n/master/SECURITY.md

## Environment
- git push via session proxy: works. `gh api` REST code search: works.
- api.npmjs.org download counts not attempted (documented as blocked 2026-12-05).
