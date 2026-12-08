# Advisory review 2026-12-08 — evidence

Run started 2026-12-08 04:59 UTC. Public-information-only pass.

## Lead selection
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.07). Additions since 2026-11-28: Microsoft Exchange CVE-2026-145693, Azure APIM CVE-2026-139934, PingIDM CVE-2026-80325 / -80326, Acronis Backup CVE-2026-87887, TYPO3 CVE-2026-125160, Rejetto HFS CVE-2026-61500. None maps to a KB package. No nginx, minimatch or glob CVE in the catalog.
- WebSearch "open source vulnerability advisory December 2026" (extended): aggregator results named OpenSSL 2026-12-01 (already mapped 2026-12-02), Django 7 CVEs (mapped 2026-12-03), nginx HTTP/2 CVE-2026-123007 / -123633 (mapped 2026-11-19), Apache Roller 6.1.8, OFFIS DCMTK, Veeam, Acronis, OpenStack Ironic. Aggregator pages were not used as sources for any row.
- nginx upstream changelog check found one CVE newer than the KB page (CVE-2026-132779, 1.31.10 / 1.30.8, 2026-11-23).
- PHP (php-src PHP-8.5 / PHP-8.4 NEWS) and Apache httpd (2.4.x CHANGES) checked: no released CVE fixes newer than the KB pages (PHP 8.5.14 / 8.4.29 sections dated 17 Dec 2026 list no CVEs yet; httpd 2.4.72 unreleased).
- Sparse shallow clone of https://github.com/github/advisory-database (advisories/github-reviewed/2025–2026, unreviewed/2026/11–12), HEAD commit 2026-12-08 03:37 UTC. Matched GitHub-reviewed records published since 2026-11-20 against existing KB pages; unmapped advisories found on npm minimatch (4 Dec + 1 Oct), glob (2 Dec + 1 Oct), tar (3 published 2026-12-05 / 12-07), dompurify (3), node-forge (2), http-proxy-middleware (2), vite (1), cross-spawn (1, CVE-2026-137197). Took minimatch and glob.

## Linux nginx
- https://raw.githubusercontent.com/nginx/nginx/master/docs/xml/nginx/changes.xml (1.31.10, 2026-11-23: CVE-2026-132779)
- https://raw.githubusercontent.com/nginx/nginx/stable-1.30/docs/xml/nginx/changes.xml (1.30.8, 2026-11-23: CVE-2026-132779)
- https://raw.githubusercontent.com/nginx/nginx/stable-1.28/docs/xml/nginx/changes.xml (no new entry since 1.28.3)
- GHSA-8jpx-4j5j-qwfq (advisories/unreviewed/2026/11), published 2026-11-23, CVSS 3.1 AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L (5.3), CWE-835, references F5 K000163947, NVD, debian-lts-announce 2026/12/msg00004
- Other nginx-named records published since 2026-11-19, excluded as different products: GHSA-8jhr-f77v-489f (NGINX Unit / FreeUnit, CVE-2026-144468), GHSA-q6cp-77cr-6x4f (OpenResty stream-lua-nginx-module, CVE-2026-136412), GHSA-2v4j-rx5v-ph57 (Nginx UI, CVE-2026-144962), GHSA-hc32-qcc6-69p6 (Nginx Proxy Manager, CVE-2026-142294)

## npm minimatch
- GHSA records: GHSA-3924-r96c-gp9w (CVE-2026-141514), GHSA-cf2h-pxjq-68xw (CVE-2026-140008), GHSA-hqmv-qgp3-jx75 (CVE-2026-140007), GHSA-c859-jr93-m5j4 (CVE-2026-140006), GHSA-g3hv-75wg-m249 (CVE-2026-118764); severity labels rechecked for GHSA-3ppc-4f35-3m26 and GHSA-7r86-cg39-jmmj (both now HIGH)
- https://registry.npmjs.org/minimatch (latest 11.0.11, 2026-12-07; 11.0.0 2026-10-27 through 11.0.11 release dates; legacy dist-tags)

## npm glob
- GHSA records: GHSA-c6wh-w8c3-cv3g (CVE-2026-144291), GHSA-qxr8-q827-836c (CVE-2026-137196), GHSA-3g3m-2fjr-6pw4 (CVE-2026-118773)
- https://registry.npmjs.org/glob (latest 15.0.2, 2026-12-06; 14.0.6 2026-11-12; 13.0.7 2026-11-06; minimatch dependency ranges for 10.5.0, 13.0.7, 14.0.8, 15.0.2)

## Blocked / not used
- api.npmjs.org downloads API: HTTP 403 from the egress proxy (rechecked); download counts left at their earlier dated values.
- api.osv.dev, nginx.org, my.f5.com, NVD: not used (documented as blocked).
