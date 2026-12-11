# Advisory review 2026-12-11 (run started 04:59 UTC)

## Target selection
- CISA KEV catalog 2026.12.10: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
  - Entries added since 2026-12-04 in KB ecosystems: CVE-2026-52910 (Linux Kernel, added 2026-12-09, due 2026-12-12). Others (TeamCity, FortiAnalyzer, PAN-OS, Windows, WhatsApp, .NET Framework CVE-2026-142748, F5, Cisco, Exchange, Azure APIM, PingIDM) are outside the KB's open source ecosystems.
- Sparse shallow clone of github/advisory-database (advisories/github-reviewed/2026), HEAD commit 2026-12-11 03:37 UTC. Counted reviewed advisories published since 2026-12-09 12:00 UTC and matched against existing pages: protobufjs (3 new, page last updated 2026-05-12 and missing 6 more from 2026-05 to 2026-07), System.Text.Json (CVE-2026-136570, published 2026-12-11), mongoose (CVE-2026-142597, not taken).

## Linux kernel CVE-2026-52910
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/52xxx/CVE-2026-52910.json (CNA record published 2026-06-19, updated 2026-12-10; CNA CVSS 7.8 with rationale; Red Hat ADP Moderate 6.4; Siemens ADP; CISA ADP SSVC Exploitation active + KEV 2026-12-09)
- Stable fix commits listed in the record, e.g. https://git.kernel.org/stable/c/08264d5bba0bdd3a79bc2984fee09286aba0c4eb (not fetched; kernel.org not tested)
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52910 (cited, not fetched)
- https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas (cited by CISA ADP; not fetched, content unverified)

## npm protobufjs
- GHSA records (raw JSON from the advisory-database clone):
  - GHSA-jggg-4jg4-v7c6 (CVE-2026-45740), GHSA-wcpc-wj8m-hjx6 (CVE-2026-48712), GHSA-f38q-mgvj-vph7 (CVE-2026-54269), GHSA-94rc-8x27-4472 (CVE-2026-54270), GHSA-j3f2-48v5-ccww (CVE-2026-59877), GHSA-jfj6-75fj-8934 (CVE-2026-59876), GHSA-v773-3wx6-qc35 (CVE-2026-137192), GHSA-85hq-9rm8-3w8q (CVE-2026-137193), GHSA-vr58-973w-rrxh (CVE-2026-137194)
  - https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/12/GHSA-v773-3wx6-qc35/GHSA-v773-3wx6-qc35.json (workaround text names 8.7.3; npm has no 8.7.3)
- https://registry.npmjs.org/protobufjs (dist-tags latest 8.8.1, latest-7 7.6.6, latest-6 6.11.6; 7.6.6 and 8.8.0 published 2026-08-27)
- api.npmjs.org downloads not attempted (blocked per CLAUDE.md 2026-12-05)

## NuGet System.Text.Json
- https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/12/GHSA-mr7c-36pq-2g89/GHSA-mr7c-36pq-2g89.json (CVE-2026-136570, published 2026-12-11 00:19 UTC; Microsoft advisory V1.0 2026-12-08; dotnet/announcements#537)
- GHSA-7rv9-x6r7-hp7m (duplicate of GHSA-jhxf-6qff-p2jg, withdrawn 2026-12-10 01:40 UTC)
- https://api.nuget.org/v3-flatcontainer/system.text.json/index.json (10.0.16 and 11.0.1 published)

## Web search
- Not used this pass; KEV plus the advisory-database clone gave the week's leads.

## Leads not taken
- npm mongoose CVE-2026-142597 (Moderate, sanitizeProjection expressions, published 2026-12-09; fixed 7.8.14 / 8.24.10 / 9.12.2, 6.x last affected 6.13.13)
- NuGet Microsoft.AspNetCore.App.Runtime.* (18 advisories, no page)
- crates.io apollo-router (8), Go akuity/kargo (Critical), Go zitadel (Critical), Maven GeoServer modules, npm @wbce-d9/directus9, npm @circleci/mcp-server-circleci (Critical), PyPI bracex (High), npm css-what
