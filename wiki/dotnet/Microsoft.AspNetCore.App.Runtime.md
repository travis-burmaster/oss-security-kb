# Microsoft.AspNetCore.App.Runtime (ASP.NET Core shared runtime, .NET / NuGet)

**Registry:** NuGet (`Microsoft.AspNetCore.App.Runtime.<rid>` runtime packs, for example `Microsoft.AspNetCore.App.Runtime.linux-x64` and `Microsoft.AspNetCore.App.Runtime.win-x64`; also shipped as the shared framework `Microsoft.AspNetCore.App` in the ASP.NET Core runtime and SDK installers and container images)
**Weekly Downloads:** unknown (as of 2026-12-13; NuGet registration data gives no weekly figure)
**Repository:** https://github.com/dotnet/aspnetcore
**Security Contact:** secure@microsoft.com (Microsoft Security Response Center)
**Disclosure Policy:** https://github.com/dotnet/aspnetcore/security
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-13 | nightly advisory review | GitHub-reviewed advisories naming any `Microsoft.AspNetCore.App.Runtime.*` NuGet package, published 2026-01-01 to 2026-12-13 (withdrawn duplicates excluded) | public-source curation (GitHub Advisory Database clone current to 2026-12-13 03:35 UTC, api.nuget.org versions, CISA KEV 2026.12.11) | 35 advisories mapped (2 Critical, 17 High, 15 Moderate, 1 Low); none on CISA KEV | [raw/advisory-review-20261213-0459/notes.md](../../raw/advisory-review-20261213-0459/notes.md) |

*No independent audits on record.*

## Known Vulnerabilities

Scope: 2026 GitHub-reviewed advisories only. Fixed versions are ASP.NET Core shared-runtime versions (`Microsoft.AspNetCore.App` / runtime pack), which match the .NET runtime version numbers. Unless a row says otherwise, the GHSA record lists Linux, macOS and Windows runtime identifiers (RIDs). Where the GHSA record names another NuGet package as affected, the row lists it. .NET 8 and 9 reached end of support on 2026-11-10 (see [[dotnet/Microsoft.NETCore.App.Runtime]]), so December advisories list only 10.x and 11.x ranges.

### 2026-12 .NET security release (10.0.16 / 11.0.1, released 2026-12-08; GitHub records published 2026-12-10)

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-133298 / GHSA-c35g-x539-955v | High (CVSS 3.1 7.5, AV:N/PR:N) | MVC model binding of collection indexes that differ only by case consumes excessive resources (denial of service). Also names `Microsoft.AspNetCore.Mvc.Core`. Announcement: dotnet/announcements#553. | 10.0.16, 11.0.1 | [GHSA-c35g-x539-955v](https://github.com/advisories/GHSA-c35g-x539-955v) |
| CVE-2026-133289 / GHSA-fq9x-gv3c-8fxr | High (CVSS 3.1 7.5, AV:N/PR:N) | Crafted input triggers costly Unicode normalization in ASP.NET Core Identity and exhausts CPU. Also names `Microsoft.Extensions.Identity.Core`. Announcement: #550. | 10.0.16, 11.0.1 | [GHSA-fq9x-gv3c-8fxr](https://github.com/advisories/GHSA-fq9x-gv3c-8fxr) |
| CVE-2026-136568 / GHSA-rqwp-67g9-2w53 | High (CVSS 3.1 7.5, AV:N/PR:N) | Quadratic error accumulation during validation exhausts CPU. Also names `Microsoft.Extensions.Validation`. GHSA lists a 10.x range only. Announcement: #544. | 10.0.16 | [GHSA-rqwp-67g9-2w53](https://github.com/advisories/GHSA-rqwp-67g9-2w53) |
| CVE-2026-136572 / GHSA-xvjv-g278-r2pg | High (CVSS 3.1 7.5, AV:N/PR:N) | Blazor static server-side rendering client validation keeps unbounded data for attacker-controlled field names (memory exhaustion). .NET 11 only. Announcement: #545. | 11.0.1 | [GHSA-xvjv-g278-r2pg](https://github.com/advisories/GHSA-xvjv-g278-r2pg) |
| CVE-2026-136580 / GHSA-7r29-2rcm-vc52 | High (CVSS 3.1 7.5, AV:N/PR:N) | An attacker can disrupt SignalR connections hosted in IIS in-process (use-after-free, CWE-416), denying service. .NET 11 on Windows RIDs only. Announcement: #546. | 11.0.1 | [GHSA-7r29-2rcm-vc52](https://github.com/advisories/GHSA-7r29-2rcm-vc52) |
| CVE-2026-133297 / GHSA-33rp-vg57-m8mm | Moderate (CVSS 3.1 5.9, AV:N/AC:H, C:H) | A race in Blazor Server render-buffer handling can disclose data from another user's circuit. Announcement: #541. | 10.0.16, 11.0.1 | [GHSA-33rp-vg57-m8mm](https://github.com/advisories/GHSA-33rp-vg57-m8mm) |
| CVE-2026-136581 / GHSA-47j5-f64q-w7xc | Moderate (CVSS 3.1 6.5, PR:L) | Insufficient bounds checking in ASP.NET Core Identity passkey attestation and assertion processing lets an authenticated attacker exhaust resources. Also names `Microsoft.Extensions.Identity.Core`, `Microsoft.AspNetCore.Identity.EntityFrameworkCore` and the 10.0 / 11.0 web project templates. Announcement: #547. | 10.0.16, 11.0.1 | [GHSA-47j5-f64q-w7xc](https://github.com/advisories/GHSA-47j5-f64q-w7xc) |
| CVE-2026-133299 / GHSA-47mj-p88x-hjwc | Moderate (CVSS 3.1 5.3, A:L) | SignalR WebSocket transport may not complete connection input after a non-graceful close, holding resources (CWE-833 deadlock). Announcement: #542. | 10.0.16, 11.0.1 | [GHSA-47mj-p88x-hjwc](https://github.com/advisories/GHSA-47mj-p88x-hjwc) |
| CVE-2026-133291 / GHSA-cxwx-m655-xx65 | Moderate (CVSS 3.1 5.3, A:L) | MVC XML formatter validation of `XObject` / `XmlNode` graphs lets crafted requests consume excessive resources. Also names `Microsoft.AspNetCore.Mvc.Formatters.Xml`. Announcement: #551. | 10.0.16, 11.0.1 | [GHSA-cxwx-m655-xx65](https://github.com/advisories/GHSA-cxwx-m655-xx65) |
| CVE-2026-133302 / GHSA-vq9m-jrff-ch65 | Moderate (CVSS 3.1 5.3, A:L) | Blazor component output caching under-counts cached content size (memory exhaustion). .NET 11 only. Announcement: #543. | 11.0.1 | [GHSA-vq9m-jrff-ch65](https://github.com/advisories/GHSA-vq9m-jrff-ch65) |
| CVE-2026-133296 / GHSA-c5hg-8685-jpp7 | Low (CVSS 3.1 3.7, AC:H, A:L) | Slow streams on one connection evade Kestrel's HTTP/2 and HTTP/3 request-body minimum data rate. Announcement: #540. | 10.0.16, 11.0.1 | [GHSA-c5hg-8685-jpp7](https://github.com/advisories/GHSA-c5hg-8685-jpp7) |

### 2026-11 .NET security release (8.0.34 / 9.0.23 / 10.0.15 / 11.0.0; GitHub records published 2026-11-10 / 11-11)

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-114146 / GHSA-67wp-ghc2-fw2g | High (CVSS 3.1 9.0, PR:L/UI:R/S:C; Microsoft's advisory text rates it Critical) | SignalR connections are not consistently bound to the identity negotiated at connection start, so injected messages can run Hub invocations as the victim. Also names `Microsoft.AspNetCore.Http.Connections`. Announcement: #504. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-67wp-ghc2-fw2g](https://github.com/advisories/GHSA-67wp-ghc2-fw2g) |
| CVE-2026-114147 / GHSA-wr8v-9x5q-ggcm | High (CVSS 3.1 7.5, AV:N/PR:N) | SignalR Redis scale-out mishandles group removal with mismatched case, leaving subscriptions that allow persistent resource amplification. Also names `Microsoft.AspNetCore.SignalR.StackExchangeRedis`. Announcement: #509. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-wr8v-9x5q-ggcm](https://github.com/advisories/GHSA-wr8v-9x5q-ggcm) |
| CVE-2026-114149 / GHSA-x33c-w48q-qrgc | High (CVSS 3.1 7.5, AV:N/PR:N) | Multipart form processing can bypass the configured header-count limit. Also names `Microsoft.AspNetCore.WebUtilities`. Announcement: #511. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-x33c-w48q-qrgc](https://github.com/advisories/GHSA-x33c-w48q-qrgc) |
| CVE-2026-114157 / GHSA-7phj-vgxq-r67h | Moderate (CVSS 3.1 7.5, AV:L/S:C) | A Kestrel named-pipe listener set to `CurrentUserOnly` can lose namespace ownership during recovery, letting another local user claim the pipe path. Windows RIDs only. Announcement: #507. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-7phj-vgxq-r67h](https://github.com/advisories/GHSA-7phj-vgxq-r67h) |
| CVE-2026-114154 / GHSA-3893-7fxc-qvff | Moderate (CVSS 3.1 7.5, AV:N/PR:N) | Malformed chunked HTTP.sys requests with conflicting `Content-Length` headers retain request and connection resources. Windows RIDs only; also names `Microsoft.AspNetCore.Server.HttpSys`. Announcement: #513. | 8.0.34, 9.0.23, 10.0.15 | [GHSA-3893-7fxc-qvff](https://github.com/advisories/GHSA-3893-7fxc-qvff) |
| CVE-2026-109478 / GHSA-r3qf-p3jm-8h4p | Moderate (CVSS 3.1 7.5, AV:N/PR:N) | Processing comma-separated HTTP header values causes excessive allocations. GHSA lists ranges for 8.x (fixed 8.0.34) and early 9.0 previews only. Announcement: #515. | 8.0.34 | [GHSA-r3qf-p3jm-8h4p](https://github.com/advisories/GHSA-r3qf-p3jm-8h4p) |
| CVE-2026-109476 / GHSA-xhj5-c3g8-pfj8 | Moderate (CVSS 3.1 6.1, UI:R/S:C, C:H) | A crafted `X-Forwarded-Prefix` can inject cookie path delimiters unless PathBase-derived cookie paths percent-encode semicolons. Announcement: #508. | 8.0.34, 9.0.23, 10.0.15, 11.0.0 | [GHSA-xhj5-c3g8-pfj8](https://github.com/advisories/GHSA-xhj5-c3g8-pfj8) |
| CVE-2026-109481 / GHSA-xw2x-23jm-j582 | Moderate (CVSS 3.1 7.5, AC:H/UI:R) | The Blazor `/_blazor/refresh` path can accept a cross-site request that binds a victim's authenticated principal to an attacker-owned circuit (CSRF). .NET 11 previews only. Announcement: #506. | 11.0.0 | [GHSA-xw2x-23jm-j582](https://github.com/advisories/GHSA-xw2x-23jm-j582) |
| CVE-2026-114156 / GHSA-8w29-6cjc-h6w4 | Moderate (CVSS 3.1 6.5, AC:H, I:H) | `PathString.StartsWithSegments` mishandles percent-encoded backslashes, so authorization checks can match an unintended path. .NET 11 previews only. Announcement: #510. | 11.0.0 | [GHSA-8w29-6cjc-h6w4](https://github.com/advisories/GHSA-8w29-6cjc-h6w4) |
| CVE-2026-114150 / GHSA-6vjv-7wm8-p67r | Moderate (CVSS 3.1 5.9, AC:H, C:H) | A reused `ResponseBufferingStream` can expose another request's response-body data through HTTP logging. .NET 11 previews only. Announcement: #514. | 11.0.0 | [GHSA-6vjv-7wm8-p67r](https://github.com/advisories/GHSA-6vjv-7wm8-p67r) |
| CVE-2026-118748 / GHSA-5h82-77p6-2wp3 | Moderate (CVSS 3.1 7.5, AV:N/PR:N) | Blazor static-SSR client validation keeps attacker-controlled field names in an unbounded singleton cache (memory exhaustion). .NET 11 previews only. Announcement: #516. | 11.0.0 | [GHSA-5h82-77p6-2wp3](https://github.com/advisories/GHSA-5h82-77p6-2wp3) |
| CVE-2026-118749 / GHSA-m28h-pj36-4364 | Moderate (CVSS 3.1 7.5, AV:N/PR:N) | Minimal API validation repeatedly copies a growing validation-error dictionary, giving quadratic CPU work. .NET 11 release candidates only; also names `Microsoft.Extensions.Validation`. Announcement: #505. | 11.0.0 | [GHSA-m28h-pj36-4364](https://github.com/advisories/GHSA-m28h-pj36-4364) |

### 2026-10 .NET security release (8.0.32 / 9.0.21 / 10.0.13 / 11.0.0-rc.2; GitHub records published 2026-10-13)

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-88092 / GHSA-rv87-ccxw-8ggf | **Critical** (CVSS 3.1 9.4, AV:N/PR:N) | An aborted Kestrel HTTP/1 connection can reparse unread request-body bytes as another request (request smuggling / desynchronization, CWE-444). Announcement: #472. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-rv87-ccxw-8ggf](https://github.com/advisories/GHSA-rv87-ccxw-8ggf) |
| CVE-2026-70188 / GHSA-fpq8-4vhr-rcxx | **Critical** (CVSS 3.1 9.1, AV:N/PR:N) | Kestrel accepts newline characters in HTTP/2 request trailers and in values from the dynamic HPACK table instead of rejecting them as malformed (request smuggling, CWE-444). Announcement: #462. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-fpq8-4vhr-rcxx](https://github.com/advisories/GHSA-fpq8-4vhr-rcxx) |
| CVE-2026-70175 / GHSA-x3vp-85cm-q97r | High (CVSS 3.1 8.1, AC:H/PR:N) | ASP.NET Core Identity password-reset and confirmation flows can send mail to the unvalidated request address instead of the user's stored address (CWE-640). Announcement: #457. | 8.0.32, 9.0.21, 10.0.13 | [GHSA-x3vp-85cm-q97r](https://github.com/advisories/GHSA-x3vp-85cm-q97r) |
| CVE-2026-70183 / GHSA-494h-xx7x-5frh | High (CVSS 3.1 7.5, AC:H/PR:L) | A stale asynchronous authorization result in Blazor `AuthorizeRouteView` can apply after navigation or an authorization-state change, bypassing the current `[Authorize]` decision. Announcement: #460. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-494h-xx7x-5frh](https://github.com/advisories/GHSA-494h-xx7x-5frh) |
| CVE-2026-70186 / GHSA-mf4x-w4gh-4656 | High (CVSS 3.1 7.5, AV:N/PR:N) | Crafted HTTP/3 reset or abort sequences deadlock Kestrel connection handling; repeated requests exhaust threads. Announcement: #461. | 8.0.32, 9.0.21, 10.0.13 | [GHSA-mf4x-w4gh-4656](https://github.com/advisories/GHSA-mf4x-w4gh-4656) |
| CVE-2026-70181 / GHSA-w5qq-qrpp-rf4c | High (CVSS 3.1 7.5, AV:N/PR:N) | `FileBufferingReadStream` eagerly rents buffers during multipart processing (memory exhaustion). Announcement: #459. | 8.0.32, 9.0.21, 10.0.13 | [GHSA-w5qq-qrpp-rf4c](https://github.com/advisories/GHSA-w5qq-qrpp-rf4c) |
| CVE-2026-96236 / GHSA-f4g7-52wc-p8x7 | High (CVSS 3.1 7.5, AV:N/PR:N) | Request-localization fallback adds attacker-supplied culture names to the runtime's global cache, so unauthenticated requests grow memory without bound. Announcement: #484. | 8.0.32, 9.0.21, 10.0.13, 11.0.0-rc.2 | [GHSA-f4g7-52wc-p8x7](https://github.com/advisories/GHSA-f4g7-52wc-p8x7) |
| CVE-2026-70196 / GHSA-57xr-hfxx-jw5x | Moderate (CVSS 3.1 5.9, AC:H) | Incrementally arriving form data makes `FormPipeReader` rescan the whole buffered body (quadratic CPU). Announcement: #465. | 8.0.32, 9.0.21, 10.0.13 | [GHSA-57xr-hfxx-jw5x](https://github.com/advisories/GHSA-57xr-hfxx-jw5x) |

### Earlier 2026

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-45591 / GHSA-f8h2-vmm9-qhj6 | High (CVSS 3.1 7.5, AV:N/PR:N) | Deeply nested MessagePack arrays sent to the SignalR / Blazor Server MessagePack hub protocol overflow the stack. Also names `Microsoft.AspNetCore.SignalR.Protocols.MessagePack`; RIDs listed: linux-x64, osx-arm64, win-x64. Published 2026-06-15. Announcement: #405. | 8.0.28, 9.0.17, 10.0.9 | [GHSA-f8h2-vmm9-qhj6](https://github.com/advisories/GHSA-f8h2-vmm9-qhj6) |
| CVE-2026-42899 / GHSA-9v76-4qcc-frgh | High (CVSS 3.1 7.5, AV:N/PR:N) | Infinite loop (CWE-835) in ASP.NET Core lets an unauthenticated attacker deny service over the network. Published 2026-05-18. Announcement: #397. | 8.0.27, 9.0.16, 10.0.8 | [GHSA-9v76-4qcc-frgh](https://github.com/advisories/GHSA-9v76-4qcc-frgh) |
| CVE-2026-56170 / GHSA-j8gr-8fp3-5q5h | High (CVSS 3.1 7.5, AV:N/PR:N) | SignalR stateful reconnect can be abused to deny service to other users. GitHub published 2026-07-21; fixed versions are from the April release. | 8.0.26, 9.0.15, 10.0.6 | [GHSA-j8gr-8fp3-5q5h](https://github.com/advisories/GHSA-j8gr-8fp3-5q5h) |
| CVE-2026-26130 / GHSA-4vgm-c2wm-63mw | High (CVSS 3.1 7.5, AV:N/PR:N) | A crafted message to a SignalR server exhausts an internal buffer (CWE-770). Published 2026-03-11. Announcement: #385. | 8.0.25, 9.0.14, 10.0.4 | [GHSA-4vgm-c2wm-63mw](https://github.com/advisories/GHSA-4vgm-c2wm-63mw) |

*Full advisory list: https://github.com/advisories?query=Microsoft.AspNetCore.App.Runtime · OSV: https://osv.dev/list?ecosystem=NuGet&q=Microsoft.AspNetCore.App.Runtime*

CVSS 3.1 base scores were computed from the vectors in the GHSA records and match the scores in Microsoft's advisory text. GitHub's severity label is shown first and is authoritative for this page. Several labels sit below the CVSS band (for example CVE-2026-114146 at 9.0 is labeled High, and five Moderate records score 7.5). Announcement numbers refer to issues in github.com/dotnet/announcements.

## Security Posture Notes

- **Current fixed releases:** 10.0.16 and 11.0.1 (both released 2026-12-08) clear every 2026 advisory on this page. Both are on NuGet as of 2026-12-13 (`Microsoft.AspNetCore.App.Runtime.linux-x64` index).
- **.NET 8 and 9 are out of support.** The December advisories list no 8.x or 9.x range. That reflects end of support on 2026-11-10, not a finding that those lines are unaffected. Treat 8.0.34 and 9.0.23 as unpatched for the December batch.
- **Kestrel request smuggling (October) is the highest-rated issue.** CVE-2026-88092 (HTTP/1 aborted-connection reparse) and CVE-2026-70188 (HTTP/2 trailer / HPACK newline handling) are both Critical and unauthenticated. Kestrel deployments behind a reverse proxy that reuses upstream connections are the main exposure. Fixed in 8.0.32 / 9.0.21 / 10.0.13.
- **SignalR and Blazor Server are recurring surfaces.** Nine of the 35 advisories involve SignalR or Blazor Server circuits, and four more involve other Blazor features (static SSR validation, output caching, `AuthorizeRouteView`), including CVE-2026-114146 (identity binding, Hub invocations as the victim) and CVE-2026-133297 (cross-circuit data disclosure). See [[dotnet/Microsoft.AspNetCore.SignalR]] for the client-package view.
- **Denial of service dominates.** 24 of 35 advisories are availability-only, most of them unauthenticated (multipart, form, header, validation and localization paths).
- **No CISA KEV entry.** None of the 35 CVEs is in the KEV catalog (2026.12.11). The December 2026 KEV entries `CVE-2026-142748` (added 2026-12-09, classic Windows .NET Framework ASP.NET — see [[dotnet/Microsoft.NET.Framework]]) and `CVE-2026-105519` (added 2026-12-10, IIS with ASP.NET Forms auth — see [[dotnet/Microsoft.IIS]]) do not affect ASP.NET Core.
- GitHub published 15 duplicate records (for example GHSA-2c5q-xccf-xpv8, GHSA-8pv9-hr23-qgx9, GHSA-95x6-7hq8-2c37) and withdrew them. They are excluded.
- Self-contained applications and container images that bundle the shared framework must be rebuilt and redeployed; framework-dependent applications pick up the fix when the host's shared runtime is updated.

## Recommendations for Developers

1. Run ASP.NET Core 10.0.16 or 11.0.1 or later. Check `dotnet --list-runtimes` on hosts and the base image tag for containers.
2. Move .NET 8 and 9 applications to a supported line. They get no fixes for the December advisories.
3. If you cannot update immediately, front Kestrel with a proxy that normalizes HTTP/1 and HTTP/2 framing, and apply request-size and header limits. This reduces exposure to the October smuggling flaws and the multipart / form DoS cluster, but does not replace the update.
4. Applications using SignalR with the Redis backplane, Blazor Server, or ASP.NET Core Identity passkeys should treat the matching advisories above as applicable even if they pin individual NuGet packages, because the fixes ship in the shared framework.

## Dependencies of Note

- The shared framework runs on the .NET runtime; runtime-level flaws (MsQuic, TLS, OCSP, Negotiate / LDAP on Linux) are mapped on [[dotnet/Microsoft.NETCore.App.Runtime]], not here.
- Several advisories also name standalone NuGet packages (`Microsoft.AspNetCore.WebUtilities`, `Microsoft.Extensions.Identity.Core`, `Microsoft.Extensions.Validation`, `Microsoft.AspNetCore.SignalR.StackExchangeRedis`, `Microsoft.AspNetCore.Mvc.Core`, `Microsoft.AspNetCore.Mvc.Formatters.Xml`). Projects that reference those packages directly need both the package update and the shared-runtime update.

## Open Questions

- Map 2024 and 2025 ASP.NET Core advisories, which may be filed under other package names (for example `Microsoft.AspNetCore.App` or per-component packages).
- Why does CVE-2026-109478 list only 8.x and early 9.0 preview ranges? Recheck the MSRC record when reachable.
- CVE-2026-136568 lists a 10.x range only, and CVE-2026-136572 / -136580 / -133302 list 11.x only. Confirm with the dotnet/announcements issues whether the other line is unaffected.

## Related Pages

- [[dotnet/Microsoft.NETCore.App.Runtime]]
- [[dotnet/Microsoft.NET.Framework]]
- [[dotnet/Microsoft.IIS]]
- [[dotnet/Microsoft.AspNetCore.SignalR]]
- [[dotnet/Microsoft.AspNetCore.Authentication.Negotiate]]
- [[dotnet/System.Text.Json]]
- [[dotnet/index]]

---
*Last updated: 2026-12-13 | Sources: 4 (35 GitHub Advisory Database records via github/advisory-database clone, api.nuget.org versions for Microsoft.AspNetCore.App.Runtime.linux-x64, CISA KEV catalog 2026.12.11, CVSS 3.1 base scores computed from GHSA vectors)*
*Auditor contact: [@travis-burmaster](https://github.com/travis-burmaster)*
