# Advisory review 2026-12-13 (run started 04:59 UTC)

## Target selection
- CISA KEV catalog 2026.12.11 (released 2026-12-11 20:18 UTC): https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
  - New since the 2026-12-12 pass: CVE-2026-140097 (Vite, added 2026-12-11, due 2026-12-14, forensicTriage "Yes", ransomware "Unknown"; notes cite https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7). KB page npm/vite last updated 2026-04-23, so this was the top priority.
  - Also added 2026-12-10 / 12-11, outside the KB's ecosystems: JetBrains TeamCity CVE-2026-136858, Fortinet FortiAnalyzer/FortiManager CVE-2026-147577, PAN-OS CVE-2026-0342, Microsoft Windows CVE-2026-105519.
- Sparse shallow clone of github/advisory-database (advisories/github-reviewed/2025, 2026; unreviewed/2026/11, 12), HEAD commit 2026-12-13 03:35 UTC.
- Second target: NuGet `Microsoft.AspNetCore.App.Runtime.*` (no page; carried as a lead since 2026-12-10).
- Web search: not used; the KEV catalog gave this week's highest-priority lead.

## npm vite (update)
- CVE record (CNA GitHub_M plus CISA ADP Vulnrichment SSVC "Exploitation: active, Automatable: yes, Technical Impact: total" and KEV container): https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/140xxx/CVE-2026-140097.json
  - Published 2026-11-30, updated 2026-12-12. CVSS 4.0 9.1 Critical. Affected: vite >=4.0.0 <6.4.6, >=7.0.0 <7.3.8, >=8.0.0 <8.1.7, >=8.2.0 <8.2.5, >=8.3.0 <8.3.7; vite-plus <1.5.1.
  - References listed (not fetched; github.com HTML blocked): GHSA-p4f5-76q4-ffq7 repository advisory, vitejs/vite PRs #24043, #24044, commits 4b42910, 517affb, 8ef8a1b, e5f23b6, release tags v6.4.6, v7.3.8, v8.1.7, v8.2.5, v8.3.7.
  - GHSA-p4f5-76q4-ffq7 is not in the github/advisory-database clone (reviewed or unreviewed) as of 2026-12-13 03:35 UTC.
- GHSA records naming npm `vite` not previously on the page (raw JSON from the clone, advisories/github-reviewed/2026/<MM>/<GHSA>/<GHSA>.json):
  - 2026-06: GHSA-c27g-q93r-2cwf (CVE-2024-52011), GHSA-fx2h-pf6j-xcff (CVE-2026-53571), GHSA-v6wh-96g9-6wx3 (CVE-2026-53632)
  - 2026-10: GHSA-587h-7wmj-h5pm (CVE-2026-112942), GHSA-698v-4r3x-3vcv (CVE-2026-112943), GHSA-r825-w8mm-5pxw (CVE-2026-112944), GHSA-9jrq-w75r-8gcw (CVE-2026-112945), GHSA-rq7h-c2jc-7f22 (CVE-2026-112946), GHSA-vfpm-58rq-9qcg (CVE-2026-112947), GHSA-8g5g-mxqh-grgj (CVE-2026-118662)
  - 2026-12: GHSA-qppr-rxr4-jjq2 (CVE-2026-140098)
  - All 2025 GHSA records for vite (9) were already on the page.
- npm registry: https://registry.npmjs.org/vite (dist-tags latest 8.4.2 published 2026-12-08, previous 6.4.6, beta 8.4.0-beta.2; 6.4.6 / 7.3.8 / 8.1.7 / 8.2.6 / 8.3.7 published 2026-11-09; no 8.2.5 version exists on npm)
- https://registry.npmjs.org/vite-plus (latest 1.10.0; 1.5.1 published 2026-11-09)
- Upstream CHANGELOG: https://raw.githubusercontent.com/vitejs/vite/v8.2.6/packages/vite/CHANGELOG.md and https://raw.githubusercontent.com/vitejs/vite/v8.2.5/packages/vite/CHANGELOG.md (8.2.5 and 8.2.6 both dated 2026-11-09; entries list only a Rolldown update, no security note)
- Download count not refreshed (api.npmjs.org blocked).

## NuGet Microsoft.AspNetCore.App.Runtime.* (new page)
- 50 GHSA records name `Microsoft.AspNetCore.App.Runtime.*` in advisories/github-reviewed/2026; 15 are withdrawn duplicates (excluded), 35 mapped:
  - 2026-03: GHSA-4vgm-c2wm-63mw (CVE-2026-26130)
  - 2026-05: GHSA-9v76-4qcc-frgh (CVE-2026-42899)
  - 2026-06: GHSA-f8h2-vmm9-qhj6 (CVE-2026-45591)
  - 2026-07: GHSA-j8gr-8fp3-5q5h (CVE-2026-56170)
  - 2026-10: GHSA-494h-xx7x-5frh (CVE-2026-70183), GHSA-57xr-hfxx-jw5x (CVE-2026-70196), GHSA-f4g7-52wc-p8x7 (CVE-2026-96236), GHSA-fpq8-4vhr-rcxx (CVE-2026-70188), GHSA-mf4x-w4gh-4656 (CVE-2026-70186), GHSA-rv87-ccxw-8ggf (CVE-2026-88092), GHSA-w5qq-qrpp-rf4c (CVE-2026-70181), GHSA-x3vp-85cm-q97r (CVE-2026-70175)
  - 2026-11: GHSA-3893-7fxc-qvff (CVE-2026-114154), GHSA-5h82-77p6-2wp3 (CVE-2026-118748), GHSA-67wp-ghc2-fw2g (CVE-2026-114146), GHSA-6vjv-7wm8-p67r (CVE-2026-114150), GHSA-7phj-vgxq-r67h (CVE-2026-114157), GHSA-8w29-6cjc-h6w4 (CVE-2026-114156), GHSA-m28h-pj36-4364 (CVE-2026-118749), GHSA-r3qf-p3jm-8h4p (CVE-2026-109478), GHSA-wr8v-9x5q-ggcm (CVE-2026-114147), GHSA-x33c-w48q-qrgc (CVE-2026-114149), GHSA-xhj5-c3g8-pfj8 (CVE-2026-109476), GHSA-xw2x-23jm-j582 (CVE-2026-109481)
  - 2026-12: GHSA-33rp-vg57-m8mm (CVE-2026-133297), GHSA-47j5-f64q-w7xc (CVE-2026-136581), GHSA-47mj-p88x-hjwc (CVE-2026-133299), GHSA-7r29-2rcm-vc52 (CVE-2026-136580), GHSA-c35g-x539-955v (CVE-2026-133298), GHSA-c5hg-8685-jpp7 (CVE-2026-133296), GHSA-cxwx-m655-xx65 (CVE-2026-133291), GHSA-fq9x-gv3c-8fxr (CVE-2026-133289), GHSA-rqwp-67g9-2w53 (CVE-2026-136568), GHSA-vq9m-jrff-ch65 (CVE-2026-133302), GHSA-xvjv-g278-r2pg (CVE-2026-136572)
  - Withdrawn duplicates excluded: GHSA-2c5q-xccf-xpv8, GHSA-4xrf-4q5m-xg76, GHSA-74m3-h28h-2hxv, GHSA-8pv9-hr23-qgx9, GHSA-95x6-7hq8-2c37, GHSA-97c7-f925-phq5, GHSA-c827-j3xf-67v6, GHSA-ghr9-49hr-8f6x, GHSA-hg6c-3fv5-jcfr, GHSA-jwq7-6cph-4ww8, GHSA-prp7-g49j-8qgw, GHSA-rxgj-6qxp-g5c4, GHSA-vh8f-65qg-3m8j, GHSA-wrm2-c2h2-4w82, GHSA-x4g3-wr94-5j23
- https://api.nuget.org/v3-flatcontainer/microsoft.aspnetcore.app.runtime.linux-x64/index.json (10.0.16 and 11.0.1 listed)
- KEV check: none of the 35 CVE IDs is in catalog 2026.12.11.
- CVSS 3.1 base scores computed locally from the GHSA vectors; they match the scores in Microsoft's advisory text inside each GHSA record.
- .NET 8 / 9 end of support (2026-11-10) taken from the 2026-12-12 notes (dotnet/core releases-index.json).

## Leads not taken
- NuGet microsoft.native.quic.msquic.* (2 advisories), Microsoft.Extensions.Identity.Core (named in 3 ASP.NET Core records)
- Go akuity/kargo (Critical), Go kubeflow/hub (Critical), npm @convex-dev/auth (Critical), npm @wbce-d9/directus9, PyPI bracex, NuGet CliInvoke
