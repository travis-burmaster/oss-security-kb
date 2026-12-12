# System.Text.Json (.NET / NuGet)

**Registry:** NuGet
**Weekly Downloads:** unknown (as of 2026-12-10)
**Repository:** https://github.com/dotnet/runtime
**Security Contact:** secure@microsoft.com
**Disclosure Policy:** https://github.com/dotnet/runtime/security
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-12 | OpenClaw recurring review | package advisory history | manual | 2 publicly disclosed package vulnerabilities curated from OSV, GHSA, CVE, Microsoft advisory text, and upstream announcement threads | https://osv.dev/list?ecosystem=NuGet&q=System.Text.Json |
| 2026-12-10 | nightly advisory review | GitHub-reviewed advisories naming NuGet `System.Text.Json`, 2017 to 2026-12-10 | public-source curation (GitHub Advisory Database clone, api.nuget.org versions) | 2 new advisories added (CVE-2026-120796, CVE-2026-128145); 4 mapped in total | [GitHub Advisory Database](https://github.com/advisories?query=System.Text.Json) |
| 2026-12-11 | nightly advisory review | GitHub-reviewed advisories naming NuGet `System.Text.Json` published 2026-12-10 to 2026-12-11 | public-source curation (GitHub Advisory Database clone current to 2026-12-11 03:37 UTC, api.nuget.org versions) | 1 advisory added (CVE-2026-136570, High); 5 mapped in total | [raw/advisory-review-20261211-0459/notes.md](../../raw/advisory-review-20261211-0459/notes.md) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2024-30105 / GHSA-hh2w-p6rv-4g7w | High | `JsonSerializer.DeserializeAsyncEnumerable` against untrusted input could trigger denial-of-service conditions via uncontrolled resource consumption. | 8.0.4 | https://github.com/advisories/GHSA-hh2w-p6rv-4g7w |
| CVE-2024-43485 / GHSA-8g4q-xg66-9fp4 | High | Deserializing attacker-controlled input into models that use `[JsonExtensionData]` could trigger an algorithmic-complexity denial of service. | 8.0.5, 6.0.10 | https://github.com/advisories/GHSA-8g4q-xg66-9fp4 |
| CVE-2026-120796 / GHSA-cpw3-h88j-9f6x | Moderate (CVSS 3.1 5.3, AV:N/PR:N, A:L) | Inefficient algorithmic complexity (CWE-407) lets an unauthenticated network attacker cause a denial of service. Affects only .NET 11 previews and release candidates (11.0.0-preview.1 to 11.0.0-rc.3); published 2026-11-10. Announcement: dotnet/announcements#499. | 11.0.0 | [GHSA-cpw3-h88j-9f6x](https://github.com/advisories/GHSA-cpw3-h88j-9f6x) |
| CVE-2026-128145 / GHSA-jhxf-6qff-p2jg | High (CVSS 3.1 7.5, AV:N/PR:N, A:H) | Validating crafted JSON or CBOR input consumes excessive CPU (CWE-407), so an unauthenticated attacker can cause a denial of service. Affects System.Text.Json 10.0.0 to 10.0.15 and 11.0.0; the same advisory covers `System.Formats.Cbor`, `Microsoft.Bcl.Cryptography` and the `Microsoft.NETCore.App.Runtime.*` packages. GHSA lists no affected 8.x or 9.x range. Part of the 2026-12 .NET security release; published 2026-12-10. Announcement: dotnet/announcements#527. | 10.0.16, 11.0.1 | [GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) |
| CVE-2026-136570 / GHSA-mr7c-36pq-2g89 | High (CVSS 3.1 7.5, AV:N/PR:N, A:H) | Unbounded caching of JSON property names (CWE-770) lets an attacker exhaust memory and cause a denial of service. Affects System.Text.Json 10.0.0 to 10.0.15 and 11.0.0, plus the `Microsoft.NETCore.App.Runtime.*` packages; GHSA lists no affected 8.x or 9.x range. Microsoft advisory dated 2026-12-08; GitHub record published 2026-12-11. Announcement: dotnet/announcements#537. | 10.0.16, 11.0.1 | [GHSA-mr7c-36pq-2g89](https://github.com/advisories/GHSA-mr7c-36pq-2g89) |

*Full CVE history: https://osv.dev/list?ecosystem=NuGet&q=System.Text.Json*

## Security Posture Notes

- 2026-12-11 update: GitHub published a second High advisory from the same 2026-12 .NET release, CVE-2026-136570 (property-name cache memory exhaustion), with the same fixed versions (10.0.16 / 11.0.1, both on NuGet). Upgrading for CVE-2026-128145 also clears it. GitHub also withdrew GHSA-7rv9-x6r7-hp7m on 2026-12-10 as a duplicate of GHSA-jhxf-6qff-p2jg.
- As of 2026-12-11 all five package-level advisories are denial-of-service bugs (two of them CWE-407 algorithmic complexity in 2026), not code-execution findings.
- 2026-12-10 update: CVE-2026-128145 (High) is fixed in package versions 10.0.16 and 11.0.1, both on NuGet. Apps that get System.Text.Json from the shared framework need the .NET 10.0.16 / 11.0.1 runtime, and self-contained apps must be rebuilt. The same .NET security release fixed further ASP.NET Core and runtime CVEs (for example CVE-2026-133293, .NET remote code execution) that are not mapped here because their GHSA records do not name `System.Text.Json`.
- The 2024 advisory set highlights two specific high-risk features to treat carefully at trust boundaries: streaming deserialization via `DeserializeAsyncEnumerable` and extension-data capture via `[JsonExtensionData]`.
- Microsoft's advisory text makes remediation unusually concrete because the fixes are tied to runtime / SDK servicing releases as well as NuGet package versions; self-contained deployments need rebuild and redeploy, not just host patching.
- Public evidence in this pass did **not** justify broad claims that `System.Text.Json` has the same configuration-driven risk profile as older Json.NET `TypeNameHandling` discussions. Keeping the page focused on published package advisories avoids mixing package defects with application misuse.
- OSV package metadata is useful here, but the GHSA advisory tables are the more precise source for affected-version wording, especially because the July 2024 advisory text centers on .NET 8 servicing while package metadata can look broader at a glance.

## Dependencies of Note

- `Microsoft.NETCore.App` and related SDK/runtime servicing releases matter because many downstream users consume these fixes through platform updates rather than direct package pinning.
- `Newtonsoft.Json` is the most useful comparison page because teams often evaluate serializer migration or mixed deployments across both stacks.

## Open Questions

- Are there public maintainer posts, design notes, or release-note callouts that would support a small hardening section on safe use of `DeserializeAsyncEnumerable` with untrusted streams?
- Should this page eventually distinguish package-consumption guidance for direct NuGet users versus applications inheriting fixes through .NET runtime servicing?
- Are there other public `System.Text.Json` security fixes that landed only in bundled runtime release notes and were not published as package-scoped GHSA / OSV records?

## Related Pages

- [[dotnet/Newtonsoft.Json]]
- [[dotnet/Microsoft.NETCore.App.Runtime]]
- [[dotnet/index]]

---
*Last updated: 2026-12-11 | Sources: 10 (OSV package query, five GHSA records, two CVE records, Microsoft announcement thread for CVE-2024-43485, api.nuget.org version index)*
