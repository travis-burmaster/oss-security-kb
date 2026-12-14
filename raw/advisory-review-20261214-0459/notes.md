# Advisory review 2026-12-14 (run started 04:59 UTC)

## Target selection
- CISA KEV catalog 2026.12.11 (released 2026-12-11 20:18 UTC): https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
  - No entry added since the 2026-12-13 pass. Entries added 2026-12-05 to 2026-12-11 in the KB's ecosystems (Vite CVE-2026-140097, Linux kernel CVE-2026-52910) are already mapped. No axios or undici CVE is in the catalog.
- Web search (WebSearch, "open source security advisory December 2026 vulnerability patch"): returned undated IBM Support bulletins and the openwall oss-security 2026/12 index only; no dated lead for this week.
- Sparse shallow clone of github/advisory-database (advisories/github-reviewed/2026), HEAD commit 2026-12-14 03:37 UTC: https://github.com/github/advisory-database
  - Advisories published since 2026-12-11: the in-scope .NET runtime / MsQuic / System.Text.Json records are already on the 2026-12-11 to 12-13 pages; CVE-2026-118738 names only dotnet-debug / dotnet-sos diagnostic tools (no page). The rest are low-download packages (@wbce-d9/directus9, devguard, bracex, convex, kargo).
  - Stale-page scan (KB page vs 2026 GitHub-reviewed records naming the page's package and not cited on the page): pillow 57, next 42, crates tar 36, undici 33, aiohttp 31, axios 31, node-forge 22, pyjwt 20, dompurify 18, tornado 17. Chose axios (~98M weekly downloads) and undici (~80M, Node.js fetch foundation) as the two highest-download stale pages.

## npm axios (update, 31 records)
- npm registry metadata: https://registry.npmjs.org/axios (dist-tags latest 1.22.0, v0x 0.36.0; 1.16.0 2026-05-02, 0.32.0 2026-05-04, 1.18.0 / 0.33.0 2026-06-14, 1.20.0 2026-08-26, 0.34.0 2026-09-16, 1.22.0 2026-12-02)
- GHSA records (raw JSON from the clone, https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/<MM>/<GHSA>/<GHSA>.json) and the repository advisory URLs they reference:
  - GHSA-35jp-ww65-95wh / CVE-2026-44494
  - GHSA-3g43-6gmg-66jw / CVE-2026-44495
  - GHSA-654m-c8p4-x5fp / CVE-2026-44489
  - GHSA-898c-q2cr-xwhg / CVE-2026-44490
  - GHSA-pjwm-pj3p-43mv / CVE-2026-44492
  - GHSA-777c-7fjr-54vf / CVE-2026-44488
  - GHSA-hfxv-24rg-xrqf / CVE-2026-44496
  - GHSA-j5f8-grm9-p9fc / CVE-2026-44486
  - GHSA-p92q-9vqr-4j8v / CVE-2026-44487
  - GHSA-42h9-826w-cgv3 / CVE-2026-67313
  - GHSA-7q8q-rj6j-mhjq / CVE-2026-67319
  - GHSA-f4gw-2p7v-4548 / CVE-2026-67315
  - GHSA-gcfj-64vw-6mp9 / CVE-2026-67320
  - GHSA-hcpx-6fm6-wx23 / CVE-2026-67321
  - GHSA-jqh4-m9w3-8hp9 / CVE-2026-67317
  - GHSA-mmx7-hfxf-jppx / CVE-2026-67316
  - GHSA-mwf2-3pr3-8698 / CVE-2026-67318
  - GHSA-pmv8-rq9r-6j72 / CVE-2026-67312
  - GHSA-xj6q-8x83-jv6g / CVE-2026-67314
  - GHSA-3pq3-5fj3-cg6v / CVE-2026-101898
  - GHSA-44g4-m2mj-wpvx / CVE-2026-101899
  - GHSA-4hqw-qxg8-jxx2 / CVE-2026-101900
  - GHSA-542g-h47m-68v8 / CVE-2026-101901
  - GHSA-9fr6-4gfg-395g / CVE-2026-101902
  - GHSA-c29m-xwm3-cm6r / CVE-2026-101903
  - GHSA-j8rh-479h-cp32 / CVE-2026-101904
  - GHSA-m8m8-qj5v-23w3 / CVE-2026-101905
  - GHSA-mghh-pgcx-3jjj / CVE-2026-101906
  - GHSA-r4gj-5m52-g5wh / CVE-2026-101907
  - GHSA-vh66-26gq-q6x8 / CVE-2026-101908
  - GHSA-x97p-jq2g-jp4f / CVE-2026-101909

## npm undici (update, 33 records)
- npm registry metadata: https://registry.npmjs.org/undici (dist-tags latest 8.14.1, seven 7.30.5, six 6.29.2, five 5.29.0; fixed lines 8.5.0 / 7.28.0 / 6.27.0 2026-06-15, 8.9.0 / 7.29.0 / 6.28.0 2026-07-24, 8.10.2 / 7.29.1 / 6.28.1 2026-09-04, 8.12.2 / 7.30.1 / 6.29.1 2026-10-15)
- GHSA records (same raw path pattern; repository advisories under https://github.com/nodejs/undici/security/advisories/<GHSA>):
  - GHSA-38rv-x7px-6hhq / CVE-2026-9675
  - GHSA-pr7r-676h-xcf6 / CVE-2026-9678
  - GHSA-vmh5-mc38-953g / CVE-2026-9697
  - GHSA-35p6-xmwp-9g52 / CVE-2026-6733
  - GHSA-g8m3-5g58-fq7m / CVE-2026-11525
  - GHSA-hm92-r4w5-c3mj / CVE-2026-6734
  - GHSA-p88m-4jfj-68fv / CVE-2026-9679
  - GHSA-vxpw-j846-p89q / CVE-2026-12151
  - GHSA-4cwx-7wf7-3272 / CVE-2026-13697
  - GHSA-8xcm-r25x-g524 / CVE-2026-16728
  - GHSA-jr45-8vmc-qm54 / CVE-2026-14643
  - GHSA-m8rv-5g2x-5cg5 / CVE-2026-15157
  - GHSA-v3r7-h72x-cjcm / CVE-2026-16729
  - GHSA-3wwx-pv8p-q78v / CVE-2026-85024
  - GHSA-2gqq-gqf2-x968 / CVE-2026-84947
  - GHSA-2jfj-6hjv-fm6j / CVE-2026-84933
  - GHSA-3xpg-4rpp-hhhm / CVE-2026-84890
  - GHSA-8436-99hf-9mmv / CVE-2026-85008
  - GHSA-pmjh-fq2x-6v4x / CVE-2026-18149
  - GHSA-r53p-7pc4-xj5r / CVE-2026-18540
  - GHSA-rfgv-xxqx-mfg5 / CVE-2026-19534
  - GHSA-rx4f-c7p8-82vq / CVE-2026-85014
  - GHSA-vp8m-p9jh-q5pm / CVE-2026-85152
  - GHSA-w293-vg96-wgc3 / CVE-2026-84961
  - GHSA-4qv8-2p9j-2685 / CVE-2026-109924
  - GHSA-f72v-6w45-q472 / CVE-2026-109841
  - GHSA-xjj6-f33q-929c / CVE-2026-109869
  - GHSA-2m5v-pch6-74hx / CVE-2026-109383
  - GHSA-4w7w-5xrc-9h26 / CVE-2026-109829
  - GHSA-55wc-3pg8-jfw6 / CVE-2026-87029
  - GHSA-9fm3-97px-rjf6 / CVE-2026-109932
  - GHSA-qq8j-7v2v-3rwp / CVE-2026-109855
  - GHSA-qrxm-fqhp-jwvm / CVE-2026-87018

## Environment notes
- Worked: git push (dry run), `gh api` REST, raw.githubusercontent.com (kev-data, advisory-database clone), registry.npmjs.org, WebSearch.
- Not used / blocked: api.npmjs.org (downloads, blocked per CLAUDE.md), so weekly download counts were not refreshed.
- Descriptions on the pages paraphrase the GHSA `summary` fields; fixed versions are the `fixed` events in each record's npm ranges. Severity is GitHub's label.
