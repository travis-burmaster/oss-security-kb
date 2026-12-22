# Tornado (python)

**Registry:** PyPI
**Weekly Downloads:** ~28,076,659 (last week, as of 2026-05-10; PyPIStats)
**Repository:** https://github.com/tornadoweb/tornado
**Security Contact:** GitHub Security Advisories / Tornado security policy
**Disclosure Policy:** https://github.com/tornadoweb/tornado/security/policy
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-22 | Claude Code advisory-review pass | GitHub-reviewed records published 2026-06-12 to 2026-11-13 not yet on this page | manual mapping of GHSA records and upstream tornadoweb/tornado advisories | 17 added (7 High, 6 Moderate, 4 Low): 3 fixed in 6.5.3, 3 in 6.5.6, 1 in 6.5.7, 3 in 6.5.8, 3 in 6.5.9, 3 in 6.6, 1 in 6.6.1 | https://github.com/tornadoweb/tornado/security/advisories |
| 2026-05-10 | OpenClaw recurring review | package advisory history | public-source advisory mapping using OSV package queries, GitHub Advisory Database / GitHub Security Advisories surfaced through OSV, public CVE/NVD aliases, upstream release/security-policy pages, PyPI metadata, and PyPIStats | 14 public OSV records reviewed; representative history curated across HTTP request smuggling, cookie and multipart denial of service, CRLF / cookie-attribute injection, open redirect, and legacy XSRF-token side-channel behavior | https://osv.dev/list?ecosystem=PyPI&q=tornado |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-f7fv-v9rh-prvc / CVE-2012-2374 / PYSEC-2012-5 | High | `RequestHandler.set_header` allowed CRLF injection / HTTP response splitting via crafted input. | 2.2.1 | https://nvd.nist.gov/vuln/detail/CVE-2012-2374 |
| GHSA-8vpw-mgpf-mpvv / CVE-2014-9720 / PYSEC-2020-213 | High | XSRF token handling could expose a fixed token to BREACH-style side-channel attacks when responses were compressed. | 3.2.2 | https://nvd.nist.gov/vuln/detail/CVE-2014-9720 |
| GHSA-hj3f-6gcp-jg8j / CVE-2023-28370 / PYSEC-2023-75 | Moderate | Open redirect in Tornado could allow crafted URLs to redirect users to attacker-controlled sites. | 6.3.2 | https://github.com/advisories/GHSA-hj3f-6gcp-jg8j |
| GHSA-qppv-j76h-2rpx | Moderate | HTTP parser accepted non-standard characters in `Content-Length` and chunk lengths, creating request-smuggling risk behind parsers with different behavior. | 6.3.3 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-qppv-j76h-2rpx |
| GHSA-753j-mpmx-qq6g | Moderate | Duplicate `Transfer-Encoding: chunked` handling could create request-smuggling risk in some reverse-proxy deployments. | 6.4.1 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-753j-mpmx-qq6g |
| GHSA-w235-7p84-xx57 | Moderate | `CurlAsyncHTTPClient` request-header handling allowed CRLF injection in outgoing headers. | 6.4.1 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-w235-7p84-xx57 |
| GHSA-8w49-h785-mj3c / CVE-2024-52804 | High | HTTP cookie parsing could have quadratic complexity, blocking the event loop and causing denial of service. | 6.4.2 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-8w49-h785-mj3c |
| GHSA-7cx3-6m66-7c5m / CVE-2025-47287 | High | Malformed multipart form data could trigger excessive synchronous warning logging, enabling denial of service. | 6.5 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-7cx3-6m66-7c5m |
| GHSA-qjxf-f2mg-c6mc / CVE-2026-31958 | High | Multipart form parsing lacked a specific part-count limit beyond total body size, allowing synchronous parsing resource exhaustion. | 6.5.5 | https://github.com/advisories/GHSA-qjxf-f2mg-c6mc |
| GHSA-78cv-mqj4-43f7 | Moderate | Incomplete validation of cookie `domain`, `path`, and `samesite` attributes could allow cookie-attribute injection. | 6.5.5 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-78cv-mqj4-43f7 |
| GHSA-fqwm-6jpj-5wxc / CVE-2026-35536 | Moderate | Parallel public advisory for cookie-attribute injection via `RequestHandler.set_cookie` arguments. | 6.5.5 | https://github.com/advisories/GHSA-fqwm-6jpj-5wxc |
| GHSA-pr2v-jx2c-wg9f / CVE-2025-67724 | Moderate | Untrusted data passed as the `reason` argument of `RequestHandler.set_status` or `HTTPError` was used unescaped in the status line (header injection) and in the default error page (reflected XSS). GHSA published 2026-07-20. | 6.5.3 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-pr2v-jx2c-wg9f |
| GHSA-c98p-7wgm-6p64 / CVE-2025-67725 | High | `HTTPHeaders.add` concatenates repeated header values, giving quadratic CPU time; one request can block the event loop. Upstream rates it High only when `max_header_size` is raised above the 64 KB default. GHSA published 2026-07-20. | 6.5.3 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-c98p-7wgm-6p64 |
| GHSA-jhmp-mqwm-3gq8 / CVE-2025-67726 | High | `_parseparam` in `httputil.py` takes quadratic time on `Content-Disposition` parameters with quoted semicolons, so a crafted multipart request stalls the event loop. GHSA published 2026-07-20. | 6.5.3 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-jhmp-mqwm-3gq8 |
| GHSA-3x9g-8vmp-wqvf / CVE-2026-49853 | High | `SimpleAsyncHTTPClient` kept `Authorization` and `auth_*` settings when following a redirect to another origin (`follow_redirects=True` is the default), forwarding credentials to the redirect target. 6.5.6 now drops `Authorization` and `Cookie` on scheme, host or port changes, as libcurl does. CVSS 3.1 7.7. | 6.5.6 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-3x9g-8vmp-wqvf |
| GHSA-mgf9-4vpg-hj56 / CVE-2026-49855 | High | Gzip bomb: decompression had no limit on total decompressed size, so a malicious server can exhaust memory of a `SimpleAsyncHTTPClient` in its default configuration; `HTTPServer` is affected only with `decompress_request=True`. `max_body_size` now applies to the decompressed size. | 6.5.6 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-mgf9-4vpg-hj56 |
| GHSA-cx3h-4qpv-8hc9 / CVE-2026-49854 | Low | Optional C extension `tornado.speedups` `websocket_mask` reads four bytes without checking the mask length, exposing up to 3 bytes of uninitialized memory; reachable from the XSRF token decoder when `xsrf_cookies=True`. Workaround: `TORNADO_EXTENSION=0`. | 6.5.6 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-cx3h-4qpv-8hc9 |
| GHSA-pw6j-qg29-8w7f (no CVE) | Moderate | `CurlAsyncHTTPClient` reuses `pycurl` handles without resetting them, so a client TLS certificate / key or proxy basic-auth credentials set on one request leak onto a later request to a different host. | 6.5.7 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-pw6j-qg29-8w7f |
| GHSA-mpf4-983q-p7j4 / CVE-2026-82397 | High | `application/x-www-form-urlencoded` bodies were parsed with `parse_qs` and no `max_num_fields`, so one separator-heavy body produces tens of millions of fields and stalls the event loop before the handler runs. | 6.5.8 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-mpf4-983q-p7j4 |
| GHSA-8423-8fgw-73vq (no CVE) | Moderate | `parse_multipart_form_data` splits the body before checking `max_parts`, so a small body with many parts allocates a large transient list (pre-auth memory amplification). | 6.5.8 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-8423-8fgw-73vq |
| GHSA-wwv5-g3v4-889x (no CVE) | Low | Incomplete fix for CVE-2026-35536: the deprecated `**kwargs` path of `set_cookie` accepts capitalized attribute names (`Domain=`, `Path=`, `SameSite=`) that skip the 6.5.5 validation, reopening cookie-attribute injection. Affects 6.5.5 to 6.5.7. | 6.5.8 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-wwv5-g3v4-889x |
| GHSA-3hv7-mjh2-fv65 (no CVE) | Moderate | Query-string parsing in `HTTPServerRequest.__init__` had no field-count limit (the 6.5.8 body-parsing cap did not cover it), allowing event-loop-stalling requests. | 6.5.9 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-3hv7-mjh2-fv65 |
| GHSA-c2m8-h5v5-343r (no CVE) | High | `StaticFileHandler` follows symbolic links inside the static root that point outside it, so an unauthenticated request can read arbitrary files where such a symlink exists or can be created (CVSS 4.0 AT:P). | 6.5.9 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-c2m8-h5v5-343r |
| GHSA-chx6-46f5-w4vp (no CVE) | High | `CurlAsyncHTTPClient` had no response-size limit on decompressed bodies (the curl-client sibling of CVE-2026-49855), so a malicious server can drive a client fetching its URL to out-of-memory. | 6.5.9 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-chx6-46f5-w4vp |
| GHSA-pcg2-g6cj-q92c / CVE-2026-116577 | Moderate | Header parsing takes quadratic CPU time on values continued across many obsolete line-folding lines; pre-auth, blocks the IOLoop. Closely related to CVE-2025-67725, whose fix covered repeated headers only. | 6.6 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-pcg2-g6cj-q92c |
| GHSA-r4j5-9xpp-3985 / CVE-2026-115927 | Moderate | Chunked request bodies of millions of 1-byte chunks are processed without yielding to the event loop (close to a minute of blocking near the 100 MB default `max_body_size`) and use far more memory than their size. | 6.6 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-r4j5-9xpp-3985 |
| GHSA-pw9p-v7r6-gx4p / CVE-2026-116578 | Low | Open redirect in `RedirectHandler` when a URL-template substitution can control the scheme or host, for example through protocol-relative `//host` paths. | 6.6 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-pw9p-v7r6-gx4p |
| GHSA-5cjw-f85j-cv6r / CVE-2026-126347 | Low | Incomplete fix for CVE-2026-116578: browsers treat three or more leading slashes as protocol-relative but Python `urllib` does not, so the 6.6 open-redirect check could be bypassed; 6.6.1 also fixes a regression in the 6.6 change. | 6.6.1 | https://github.com/tornadoweb/tornado/security/advisories/GHSA-5cjw-f85j-cv6r |

*Representative pre-2026 history plus every GitHub-reviewed record published through 2026-12-22; full package query: https://osv.dev/list?ecosystem=PyPI&q=tornado*

## Security Posture Notes

- Tornado combines web framework, HTTP client/server, and asynchronous networking surfaces, so its package-level advisory history spans both inbound request parsing and outbound client/header behavior.
- The most important recurring class in the public record is HTTP boundary interpretation: request-smuggling advisories depend on parser differences between Tornado and front-end proxies, while CRLF records affect response or client-request header construction.
- Denial-of-service issues concentrate around synchronous work in the event loop: cookie parsing, multipart parsing, and warning/logging behavior can affect all requests served by the same process.
- Cookie handling appears in multiple independent roles: parsing untrusted request cookies, generating `Set-Cookie` attributes, and older XSRF-token behavior.
- The 2026 cookie-attribute records appear closely related in public sources; keep them linked rather than treating them as separate bug classes unless upstream advisory text differentiates them further.
- Downstream distributions may backport fixes under older version numbers, so distro package users should map vendor package versions to vendor security advisories before relying on upstream semver alone.

- 2026-12-22 update: GitHub reviewed 17 more Tornado advisories between 2026-06-12 and 2026-11-13, each with an upstream tornadoweb/tornado advisory. Eleven are event-loop or memory denial of service (header coalescing and line folding, multipart and urlencoded parsing, query strings, tiny chunks, and client-side gzip bombs in both HTTP clients). Three expose credentials or memory from the HTTP clients (cross-origin `Authorization` forwarding in `SimpleAsyncHTTPClient`, `pycurl` handle reuse in `CurlAsyncHTTPClient`, and a `speedups` out-of-bounds read). `StaticFileHandler` symlink traversal (GHSA-c2m8-h5v5-343r, High) can read files outside the static root. Three records fix earlier fixes: cookie-attribute injection (GHSA-wwv5-g3v4-889x reopens CVE-2026-35536), the `RedirectHandler` open redirect (CVE-2026-126347 reopens CVE-2026-116578) and header line folding (CVE-2026-116577 follows CVE-2025-67725). The three 2025 CVEs fixed in 6.5.3 were only reviewed by GitHub on 2026-07-20. Six of the 17 have no CVE. 6.6.1 is the minimum release that clears every mapped advisory; the 6.5 line stops at 6.5.9 and receives none of the four 6.6 / 6.6.1 fixes. Latest PyPI release is 6.6.2 (2026-12-02). No Tornado CVE is on CISA KEV (2026.12.18).

## Dependencies of Note

- Reverse-proxy deployments should treat Tornado's HTTP parser behavior as a trust boundary and verify normalization of `Transfer-Encoding`, `Content-Length`, and chunk framing at the edge.
- Applications accepting large or attacker-controlled multipart uploads should review Tornado's current multipart limits and event-loop impact.
- Code that passes user-controlled data to response headers, client headers, redirects, or cookie attributes deserves focused review even when the framework version is current.

## Open Questions

- Several 2026 records (GHSA-pw6j, -8423, -wwv5, -3hv7, -c2m8, -chx6) have no CVE; recheck for CVE assignment on the next pass.
- Weekly downloads were not refreshed (pypistats.org unreachable since 2026-11-24).

- Should the KB split Tornado client-side issues (`CurlAsyncHTTPClient`, redirects, outbound headers) from server-side request parser issues once component-level pages are supported?
- Are major downstream frameworks or services embedding Tornado in reverse-proxy-sensitive positions where parser-differential advisories should be cross-linked?
- Should duplicate / parallel 2026 cookie-attribute records be normalized into one canonical row if GitHub Advisory Database and CVE metadata converge?

## Related Pages

- [[python/aiohttp]]
- [[python/twisted]]
- [[python/django]]
- [[python/requests]]
- [[python/index]]

---
*Last updated: 2026-12-22 | Sources: 17 GitHub-reviewed records and their upstream tornadoweb/tornado advisories, PyPI JSON 2026-12-22, CISA KEV 2026.12.18, plus the 2026-05-10 sources (OSV package query, GitHub Advisory Database / GHSA pages, public CVE/NVD aliases, upstream security policy / releases, PyPI metadata, PyPIStats downloads)*
