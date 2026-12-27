# github.com/labstack/echo/v4 (go)

**Registry:** pkg.go.dev
**Weekly Downloads:** unknown (as of 2026-12-27)
**Repository:** https://github.com/labstack/echo
**Security Contact:** https://github.com/labstack/echo/security/advisories/new
**Disclosure Policy:** https://github.com/labstack/echo/security/policy
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-27 | OSS Security KB advisory review | GitHub-reviewed advisory sweep (v4, with v5 / legacy fix notes) | manual | 15 GitHub-reviewed 2026 records added (1 Critical, 5 High, 9 Moderate); CVE-2022-40083 severity corrected to GitHub's Critical | https://github.com/advisories?query=github.com%2Flabstack%2Fecho |
| 2026-04-20 | OpenClaw recurring review | package advisory normalization | manual | 2 publicly disclosed package vulnerabilities normalized from OSV / Go vuln / GHSA records, plus upstream support-policy and release-note context | https://osv.dev/list?ecosystem=Go&q=github.com/labstack/echo/v4 |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2020-36565 / GHSA-j453-hm5x-c46w / GO-2021-0051 | Moderate | Windows-only directory traversal in static file handling could allow reading files outside the intended directory. Public references agree on the bug class and fix commit; the GHSA normalizes the released fix boundary as `4.2.0`, while the Go vuln record also points to the earlier fixing pseudo-version commit `4422e3b66b9f`. | 4.2.0 | https://github.com/advisories/GHSA-j453-hm5x-c46w |
| CVE-2022-40083 / GHSA-crxj-hrmp-4rwf / GO-2022-1031 | Critical | Open redirect in the static handler surface (`Echo.Static`, `Echo.StaticFS`, `Group.Static`, `Group.StaticFS`, `StaticDirectoryHandler`) that upstream fixed in the `4.9.0` security release. | 4.9.0 | https://github.com/advisories/GHSA-crxj-hrmp-4rwf |
| CVE-2026-55677 / GHSA-vfp3-v2gw-7wfq | High | Router matches on the raw path while `StaticDirectoryHandler` unescapes `%2F`, so `/admin%2Fsecret.txt` skips middleware guarding `/admin/*` and the static file is served without authorization. Also affects legacy `github.com/labstack/echo` (no fix; last affected 3.3.10) and v5 (fixed 5.2.0). | 4.15.3 | https://github.com/advisories/GHSA-vfp3-v2gw-7wfq |
| CVE-2026-118655 / GHSA-xwq5-6cqp-vx96 | Moderate | Static middleware unescaped paths a second time, so double-encoded input such as `/..%252fsecret.txt` became `../secret.txt` and allowed file reads outside the static root. Fixed silently in PR #3006; advisory published later. v5 fixed in 5.2.0. | 4.15.3 | https://github.com/advisories/GHSA-xwq5-6cqp-vx96 |
| CVE-2026-118658 / GHSA-23wf-92cp-8pcj | Moderate | `c.Scheme()` returns `X-Forwarded-Proto` / `X-Forwarded-Protocol` / `X-Url-Scheme` verbatim, so `WWWRedirect()` and `NonWWWRedirect()` emit `Location` headers with arbitrary schemes (`javascript:`, `data:`). HTTPS redirect variants hardcode `https://` and are not affected. v5 fixed in 5.1.1. | 4.15.2 | https://github.com/advisories/GHSA-23wf-92cp-8pcj |
| CVE-2026-118650 / GHSA-375p-5qhx-8wq4 | High | Incomplete fix of CVE-2026-55677: with `middleware.Static` mounted globally, a `%2F`-encoded path still bypasses route- or group-level guards over files inside the static root. Not traversal outside the root. v5 fixed in 5.4.0. | 4.16.0 | https://github.com/advisories/GHSA-375p-5qhx-8wq4 |
| CVE-2026-118654 / GHSA-3pmx-cf9f-34xr | Moderate | Second bypass of the CVE-2026-55677 fix: encoded dot-dot segments (`/public/%2E%2E/admin/secret.txt`) pass the encoded-separator guard and resolve to a protected path; also bypassed when `UseEscapedPathForMatching=true`. v5 fixed in 5.4.0. | 4.16.0 | https://github.com/advisories/GHSA-3pmx-cf9f-34xr |
| CVE-2026-118657 / GHSA-2ffq-g2xg-c22p | Moderate | `Context.Scheme()` trusts four client-supplied forwarded-scheme headers, so a client reaching the app directly can send `X-Forwarded-Proto: https` to defeat `HTTPSRedirect` and suppress HSTS. v5 fixed in 5.4.0. | 4.16.0 | https://github.com/advisories/GHSA-2ffq-g2xg-c22p |
| CVE-2026-118652 / GHSA-h9g5-28mm-hx3g | Moderate | Reflected XSS: `Context.JSONP` / `JSONPBlob` concatenate the `callback` argument into the JavaScript response with no validation, so routes passing request data as the callback are injectable. v5 fixed in 5.4.0. | 4.16.0 | https://github.com/advisories/GHSA-h9g5-28mm-hx3g |
| CVE-2026-118266 / GHSA-r7w9-592q-9vg4 | Moderate | CSRF bypass: `MethodOverride` accepted safe methods (GET, HEAD, OPTIONS, TRACE) as override targets, so when registered before `CSRF` it rewrote a POST to a safe method and both token and `Sec-Fetch-Site` checks were skipped. v5 fixed in 5.4.0. | 4.16.0 | https://github.com/advisories/GHSA-r7w9-592q-9vg4 |
| CVE-2026-118656 / GHSA-v753-g4cw-jm48 | Moderate | Open redirect: `sanitizeURI` inspected only the first two bytes, so a target such as `/\t/attacker.example` passed the guard and browsers resolved it as an absolute URL. Affects the trailing-slash middleware and the duplicate in `echo.go`. v5 fixed in 5.4.0. | 4.16.0 | https://github.com/advisories/GHSA-v753-g4cw-jm48 |
| CVE-2026-118264 / GHSA-cxf3-9h37-7rr8 | Critical | Proxy middleware opened a raw tunnel on any WebSocket upgrade request before checking the upstream accepted it; if the upstream answered with ordinary HTTP and kept the connection alive, later requests on that connection reached the upstream without Echo's router or route middleware, bypassing authentication enforced only in Echo. Affects 4.0.0 to 4.16.0; v5 fixed in 5.4.1. | 4.16.1 | https://github.com/advisories/GHSA-cxf3-9h37-7rr8 |
| CVE-2026-118262 / GHSA-9969-6676-49h5 | High | Proxy middleware regression (introduced 4.15.0 by PR #2852) retained handlers, goroutines and connections after a WebSocket client disconnected while the upstream stayed open; repeated connections exhaust resources. Affects 4.15.0 to 4.16.0; v5 fixed in 5.4.1. | 4.16.1 | https://github.com/advisories/GHSA-9969-6676-49h5 |
| CVE-2026-118260 / GHSA-f48p-c9v4-h7xv | High | Opt-in `BodyDump` middleware read whole request bodies and retained whole response bodies with no cap, enabling memory-exhaustion DoS. Fix adds `MaxRequestBytes` / `MaxResponseBytes` (default 5 MiB). v4 only. | 4.16.1 | https://github.com/advisories/GHSA-f48p-c9v4-h7xv |
| CVE-2026-118261 / GHSA-h7wr-284f-5qvc | High | Opt-in `Decompress` middleware placed no limit on gzip expansion, so a small compressed body could decode to a very large one (gzip bomb). Fix adds `MaxDecompressedSize` (default 100 MiB). v4 only. | 4.16.1 | https://github.com/advisories/GHSA-h7wr-284f-5qvc |
| CVE-2026-118653 / GHSA-246p-cpwv-v3jq | Moderate | Without `Echo#IPExtractor` (the `echo.New()` default), `RealIP()` trusts client-supplied `X-Forwarded-For` / `X-Real-IP`, so rotating the header gives a fresh `RateLimiter()` bucket per request. From 4.16.3, v4 uses the connection peer unless an extractor is configured. v5 fixed in 5.1.0. | 4.16.3 | https://github.com/advisories/GHSA-246p-cpwv-v3jq |
| CVE-2026-118651 / GHSA-99jh-6h7p-pp36 | Moderate | Proxy middleware forwards an incoming `X-Real-IP` header verbatim to upstreams when `IPExtractor` is unset (the default), letting clients spoof their IP to upstream access controls, rate limits and logs. GitHub lists 4.16.2 as last affected; upstream SECURITY.md names 4.16.3 as the v4 fix. v5 fixed in 5.4.0. | 4.16.3 | https://github.com/advisories/GHSA-99jh-6h7p-pp36 |

*Full package history: https://osv.dev/list?ecosystem=Go&q=github.com/labstack/echo/v4*

## Security Posture Notes

- **Minimum safe v4 release: 4.16.3** (2026-10-30, per proxy.golang.org) clears all 17 mapped v4 advisories. Latest v4 is 4.16.6 (2026-11-20); latest v5 is 5.5.0 (2026-12-12). No Echo CVE is on CISA KEV (catalog 2026.12.23).
- 2026 added 15 GitHub-reviewed v4 records, all filed as upstream labstack/echo advisories and published to the GitHub Advisory Database on 2026-08-25, 2026-10-23 and 2026-10-28. They cluster in four areas: static-file path decoding (CVE-2026-55677 and two bypasses of its fix, plus a double-unescape traversal), trust in client-supplied forwarding headers (scheme, `X-Forwarded-For`, `X-Real-IP`), the Proxy middleware's WebSocket handling (the Critical route-control bypass CVE-2026-118264), and unbounded opt-in `BodyDump` / `Decompress` middleware.
- Behavior change in 4.16.3: without `Echo#IPExtractor`, v4 now uses the connection peer and ignores forwarded client-IP headers. Apps behind a reverse proxy must configure an extractor that trusts only their proxies, or every client shares the proxy's address for rate limiting and logs (upstream SECURITY.md).
- Upstream SECURITY.md (read 2026-12-27): v5 is fully supported; routine v4 bug fixes end **2026-12-31**; security-only fixes for the latest v4 release continue until **2027-12-31**, shipped only as patch releases of the latest v4 version (no backports to older 4.x). The April note that `>=4.15.x` was supported until 2026-12-31 is superseded.
- v5-only records not in the table (they do not affect v4): CVE-2026-25766 / GHSA-pgvm-wxw2-hrv9 (Moderate, Windows backslash traversal in `middleware.Static`, fixed 5.0.3), CVE-2026-118265 / GHSA-h53f-rm2w-w7rg (Moderate, `ExtractIPFromRealIPHeader` trusts the header instead of the peer, fixed 5.4.1) and CVE-2026-118263 / GHSA-x9ff-22gv-65f4 (Moderate, `BodyDump` can discard `BodyLimit` overflow errors, fixed 5.4.1). v5 users need **5.4.1** or later to clear all records listed on this page.
- The legacy pre-modules path `github.com/labstack/echo` is listed as affected by CVE-2026-55677 through 3.3.10 with no fix.
- The main risk surfaces in Echo core remain static file serving, proxy / redirect handling, forwarded-header trust and opt-in body-processing middleware.

## Dependencies of Note

- `golang.org/x/net` and `golang.org/x/crypto` matter because Echo release notes repeatedly pull in security fixes from the Go networking / crypto stack.
- `github.com/labstack/echo-jwt` became the preferred home for JWT middleware after Echo removed JWT middleware from core in `v4.13.0`; security history there should be tracked separately from core Echo.
- Applications using static file middleware on Windows deserve extra scrutiny because the older traversal bug was specifically OS-dependent.

## Open Questions

- Should a future companion page track `github.com/labstack/echo-jwt` separately now that JWT middleware no longer lives in core?
- Are there enough public core-Echo fixes in changelog-only security notes to justify a separate "security-relevant changes without package CVEs" section across Go framework pages?
- Should `github.com/labstack/echo/v5` get its own page now that it has three v5-only advisories and is the only fully supported line?
- What will upstream publish by 2027-06-30 about v4 after security support ends on 2027-12-31?

## Related Pages

- [[go/github.com/gin-gonic/gin]]
- [[go/google.golang.org/grpc]]
- [[go/index]]

---
*Last updated: 2026-12-27 | Sources: 24 (GitHub Advisory Database records for 17 v4 advisories and 3 v5-only advisories, upstream labstack/echo advisories, upstream SECURITY.md, proxy.golang.org version metadata, CISA KEV catalog 2026.12.23, earlier OSV / Go vuln / changelog sources)*
