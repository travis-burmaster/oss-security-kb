# Advisory review 2026-12-12 (run started 04:59 UTC)

## Target selection
- CISA KEV catalog 2026.12.10 (released 2026-12-10 20:48 UTC): https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
  - No entries added after the 2026-12-11 pass. Entries added 2026-12-09 / 12-10 in or near KB ecosystems: CVE-2026-52910 (Linux kernel, mapped 2026-12-11), CVE-2026-142748 (.NET Framework, Windows-only legacy framework, not mapped). Others (TeamCity, FortiAnalyzer, PAN-OS, Windows, WhatsApp, F5, Cisco) are outside the KB.
  - CVE-2026-111497 (Google Brotli, added 2026-10-27, due 2026-11-10) is also the .NET advisory GHSA-p3jp-9v83-76w9.
- Sparse shallow clone of github/advisory-database (advisories/github-reviewed/2025 and 2026), HEAD commit 2026-12-12 03:35 UTC. Counted reviewed advisories published since 2026-12-10 12:00 UTC. Largest in-scope batch: the 2026-12 .NET security release (`Microsoft.NETCore.App.Runtime.*`, `Microsoft.AspNetCore.App.Runtime.*`, MsQuic). The .NET runtime had no KB page and had been a lead since 2026-12-10. Existing-page match: npm mongodb (CVE-2026-126835, published 2026-12-10 23:11 UTC).

## NuGet Microsoft.NETCore.App.Runtime.* (new page)
- 30 non-withdrawn GHSA records naming `Microsoft.NETCore.App.Runtime.*`, read as raw JSON from the clone (paths advisories/github-reviewed/2026/<MM>/<GHSA>/<GHSA>.json):
  - 2026-06: GHSA-7q4v-2mr6-5gpx
  - 2026-08: GHSA-9mr8-pwpw-3j2w, GHSA-c494-m2fq-59mx, GHSA-m93f-wj8c-rp8p, GHSA-r6mh-95jw-g7qg
  - 2026-10: GHSA-2j93-m82w-73j2, GHSA-3rxq-g8rj-r2cf, GHSA-4mpw-cpwj-hxxj, GHSA-87vj-4hqv-22p9, GHSA-fqpq-cx42-9jmm, GHSA-mc4q-93x5-f6hj, GHSA-w6wh-p4g7-mpj2, GHSA-wxxw-5cvc-53j7
  - 2026-11: GHSA-3cgx-w6gm-fqrx, GHSA-3g4v-f5gv-c7xf, GHSA-cpw3-h88j-9f6x, GHSA-fpxj-5c99-g7vj, GHSA-p3jp-9v83-76w9, GHSA-r8h3-p8p6-ggp7, GHSA-x8x8-p968-x646, GHSA-xf35-v9jh-g65w
  - 2026-12: GHSA-f3q6-ghr7-mw27, GHSA-g8h8-gjm6-rcx9, GHSA-h75v-rcgg-854x, GHSA-jhxf-6qff-p2jg, GHSA-jwwr-vjj5-fwh3, GHSA-mr7c-36pq-2g89, GHSA-qq45-j3hf-6c4j, GHSA-v6gj-8rrw-2vg5, GHSA-xgmw-vgg5-rr4v
  - Withdrawn duplicates excluded: GHSA-39p4-2p2x-j2pr, GHSA-6267-rq38-8fxf, GHSA-7rv9-x6r7-hp7m, GHSA-fw62-xhrf-f94v, GHSA-g4r6-w5jw-q3j6, GHSA-h489-v54c-63f6, GHSA-qfp8-2jpp-4qjr, GHSA-w737-pmgx-657x, GHSA-xfq5-5vpx-pmm3, plus November duplicates GHSA-6rff-vv3p-7mrw, GHSA-cfv6-4v53-fff6, GHSA-cjjx-gv54-83qh, GHSA-hm4p-mv9w-4w8f, GHSA-mqcg-252r-5fj7
  - No 2025 GHSA record names `Microsoft.NETCore.App.Runtime.*`.
- MsQuic upstream records: GHSA-4jrm-58g5-fxfv (CVE-2026-135352), GHSA-cq3q-3qc2-2cpx (CVE-2026-139922); both fixed in NuGet microsoft.native.quic.msquic.* 2.5.14 / 2.6.5. References cite https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135352 and dotnet/announcements#535 / #536 (not fetched).
- https://raw.githubusercontent.com/dotnet/core/main/release-notes/releases-index.json (11.0 and 10.0 active, latest 11.0.1 / 10.0.16 released 2026-12-08; 9.0 and 8.0 eol 2026-11-10, last 9.0.23 / 8.0.34)
- https://api.nuget.org/v3-flatcontainer/microsoft.netcore.app.runtime.linux-x64/index.json (11.0.1 listed)
- CVSS base scores computed locally from the GHSA CVSS 3.1 vectors where the record gave only a vector.

## npm mongodb (update)
- https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/12/GHSA-c5cf-gf4q-92vj/GHSA-c5cf-gf4q-92vj.json (CVE-2026-126835, Moderate, range 6.7.0 to <7.9.0; references NODE-7887 and commit 9b7f1176)
- https://registry.npmjs.org/mongodb (dist-tags latest 7.10.0, 6x 6.22.0, 5x 5.9.2, 4x 4.17.2; 7.9.0 published 2026-11-12)

## Web search
- Not used this pass; KEV plus the advisory-database clone gave the week's leads.

## Leads not taken
- NuGet Microsoft.AspNetCore.App.Runtime.* (6 advisories in the 2026-12 batch incl. CVE-2026-133289 High, CVE-2026-136581), Microsoft.Extensions.Identity.Core (3 High)
- NuGet microsoft.native.quic.msquic.* (2 advisories, could get its own page)
- Go akuity/kargo (3 Critical), Go kubeflow/hub (Critical), npm @convex-dev/auth (Critical), Packagist spiral/framework (Critical, no Packagist ecosystem), npm @wbce-d9/directus9 (9), PyPI bracex (3 High), NuGet CliInvoke (6 High)
