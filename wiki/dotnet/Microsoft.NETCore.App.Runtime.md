# Microsoft.NETCore.App.Runtime (.NET runtime, .NET / NuGet)

**Registry:** NuGet (`Microsoft.NETCore.App.Runtime.<rid>` runtime packs, for example `Microsoft.NETCore.App.Runtime.linux-x64` and `Microsoft.NETCore.App.Runtime.win-x64`; also shipped as the shared framework `Microsoft.NETCore.App` in the .NET runtime and SDK installers and container images)
**Weekly Downloads:** unknown (as of 2026-12-12; NuGet registration data gives no weekly figure)
**Repository:** https://github.com/dotnet/runtime
**Security Contact:** secure@microsoft.com (Microsoft Security Response Center)
**Disclosure Policy:** https://github.com/dotnet/runtime/security
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-12 | nightly advisory review | GitHub-reviewed advisories naming any `Microsoft.NETCore.App.Runtime.*` NuGet package, published 2026-01-01 to 2026-12-12 (withdrawn duplicates excluded) | public-source curation (GitHub Advisory Database clone current to 2026-12-12 03:35 UTC, dotnet/core `releases-index.json`, api.nuget.org versions, CISA KEV 2026.12.10) | 30 advisories mapped (1 Critical, 21 High, 8 Moderate); 1 on CISA KEV (CVE-2026-111497, Brotli) | [raw/advisory-review-20261212-0459/notes.md](../../raw/advisory-review-20261212-0459/notes.md) |

*No independent audits on record.*

## Known Vulnerabilities

Scope: 2026 GitHub-reviewed advisories only. "Platforms" is the set of runtime identifiers (RIDs) the GHSA record lists as affected. Fixed versions are runtime versions (`Microsoft.NETCore.App` / runtime pack). .NET 8 and 9 reached end of support on 2026-11-10 (dotnet/core `releases-index.json`), so advisories after that date list only 10.x and 11.x ranges.

### 2026-12 .NET security release (runtime 10.0.16 / 11.0.1, released 2026-12-08)

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-135352 / GHSA-xgmw-vgg5-rr4v | Critical (CVSS 3.1 9.8, AV:N/PR:N/UI:N) | Use-after-free in MsQuic receive-path reference handling during path updates; .NET QUIC support on Windows is affected (`System.Net.Quic`, HTTP/3). The upstream MsQuic record (GHSA-4jrm-58g5-fxfv) describes it as a use-after-free in `NEW_CONNECTION_ID` processing that allows remote code execution. Platforms: win-arm64, win-x64, win-x86. The dotnet/runtime GHSA carries no CVE alias; the CVE ID is in its title. GitHub published 2026-12-11. Announcement: dotnet/announcements#535. | 10.0.16, 11.0.1 (MsQuic NuGet 2.5.14 / 2.6.5) | [GHSA-xgmw-vgg5-rr4v](https://github.com/advisories/GHSA-xgmw-vgg5-rr4v), [GHSA-4jrm-58g5-fxfv](https://github.com/advisories/GHSA-4jrm-58g5-fxfv) |
| CVE-2026-139922 / GHSA-g8h8-gjm6-rcx9 | High (CVSS 3.1 8.1, AV:N/AC:H/PR:N) | Second MsQuic use-after-free in receive-path reference handling during path updates; Microsoft titles it remote code execution, and the upstream MsQuic record (GHSA-cq3q-3qc2-2cpx) describes a pre-authentication QUIC path-compaction use-after-free leading to denial of service. Platforms: win-arm64, win-x64, win-x86. GitHub published 2026-12-12. Announcement: dotnet/announcements#536. | 10.0.16, 11.0.1 (MsQuic NuGet 2.5.14 / 2.6.5) | [GHSA-g8h8-gjm6-rcx9](https://github.com/advisories/GHSA-g8h8-gjm6-rcx9), [GHSA-cq3q-3qc2-2cpx](https://github.com/advisories/GHSA-cq3q-3qc2-2cpx) |
| CVE-2026-133293 / GHSA-f3q6-ghr7-mw27 | High (CVSS 3.1 8.1, AV:N/AC:H/PR:N) | Reusing a `SocketAsyncEventArgs` instance after `SendPacketsAsync` can leave stale buffer pointers (use-after-free), allowing network code execution. Platforms: win-arm64, win-x64, win-x86. Published 2026-12-10. | 10.0.16, 11.0.1 | [GHSA-f3q6-ghr7-mw27](https://github.com/advisories/GHSA-f3q6-ghr7-mw27) |
| CVE-2026-133290 / GHSA-h75v-rcgg-854x | High (CVSS 3.1 7.5, AV:N/AC:H/PR:L) | On Linux, Negotiate authentication can fail to bind LDAP security identifiers to the authenticated Kerberos principal, so an authenticated attacker can elevate privileges (filed as ASP.NET Core, mapped to the runtime packs). Platforms: linux-arm, linux-arm64, linux-musl-arm, linux-musl-arm64, linux-musl-x64, linux-x64. Published 2026-12-11. | 10.0.16, 11.0.1 | [GHSA-h75v-rcgg-854x](https://github.com/advisories/GHSA-h75v-rcgg-854x) |
| CVE-2026-133284 / GHSA-qq45-j3hf-6c4j | High (CVSS 3.1 7.4, AV:N/AC:H/PR:N) | Improper OCSP response validation on Linux can let TLS certificate authentication be bypassed (CWE-299). Platforms: Linux RIDs only. Published 2026-12-11. Announcement: dotnet/announcements#528. | 10.0.16, 11.0.1 | [GHSA-qq45-j3hf-6c4j](https://github.com/advisories/GHSA-qq45-j3hf-6c4j) |
| CVE-2026-133285 / GHSA-v6gj-8rrw-2vg5 | High (CVSS 3.1 7.5, AV:N/PR:N) | Crafted size metadata for a stored ZIP archive entry bypasses length checks and causes a denial of service. All Linux, macOS and Windows RIDs. Published 2026-12-10. Announcement: dotnet/announcements#529. | 10.0.16, 11.0.1 | [GHSA-v6gj-8rrw-2vg5](https://github.com/advisories/GHSA-v6gj-8rrw-2vg5) |
| CVE-2026-128145 / GHSA-jhxf-6qff-p2jg | High (CVSS 3.1 7.5, AV:N/PR:N) | Validating crafted JSON or CBOR input consumes excessive CPU (denial of service). Also covers `System.Text.Json`, `System.Formats.Cbor` and `Microsoft.Bcl.Cryptography`. All RIDs. Published 2026-12-10. Announcement: dotnet/announcements#527. | 10.0.16, 11.0.1 | [GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) |
| CVE-2026-136570 / GHSA-mr7c-36pq-2g89 | High (CVSS 3.1 7.5, AV:N/PR:N) | Unbounded caching of JSON property names in `System.Text.Json` exhausts memory (denial of service). All RIDs. Published 2026-12-11. Announcement: dotnet/announcements#537. | 10.0.16, 11.0.1 | [GHSA-mr7c-36pq-2g89](https://github.com/advisories/GHSA-mr7c-36pq-2g89) |
| CVE-2026-133301 / GHSA-jwwr-vjj5-fwh3 | Moderate (CVSS 3.1 5.9, AV:N/AC:H/UI:R) | Incorrect TLS channel-binding calculation on Linux weakens authentication protections. Linux RIDs only. Published 2026-12-11. Announcement: dotnet/announcements#534. | 10.0.16, 11.0.1 | [GHSA-jwwr-vjj5-fwh3](https://github.com/advisories/GHSA-jwwr-vjj5-fwh3) |

### 2026-11 and earlier

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-111497 / GHSA-p3jp-9v83-76w9 | High (CVSS 3.1 8.1, AV:N/AC:H/PR:N); **CISA KEV** | Buffer overflow (out-of-bounds write) in the Brotli decompression library bundled with .NET; can disclose or corrupt process memory, deny service or elevate privilege. ASP.NET Core and `HttpClient` do not decompress Brotli by default; applications that enable Brotli decompression are exposed. Covers CoreCLR, Mono and NativeAOT runtime packs on all listed RIDs, plus `Microsoft.DotNet.ILCompiler`. CISA added the upstream flaw (product "Google Brotli") to KEV on 2026-10-27, due 2026-11-10. The GHSA carries no CVE alias; the CVE ID is in its title. Published 2026-11-03. | 8.0.33, 9.0.22, 10.0.14, 11.0.0-rc.3 | [GHSA-p3jp-9v83-76w9](https://github.com/advisories/GHSA-p3jp-9v83-76w9), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-111497) |
| CVE-2026-114151 / GHSA-fpxj-5c99-g7vj | High (CVSS 3.1 8.8, UI:R) | Crafted PDB `LF_DECIMAL` payload triggers an out-of-bounds stack write when processed by DIA. Windows RIDs. Published 2026-11-11. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-fpxj-5c99-g7vj](https://github.com/advisories/GHSA-fpxj-5c99-g7vj) |
| CVE-2026-114152 / GHSA-xf35-v9jh-g65w | High (CVSS 3.1 8.8, UI:R) | Attacker-controlled COFF relocation offsets cause an out-of-bounds stack write in `DiaObjectFile::ApplyFixup`. Windows RIDs. Published 2026-11-11. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-xf35-v9jh-g65w](https://github.com/advisories/GHSA-xf35-v9jh-g65w) |
| CVE-2026-114158 / GHSA-r8h3-p8p6-ggp7 | High (CVSS 3.1 8.8, UI:R) | Portable PDB `EmbeddedSource` record with parent RID 0 triggers an out-of-bounds write. Windows RIDs. Published 2026-11-11. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-r8h3-p8p6-ggp7](https://github.com/advisories/GHSA-r8h3-p8p6-ggp7) |
| CVE-2026-114159 / GHSA-3cgx-w6gm-fqrx | High (CVSS 3.1 8.8, UI:R) | Oversized Portable PDB document name is truncated during allocation, causing a heap out-of-bounds write. Windows RIDs. Published 2026-11-11. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-3cgx-w6gm-fqrx](https://github.com/advisories/GHSA-3cgx-w6gm-fqrx) |
| CVE-2026-118745 / GHSA-x8x8-p968-x646 | High (CVSS 3.1 8.8, UI:R) | Crafted PDB line metadata exceeds the caller-provided buffer (heap out-of-bounds write). Windows RIDs. Published 2026-11-11. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-x8x8-p968-x646](https://github.com/advisories/GHSA-x8x8-p968-x646) |
| CVE-2026-109475 / GHSA-3g4v-f5gv-c7xf | Moderate (CVSS 3.1 7.5 base, A:H) | Managed `HttpListener` recursively processes an unterminated request line and exhausts the stack. Linux and macOS RIDs. Published 2026-11-10. Announcement: dotnet/announcements#500. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-3g4v-f5gv-c7xf](https://github.com/advisories/GHSA-3g4v-f5gv-c7xf) |
| CVE-2026-120796 / GHSA-cpw3-h88j-9f6x | Moderate (CVSS 3.1 5.3) | Inefficient algorithmic complexity allows network denial of service; .NET 11 previews and release candidates only. Also covers `System.Text.Json`. Published 2026-11-10. Announcement: dotnet/announcements#499. | 11.0.0 | [GHSA-cpw3-h88j-9f6x](https://github.com/advisories/GHSA-cpw3-h88j-9f6x) |
| CVE-2026-70197 / GHSA-4mpw-cpwj-hxxj | High (CVSS 3.1 8.1, AV:N/AC:H/PR:N) | On Windows, reusing a `SocketAsyncEventArgs` instance across IPv4 and IPv6 datagram sockets can keep an undersized cached native address buffer, allowing an unauthenticated out-of-bounds write (remote code execution). Windows RIDs. Published 2026-10-13. | 8.0.33, 9.0.22, 10.0.14, 11.0.0-rc.3 | [GHSA-4mpw-cpwj-hxxj](https://github.com/advisories/GHSA-4mpw-cpwj-hxxj) |
| CVE-2026-96225 / GHSA-w6wh-p4g7-mpj2 | High (CVSS 3.1 7.8, local) | Unix named-mutex and shared-memory paths can be manipulated through insecure global directories, symlink races and unsafe permission changes (`System.Private.CoreLib`), allowing local elevation of privilege. Linux and macOS RIDs. Published 2026-10-13. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-w6wh-p4g7-mpj2](https://github.com/advisories/GHSA-w6wh-p4g7-mpj2) |
| CVE-2026-96231 / GHSA-2j93-m82w-73j2 | High (CVSS 3.1 7.8, local) | Second Unix named-mutex / shared-memory path manipulation flaw with the same description as CVE-2026-96225; local elevation of privilege. Linux and macOS RIDs. Published 2026-10-13. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-2j93-m82w-73j2](https://github.com/advisories/GHSA-2j93-m82w-73j2) |
| CVE-2026-96233 / GHSA-87vj-4hqv-22p9 | High (CVSS 3.1 7.5, AV:N/PR:N) | `DateTime` Hebrew-number parsing reads outside expected stack bounds and terminates the process (`System.Runtime`). All RIDs incl. win-arm. Published 2026-10-13. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-87vj-4hqv-22p9](https://github.com/advisories/GHSA-87vj-4hqv-22p9) |
| CVE-2026-58280 / GHSA-mc4q-93x5-f6hj | High (CVSS 3.1 7.5, AV:N/PR:N) | Uncontrolled recursion in signed-XML processing (`System.Security.Cryptography.Xml`, `System.Private.Xml`); the fix adds depth and operation-count limits and prohibits DTD processing by default. All RIDs. Published 2026-10-13. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-mc4q-93x5-f6hj](https://github.com/advisories/GHSA-mc4q-93x5-f6hj) |
| CVE-2026-69651 / GHSA-3rxq-g8rj-r2cf | High (CVSS 3.1 7.5, AV:N/PR:N) | Algorithmic-complexity denial of service in signed-XML processing (CWE-407), fixed by the same signed-XML hardening as CVE-2026-58280. All RIDs. Published 2026-10-13. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-3rxq-g8rj-r2cf](https://github.com/advisories/GHSA-3rxq-g8rj-r2cf) |
| CVE-2026-66822 / GHSA-wxxw-5cvc-53j7 | Moderate (CVSS 3.1 5.9) | `SocketsHttpHandler` can keep a `Proxy-Authorization` header across an HTTP redirect and leak basic proxy credentials to the destination server. Published 2026-10-13. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-wxxw-5cvc-53j7](https://github.com/advisories/GHSA-wxxw-5cvc-53j7) |
| CVE-2026-70194 / GHSA-fqpq-cx42-9jmm | Moderate (CVSS 3.1 6.5) | .NET 11 post-handshake TLS client authentication can fail to verify the client certificate, bypassing mutual-authentication requirements. .NET 11 previews only; Linux and macOS RIDs. Published 2026-10-13. | 11.0.0-rc.2 | [GHSA-fqpq-cx42-9jmm](https://github.com/advisories/GHSA-fqpq-cx42-9jmm) |
| CVE-2026-62898 / GHSA-c494-m2fq-59mx | High (CVSS 3.1 7.5, AV:N/PR:N, C:H) | Use-after-free in Microsoft QUIC allows network information disclosure. Windows RIDs. Published 2026-08-11. | 8.0.30, 9.0.19, 10.0.11 | [GHSA-c494-m2fq-59mx](https://github.com/advisories/GHSA-c494-m2fq-59mx) |
| CVE-2026-62901 / GHSA-m93f-wj8c-rp8p | High (CVSS 3.1 7.5, AV:N/PR:N) | Unchecked loop condition in `System.Net.WebSockets` allows network denial of service. All RIDs. Published 2026-08-11. | 8.0.30, 9.0.19, 10.0.11 | [GHSA-m93f-wj8c-rp8p](https://github.com/advisories/GHSA-m93f-wj8c-rp8p) |
| CVE-2026-62899 / GHSA-r6mh-95jw-g7qg | Moderate (CVSS 3.1 5.9) | HTTP request smuggling in `System.Net.HttpListener` bypasses a security feature. Linux and macOS RIDs. Published 2026-08-11. | 8.0.30, 9.0.19, 10.0.11 | [GHSA-r6mh-95jw-g7qg](https://github.com/advisories/GHSA-r6mh-95jw-g7qg) |
| CVE-2026-62909 / GHSA-9mr8-pwpw-3j2w | Moderate (CVSS 3.1 6.7, local) | Missing error check applies an improper ACL to a .NET diagnostics IPC resource, allowing local elevation of privilege. Linux and macOS RIDs. Published 2026-08-11. | 8.0.30, 9.0.19, 10.0.11 | [GHSA-9mr8-pwpw-3j2w](https://github.com/advisories/GHSA-9mr8-pwpw-3j2w) |
| CVE-2026-45491 / GHSA-7q4v-2mr6-5gpx | Moderate (CVSS 3.1 6.8, local) | `System.Formats.Tar` `TarFile.ExtractToDirectory` follows symlinks during extraction, so a crafted archive writes files outside the target directory. Platforms listed: linux-x64, osx-arm64, win-x64. Published 2026-06-16. | 8.0.28, 9.0.17, 10.0.9 | [GHSA-7q4v-2mr6-5gpx](https://github.com/advisories/GHSA-7q4v-2mr6-5gpx) |

*Full advisory list: https://github.com/advisories?query=Microsoft.NETCore.App.Runtime · OSV: https://osv.dev/list?ecosystem=NuGet&q=Microsoft.NETCore.App.Runtime*

CVSS base scores above are computed from the vectors in the GHSA records where the record gives only a vector; GitHub's severity label is shown first and is authoritative for this page.

## Security Posture Notes

- **Current fixed releases:** 10.0.16 and 11.0.1 (both released 2026-12-08) clear every 2026 advisory on this page. Both are on NuGet as of 2026-12-12.
- **.NET 8 and .NET 9 are out of support.** dotnet/core `releases-index.json` marks both "eol" on 2026-11-10; their last releases are 8.0.34 and 9.0.23. The 2026-12 advisories list no 8.x or 9.x range, which reflects the end of support, not a finding that those lines are unaffected. Treat 8.x and 9.x as unpatched for the December batch, including the Critical MsQuic flaw if the application uses QUIC on Windows.
- **One KEV entry.** CVE-2026-111497 (Brotli out-of-bounds write) is on CISA KEV under product "Google Brotli" (added 2026-10-27). The .NET fix shipped in 8.0.33 / 9.0.22 / 10.0.14. Exposure needs an application that enables Brotli decompression; the defaults in ASP.NET Core and `HttpClient` do not.
- **Not this package:** CISA KEV CVE-2026-142748 (added 2026-12-09, ransomware use "Known") is a code injection flaw in the ASP.NET dynamic compilation pipeline of **.NET Framework**, the Windows-only legacy framework, not the cross-platform .NET runtime this page tracks. It is not mapped here.
- **Windows QUIC is the main remote surface this month.** CVE-2026-135352 (Critical) and CVE-2026-139922 are MsQuic flaws. MsQuic itself ships as NuGet `microsoft.native.quic.msquic.schannel` / `.openssl`, fixed in 2.5.14 and 2.6.5. Applications that use `System.Net.Quic` or HTTP/3 (Kestrel or `HttpClient`) on Windows should update the runtime.
- **Linux authentication cluster:** three December advisories are Linux-only (OCSP validation bypass CVE-2026-133284, Negotiate/LDAP identity binding CVE-2026-133290, TLS channel binding CVE-2026-133301). Linux containers running ASP.NET Core with Kerberos or certificate authentication should prioritize 10.0.16 / 11.0.1.
- **November PDB / DIA cluster:** five High advisories (CVE-2026-114151, -114152, -114158, -114159, -118745) concern crafted PDB / COFF debug data on Windows. Microsoft titled them "Visual Studio Remote Code Execution" and they need user interaction (UI:R), so the main exposure is developer and build machines that open untrusted symbols.
- GitHub published several duplicate records for the December batch (for example GHSA-39p4-2p2x-j2pr, GHSA-6267-rq38-8fxf, GHSA-h489-v54c-63f6, GHSA-qfp8-2jpp-4qjr, GHSA-w737-pmgx-657x, GHSA-xfq5-5vpx-pmm3) and withdrew them on 2026-12-10 / 12-11. They are excluded.
- Self-contained applications carry their own copy of the runtime and must be rebuilt and redeployed; framework-dependent applications pick up the fix when the host's shared runtime is updated.

## Dependencies of Note

- Bundled Brotli (CVE-2026-111497, KEV) and MsQuic (CVE-2026-62898, CVE-2026-135352, CVE-2026-139922) are the third-party components with advisories this year.
- The same December batch also names [[dotnet/System.Text.Json]] (CVE-2026-128145, CVE-2026-136570). ASP.NET Core shared-framework advisories (`Microsoft.AspNetCore.App.Runtime.*`, for example CVE-2026-133289 and CVE-2026-136581) are a separate package family and are not mapped here.

## Open Questions

- Map 2024 and 2025 runtime advisories. This pass searched 2025 GHSA records for `Microsoft.NETCore.App.Runtime.*` and found none, so older advisories may be filed under other package names (for example `Microsoft.NETCore.App`); check before adding them.
- Create a page for the ASP.NET Core shared runtime (`Microsoft.AspNetCore.App.Runtime.*`), which has 6 advisories in the 2026-12 batch alone.
- Does CVE-2026-139922 allow code execution (Microsoft's title) or only denial of service (the MsQuic GHSA title)? Recheck the MSRC and NVD records when reachable.

## Related Pages

- [[dotnet/System.Text.Json]]
- [[dotnet/Microsoft.AspNetCore.Authentication.Negotiate]]
- [[dotnet/System.Security.Cryptography.Xml]]
- [[dotnet/index]]

---
*Last updated: 2026-12-12 | Sources: 5 (GitHub Advisory Database records via github/advisory-database clone, dotnet/core releases-index.json, api.nuget.org versions, CISA KEV catalog 2026.12.10, microsoft/msquic GHSA records)*
*Auditor contact: [@travis-burmaster](https://github.com/travis-burmaster)*
