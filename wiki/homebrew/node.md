# node (Homebrew)

**Registry:** Homebrew (also the Node.js runtime itself; GitHub tracks it as npm package `node`)
**Weekly Downloads:** unknown (formulae.brew.sh blocked in this pass)
**Repository:** https://github.com/nodejs/node · formula https://github.com/Homebrew/homebrew-core/blob/master/Formula/n/node.rb
**Security Contact:** https://github.com/nodejs/node/security/policy (HackerOne)
**Disclosure Policy:** https://nodejs.org/en/security/
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|

*No audits on record.*

## Known Vulnerabilities

Rows below come from the Node.js project's own security-release posts and the OpenJS Foundation CNA records in CVEProject/cvelistV5. Severity is Node.js's rating; CVSS is the CNA base score. "Lines" lists the release lines the project says are affected; end-of-life lines (20.x and older) are always affected and receive no fix. Only one of these (CVE-2026-143945) has a GitHub-reviewed GHSA record.

### 2026-12-17 out-of-band release (26.15.1)

| CVE / Issue | Severity | Description | Lines | Fixed in | Source |
|-------------|----------|-------------|-------|----------|--------|
| CVE-2026-143945 | Critical CVSS 9.8 | Use-after-free in V8's `JSON.parse()`: rejecting certain deeply nested, malformed JSON leaves the parser's handle scopes unwound out of order, so the process keeps running with corrupted memory after the `SyntaxError` (catching it does not help). Remote, unauthenticated crash; the project reproduced a reported RCE exploit against an official 26.15.0 binary (exploit needed an endpoint that echoes the parsed JSON, the exact binary, and no reverse proxy in front). CWE-416 | 26.x, 27.0.0 alphas | 26.15.1 (2026-12-17); 27.0.0-alpha.0.4.0. 24.x and 22.x not affected | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability), [GHSA-x786-6gw9-p85p](https://github.com/advisories/GHSA-x786-6gw9-p85p), [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-143945) |

### 2026-12-09 security release (26.15.0 / 24.24.0 / 22.24.0)

| CVE / Issue | Severity | Description | Lines | Fixed in | Source |
|-------------|----------|-------------|-------|----------|--------|
| CVE-2026-143941 | High CVSS 7.5 | HTTP/2 use-after-free of an in-flight file read when a `respondWithFD()` stream is reset; remote unauthenticated crash, TLS and cleartext, default settings | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143942 | High CVSS 7.5 | TLS client that renegotiates to a different client certificate keeps `socket.authorized: true` even when the new certificate is untrusted (mTLS impersonation) | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143943 | High CVSS 7.4 | Incomplete fix for CVE-2026-106072: a bracketed IPv6 literal skips IP SAN matching, so a DNS-name-only certificate authenticates an IPv6 endpoint | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143948 | High CVSS 7.5 | `crypto`: a PEM public key or certificate with `Proc-Type: 4,ENCRYPTED` / `DEK-Info` headers makes OpenSSL prompt for a pass phrase on stdin/TTY, blocking the event loop | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143884 | Medium CVSS 5.9 | Incomplete fix for CVE-2026-123865: HTTP/2 sessions and sockets can be held open indefinitely (resource exhaustion) | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143936 | Medium CVSS 5.9 | Incomplete fix for CVE-2026-123868: HTTP/2 `maxSessionMemory` bypasses in `OnStreamAfterWrite`, pull mode and `ReadStart` | 26, 24 | 26.15.0 / 24.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-144275 | Medium CVSS 6.2 | Incomplete fix for CVE-2026-123871: proxy credentials still reach `ERR_PROXY_INVALID_CONFIG` error messages when the proxy URL cannot be parsed | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143937 | Medium CVSS 6.8 | TLS-PSK session ticket resumes across server sockets with different PSK identity checks (follow-on to CVE-2026-123872 hardening) | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143938 | Medium CVSS 6.8 | Incomplete fix for CVE-2026-123867: an SNI context with `ca: []` inherits the default mTLS CA instead of trusting no client CA | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143940 | Medium CVSS 6.8 | mTLS session resumption and SNI CRL bypasses: a revoked client certificate is accepted by an SNI context meant to reject it | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143946 | Medium CVSS 6.3 | Permission Model TOCTOU: `fs.readFile` / `writeFile` check a second copy of a Buffer path, so a race reads or writes outside `--allow-fs-read` / `--allow-fs-write` grants | 26 | 26.15.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-144276 | Medium CVSS 6.8 | Incomplete fix for CVE-2026-58040: a certificate that fails a per-request `checkServerIdentity` is accepted for `http.request()` with an explicit `https.Agent` | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-144277 | Medium CVSS 6.3 | Incomplete fix for CVE-2026-48934: resuming a session obtained from a connection whose server identity check failed skips hostname verification | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143947 | Medium CVSS 6.8 | TLS external session cache resumes an mTLS identity on another SNI hostname that does not trust the client certificate | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-143949 | Medium CVSS 4.8 | `net.Server` `blockList` silently dropped when the server is transferred to a Worker (inbound authorization bypass) | 26, 24 | 26.15.0 / 24.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-144283 | Medium CVSS 5.9 | An `https` / `http2` server that refuses a client with `socket.destroy()` in a `'secureConnection'` listener still runs that client's request handler | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |
| CVE-2026-123873 | Low CVSS 3.3 | Permission Model bypass: `v8.setHeapSnapshotNearHeapLimit()` writes heap snapshots outside `--allow-fs-write` | 26, 24, 22 | 26.15.0 / 24.24.0 / 22.24.0 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) |

The 2026-12-09 release also updated bundled llhttp, OpenSSL, undici and zstd on all three lines for public vulnerabilities (not separately mapped here; see [[npm/undici]] and [[homebrew/openssl@3]]).

### 2026-11-11 security release (26.13.1 / 24.22.3 / 22.23.5)

| CVE / Issue | Severity | Description | Lines | Fixed in | Source |
|-------------|----------|-------------|-------|----------|--------|
| CVE-2026-123863 | High CVSS 8.2 | HTTP/2 reachable assertion `CHECK_EQ(current_nghttp2_memory_, 0)` in `~Http2Session()`; any unauthenticated client can abort the server (variant of CVE-2024-27983) | 26, 24 | 26.13.1 / 24.22.3 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123864 | High CVSS 8.1 | HTTPS: a zero-length TLS write re-enters `llhttp_execute()` (use-after-free / OOB read), so the server copies its own heap, including TLS private keys and other users' requests, into the request body. Cleartext `node:http` not affected | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123865 | High CVSS 7.5 | HTTP/2 sessions never clean up if a protocol error occurs during connection shutdown; permanent memory and file-descriptor leak | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123866 | High CVSS 7.5 | HTTP/2 stream teardown use-after-free can send freed response memory, including other connections' response buffers, to the peer | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-126051 | High CVSS 7.5 | TLS server deferred handshake callback use-after-destroy; remote unauthenticated process termination | 26, 24 | 26.13.1 / 24.22.3 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123872 | High CVSS 8.1 | TLS 1.2 renegotiation lets a client change servername to bypass per-host client certificate authentication | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123874 | High CVSS 7.5 | HTTP/2 use-after-free of `Http2Stream` when a `respondWithFile()` / `respondWithFD()` stream is reset during a pending write (memory corruption, TLS and cleartext) | 26, 24 | 26.13.1 / 24.22.3 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123828 | Medium CVSS 5.9 | One-byte heap buffer overflow in HTTP/2 `session.altsvc()` with a long origin | 26, 24 | 26.13.1 / 24.22.3 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123867 | Medium CVSS 4.2 | CA-only SNI client-CA overrides fail open to the default CA, bypassing per-host mTLS authorization | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123868 | Medium CVSS 5.9 | HTTP/2 inbound data queued on an undrained stream is charged to no session budget, so `maxSessionMemory` neither bounds it nor refuses new streams | 26, 24 | 26.13.1 / 24.22.3 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123871 | Medium CVSS 6.2 | Proxy credentials disclosed in `ERR_PROXY_INVALID_CONFIG` error messages | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123877 | Medium CVSS 6.8 | `https.Agent` reuses a cached TLS session authenticated under one CA policy for a later request with a stricter policy | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123875 | Medium CVSS 5.9 | HTTP/2 NULL dereference in `StreamPipe` when a `respondWithFile()` download is cancelled; unauthenticated crash | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123829 | Low CVSS 2.5 | Permission Model: recursive `fs.watch` leaks names of denied descendants | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-123862 | Low CVSS 2.9 | zlib: a pending `params()` plus `destroy()` throws an uncatchable `ERR_INTERNAL_ASSERTION`; a peer disconnecting mid-compression can crash the process | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| CVE-2026-106071 | Low CVSS 3.6 | Permission Model filesystem over-grant via wildcard radix lookup in `--allow-fs-read` / `--allow-fs-write` | 26, 24, 22 | 26.13.1 / 24.22.3 / 22.23.5 | [Node.js advisory](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |

## Security Posture Notes

**Upgrade floor (2026-12-19):** 26.15.1, 24.24.0, 22.24.0 clear every advisory on this page. On 26.x, 26.15.0 is not enough because of CVE-2026-143945. Homebrew's `node` formula is at 26.15.1, and `node@24` / `node@22` are at 24.24.0 / 22.24.0, so current formulae are clear.

**CVE-2026-143945 urgency:** The Node.js project released the fix on Thursday 2026-12-17 outside its normal schedule and announced it after the release. It is not in CISA KEV as of catalog 2026.12.18, and CISA's ADP SSVC entry records exploitation "none" and automatable "yes". The GHSA record references a third-party GitHub repository named for the CVE; this pass did not review it. Reverse proxies reduced exploitability of the reported exploit only; the crash still works behind nginx.

**Patterns:** The November and December 2026 releases are dominated by HTTP/2 memory-safety and resource-exhaustion bugs (`respondWithFile` / `respondWithFD`, `maxSessionMemory`) and TLS client-certificate / session-resumption authorization bypasses. Seven of the December fixes are explicitly incomplete fixes for earlier 2026 CVEs, so expect further follow-ups in these areas. The Permission Model (`--permission`) had four bypasses across the two releases.

Node.js uses the OpenJS Foundation CNA (earlier 2026 records were assigned through HackerOne). GitHub does not normally publish GHSA records for Node.js core, so scanners that rely on the GitHub Advisory Database will miss most rows above.

## Dependencies of Note

- **V8** — the JavaScript engine; CVE-2026-143945 is a V8 bug fixed upstream in commit c00d450dc609 and backported in nodejs/node#68338.
- **OpenSSL** — bundled; updated in the 2026-12-09 release. See [[homebrew/openssl@3]] and [[linux/openssl]].
- **undici** — the bundled `fetch()` implementation; updated in the 2026-11 and 2026-12 releases. See [[npm/undici]].
- **llhttp, nghttp2, zlib, zstd, sqlite** — bundled parsers / codecs with their own advisory streams.

## Open Questions

- Earlier 2026 Node.js security releases (January to October 2026) and the CVEs referenced as parents of the December incomplete fixes (CVE-2026-106072, CVE-2026-58040, CVE-2026-48934) are not yet mapped.
- The specific llhttp, OpenSSL, undici and zstd CVEs pulled in by the 2026-11 and 2026-12 dependency updates are not listed per release in the Node.js posts.
- Homebrew install counts unknown (formulae.brew.sh blocked).

## Related Pages

- [[npm/undici]] — bundled HTTP client / `fetch()`
- [[npm/express]], [[npm/fastify]], [[npm/koa]] — frameworks whose JSON body parsers reach `JSON.parse()`
- [[homebrew/openssl@3]], [[linux/openssl]]
- [[homebrew/index]]

---
*Last updated: 2026-12-19 | Sources: 37 (3 Node.js advisories, 34 CVE records, 1 GHSA)*
