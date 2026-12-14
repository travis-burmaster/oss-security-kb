# undici (npm)

**Registry:** npm
**Weekly Downloads:** ~80,083,000 (2026-04-09 to 2026-04-15; not refreshed 2026-12-14 because api.npmjs.org is blocked)
**Repository:** https://github.com/nodejs/undici
**Security Contact:** https://github.com/nodejs/undici/security
**Disclosure Policy:** https://github.com/nodejs/undici/blob/main/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-14 | Claude Code nightly advisory review | public advisory refresh | public-source curation (GitHub Advisory Database records from a sparse clone current to 2026-12-14 03:37 UTC, npm registry metadata, CISA KEV catalog 2026.12.11) | Added 33 GHSA records published 2026-06-18 to 2026-10-27 (13 High, 15 Moderate, 5 Low); page now maps 56. TLS validation bypasses through dropped options, shared-cache cross-user disclosure, cookie / header injection, and WebSocket / decompression DoS. | `raw/advisory-review-20261214-0459/notes.md` |
| 2026-04-16 | OpenClaw recurring review | package advisory curation | public-source curation (OSV.dev, GitHub Advisory Database / public GHSA pages, public CVE aliases, upstream SECURITY.md, npm registry metadata, npm downloads API, local proxy draft assist) | 22 published records mapped; recurring themes were redirect credential leakage, CRLF / request-smuggling style header handling, parser-driven DoS, and newer WebSocket / decompression bugs across maintained major lines | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-1525 / GHSA-2mjp-6q6p-2qxm | Moderate | Duplicate case-variant `Content-Length` headers could reach the wire together, enabling malformed-request handling and request / response smuggling risk in some intermediary-backed deployments. | 6.24.0, 7.24.0 | https://github.com/nodejs/undici/security/advisories/GHSA-2mjp-6q6p-2qxm |
| CVE-2024-24758 / GHSA-3787-6prv-h9w3 | Low | `fetch()` did not clear `Proxy-Authorization` on cross-origin redirects, so sensitive proxy credentials could leak to an unintended destination. | 5.28.3, 6.6.1 | https://github.com/nodejs/undici/security/advisories/GHSA-3787-6prv-h9w3 |
| CVE-2022-31150 / GHSA-3cvr-822r-rqcc | Moderate | Older releases accepted CRLF injection in request headers, allowing header-splicing style abuse when untrusted input reached header construction. | 5.8.0 | https://github.com/nodejs/undici/security/advisories/GHSA-3cvr-822r-rqcc |
| CVE-2024-38372 / GHSA-3g92-w8c5-73pq | Low | Public advisory records describe a data leak when applications called `response.arrayBuffer()` on attacker-influenced responses. | 6.19.2 | https://github.com/nodejs/undici/security/advisories/GHSA-3g92-w8c5-73pq |
| CVE-2026-1527 / GHSA-4992-7rv2-5pvq | Moderate | The `upgrade` option could be abused for CRLF injection, extending the package's long-running header-validation risk pattern. | 6.24.0, 7.24.0 | https://github.com/nodejs/undici/security/advisories/GHSA-4992-7rv2-5pvq |
| CVE-2023-23936 / GHSA-5r9g-qh6m-jxff | Moderate | The public advisory set records CRLF injection through the `Host` / authority handling path until `5.19.1`. | 5.19.1 | https://github.com/nodejs/undici/security/advisories/GHSA-5r9g-qh6m-jxff |
| CVE-2022-35949 / GHSA-8qr4-xgw6-wmr3 | Moderate | `undici.request()` could be turned into SSRF when callers passed an absolute URL through `pathname`, breaking the expected authority boundary. | 5.8.2 | https://github.com/nodejs/undici/security/advisories/GHSA-8qr4-xgw6-wmr3 |
| CVE-2024-24750 / GHSA-9f24-jqhm-jfcw | Moderate | `fetch(url)` could leak memory under attacker-influenced input, creating a denial-of-service path for long-running clients. | 6.6.1 | https://github.com/nodejs/undici/security/advisories/GHSA-9f24-jqhm-jfcw |
| CVE-2024-30261 / GHSA-9qxr-qj54-h672 | Low | `fetch()` integrity handling was too lax when an algorithm was specified with an invalid hash value, so integrity enforcement could fail open in some cases. | 5.28.4, 6.11.1 | https://github.com/nodejs/undici/security/advisories/GHSA-9qxr-qj54-h672 |
| CVE-2025-22150 / GHSA-c76h-2ccp-4975 | Moderate | Insufficient randomness in boundary generation weakened multipart request unpredictability until fixes landed across 5.x, 6.x, and 7.x. | 5.28.5, 6.21.1, 7.2.3 | https://github.com/nodejs/undici/security/advisories/GHSA-c76h-2ccp-4975 |
| CVE-2025-47279 / GHSA-cxrh-j4jr-qwg3 | Low | Malformed certificate data could trigger a denial of service during TLS handling. | 5.29.0, 6.21.2, 7.5.0 | https://github.com/nodejs/undici/security/advisories/GHSA-cxrh-j4jr-qwg3 |
| CVE-2026-1528 / GHSA-f269-vfmq-vjvj | High | A malicious WebSocket frame length could overflow parsing logic and crash the client. | 6.24.0, 7.24.0 | https://github.com/nodejs/undici/security/advisories/GHSA-f269-vfmq-vjvj |
| CVE-2022-35948 / GHSA-f772-66g8-q5h3 | Moderate | Older releases were vulnerable to CRLF injection through `Content-Type`, again showing how sensitive undici's low-level header-construction surface can be. | 5.8.2 | https://github.com/nodejs/undici/security/advisories/GHSA-f772-66g8-q5h3 |
| CVE-2026-22036 / GHSA-g9mf-h72j-4rw9 | Moderate | Public records describe an unbounded decompression chain in HTTP response handling that could drive resource exhaustion through crafted `Content-Encoding` behavior. | 6.23.0, 7.18.2 | https://github.com/nodejs/undici/security/advisories/GHSA-g9mf-h72j-4rw9 |
| CVE-2024-30260 / GHSA-m4v8-wqvr-p9f7 | Low | The non-`fetch()` APIs (`dispatch`, `request`, `stream`, `pipeline`) also failed to clear `Proxy-Authorization` across cross-origin redirects until coordinated fixes landed. | 5.28.4, 6.11.1 | https://github.com/nodejs/undici/security/advisories/GHSA-m4v8-wqvr-p9f7 |
| CVE-2022-32210 / GHSA-pgw7-wx7w-2w33 | High | `ProxyAgent` allowed a man-in-the-middle condition in affected proxy-mediated deployments. | 5.5.1 | https://github.com/nodejs/undici/security/advisories/GHSA-pgw7-wx7w-2w33 |
| CVE-2026-2581 / GHSA-phc3-fgpg-7m6h | Moderate | `DeduplicationHandler` response buffering could grow without bound, enabling memory-consumption denial of service. | 7.24.0 | https://github.com/nodejs/undici/security/advisories/GHSA-phc3-fgpg-7m6h |
| CVE-2022-31151 / GHSA-q768-x9m6-m9qp | Low | Older releases failed to clear `cookie` headers on cross-host / cross-origin redirects, exposing session material to the wrong destination. | 5.8.0 | https://github.com/nodejs/undici/security/advisories/GHSA-q768-x9m6-m9qp |
| CVE-2023-24807 / GHSA-r6ch-mqf9-qc9w | High | Header parsing contained a regular-expression denial-of-service path until `5.19.1`. | 5.19.1 | https://github.com/nodejs/undici/security/advisories/GHSA-r6ch-mqf9-qc9w |
| CVE-2026-2229 / GHSA-v9p9-hfj2-hcw8 | High | Invalid `server_max_window_bits` values could trigger an unhandled exception in the WebSocket client. | 6.24.0, 7.24.0 | https://github.com/nodejs/undici/security/advisories/GHSA-v9p9-hfj2-hcw8 |
| CVE-2026-1526 / GHSA-vrm6-8vpv-qv8q | High | WebSocket `permessage-deflate` decompression could consume unbounded memory when fed malicious compressed input. | 6.24.0, 7.24.0 | https://github.com/nodejs/undici/security/advisories/GHSA-vrm6-8vpv-qv8q |
| CVE-2023-45143 / GHSA-wqq4-5wpv-mx2g | Low | `fetch()` failed to clear `cookie` headers on cross-origin redirects until `5.26.2`, reinforcing the package's repeated redirect-boundary mistakes. | 5.26.2 | https://github.com/nodejs/undici/security/advisories/GHSA-wqq4-5wpv-mx2g |
| GHSA-38rv-x7px-6hhq / CVE-2026-9675 | High | WebSocket client denial of service: cumulative fragment size limit can be bypassed. | 8.5.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-38rv-x7px-6hhq) (published 2026-06-18) |
| GHSA-pr7r-676h-xcf6 / CVE-2026-9678 | Moderate | Shared cache whitespace handling bypass leads to cross-user information disclosure. | 8.5.0 / 7.28.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-pr7r-676h-xcf6) (published 2026-06-18) |
| GHSA-vmh5-mc38-953g / CVE-2026-9697 | High | SOCKS5 `ProxyAgent` drops `requestTls`, bypassing TLS certificate validation. | 8.5.0 / 7.28.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-vmh5-mc38-953g) (published 2026-06-18) |
| GHSA-35p6-xmwp-9g52 / CVE-2026-6733 | Low | HTTP response queue poisoning through keep-alive socket reuse. | 8.5.0 / 7.28.0 / 6.27.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-35p6-xmwp-9g52) (published 2026-06-19) |
| GHSA-g8m3-5g58-fq7m / CVE-2026-11525 | Low | Permissive substring matching downgrades the `Set-Cookie` `SameSite` attribute. | 8.5.0 / 7.28.0 / 6.27.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-g8m3-5g58-fq7m) (published 2026-06-19) |
| GHSA-hm92-r4w5-c3mj / CVE-2026-6734 | High | SOCKS5 proxy pool reuse routes requests to the wrong origin. | 8.2.0 / 7.28.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-hm92-r4w5-c3mj) (published 2026-06-19) |
| GHSA-p88m-4jfj-68fv / CVE-2026-9679 | Moderate | HTTP header injection through `Set-Cookie` percent-decoding. | 8.5.0 / 7.28.0 / 6.27.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-p88m-4jfj-68fv) (published 2026-06-19) |
| GHSA-vxpw-j846-p89q / CVE-2026-12151 | High | WebSocket client denial of service: fragment count limit can be bypassed. | 8.5.0 / 7.28.0 / 6.27.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-vxpw-j846-p89q) (published 2026-06-19) |
| GHSA-4cwx-7wf7-3272 / CVE-2026-13697 | High | Degenerate `private` cache directives cause cross-user information disclosure and a parse-time crash. | 8.9.0 / 7.29.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-4cwx-7wf7-3272) (published 2026-08-03) |
| GHSA-8xcm-r25x-g524 / CVE-2026-16728 | Moderate | Retry interceptor desynchronizes downstream responses. | 8.9.0 / 7.29.0 / 6.28.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-8xcm-r25x-g524) (published 2026-08-03) |
| GHSA-jr45-8vmc-qm54 / CVE-2026-14643 | Moderate | Whitespace around `=` in `Cache-Control` directives causes cross-user information disclosure from the cache. | 8.9.0 / 7.29.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-jr45-8vmc-qm54) (published 2026-08-03) |
| GHSA-m8rv-5g2x-5cg5 / CVE-2026-15157 | Moderate | CRLF injection through the `type` property of a blob-like request body. | 8.9.0 / 7.29.0 / 6.28.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-m8rv-5g2x-5cg5) (published 2026-08-03) |
| GHSA-v3r7-h72x-cjcm / CVE-2026-16729 | Moderate | Cookie attribute injection through an unsanitized `domain` and unparsed `setCookie` fields. | 8.9.0 / 7.29.0 / 6.28.0 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-v3r7-h72x-cjcm) (published 2026-08-03) |
| GHSA-3wwx-pv8p-q78v / CVE-2026-85024 | Moderate | Unhandled error in WebSocket `permessage-deflate` decompression crashes the process (denial of service). | 8.10.2 / 7.29.1 / 6.28.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-3wwx-pv8p-q78v) (published 2026-09-28) |
| GHSA-2gqq-gqf2-x968 / CVE-2026-84947 | Low | Dump interceptor truncates oversized chunked responses. | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-2gqq-gqf2-x968) (published 2026-09-29) |
| GHSA-2jfj-6hjv-fm6j / CVE-2026-84933 | Moderate | Shared caches store `Set-Cookie` responses, disclosing cookies across users. | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-2jfj-6hjv-fm6j) (published 2026-09-29) |
| GHSA-3xpg-4rpp-hhhm / CVE-2026-84890 | Moderate | Unbounded decompression of compressed responses (denial of service). | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-3xpg-4rpp-hhhm) (published 2026-09-29) |
| GHSA-8436-99hf-9mmv / CVE-2026-85008 | Low | Cache stores and replays responses to unsafe HTTP methods. | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-8436-99hf-9mmv) (published 2026-09-29) |
| GHSA-pmjh-fq2x-6v4x / CVE-2026-18149 | Moderate | Orphaned `RetryHandler` response body causes denial of service. | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-pmjh-fq2x-6v4x) (published 2026-09-29) |
| GHSA-r53p-7pc4-xj5r / CVE-2026-18540 | Low | Retry interceptor allows downstream response splitting. | 8.10.2 / 7.29.1 / 6.28.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-r53p-7pc4-xj5r) (published 2026-09-29) |
| GHSA-rfgv-xxqx-mfg5 / CVE-2026-19534 | High | A server-selected WebSocket subprotocol that the client did not request crashes the client (denial of service). | 8.10.2 / 7.29.1 / 6.28.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-rfgv-xxqx-mfg5) (published 2026-09-29) |
| GHSA-rx4f-c7p8-82vq / CVE-2026-85014 | Moderate | `WebSocketStream` unclean close causes denial of service. | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-rx4f-c7p8-82vq) (published 2026-09-29) |
| GHSA-vp8m-p9jh-q5pm / CVE-2026-85152 | High | Interceptors lack origin isolation, allowing cross-origin cache poisoning (8.10.0 to 8.10.1 only). | 8.10.2 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-vp8m-p9jh-q5pm) (published 2026-09-29) |
| GHSA-w293-vg96-wgc3 / CVE-2026-84961 | High | `BalancedPool` drops connect options, bypassing TLS certificate validation. | 8.10.2 / 7.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-w293-vg96-wgc3) (published 2026-09-29) |
| GHSA-4qv8-2p9j-2685 / CVE-2026-109924 | Moderate | Unbounded memory use in the `EventSource` parser (denial of service). | 8.12.2 / 7.30.1 / 6.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-4qv8-2p9j-2685) (published 2026-10-23) |
| GHSA-f72v-6w45-q472 / CVE-2026-109841 | Moderate | Subresource Integrity check bypassed with non-lowercase algorithm tokens. | 8.12.2 / 7.30.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-f72v-6w45-q472) (published 2026-10-23) |
| GHSA-xjj6-f33q-929c / CVE-2026-109869 | High | Unhandled error on excessive `Content-Encoding` values (denial of service). | 8.12.2 / 7.30.1 / 6.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-xjj6-f33q-929c) (published 2026-10-23) |
| GHSA-2m5v-pch6-74hx / CVE-2026-109383 | High | `Agent` drops `tls` options, bypassing TLS certificate validation. | 8.12.2 / 7.30.1 / 6.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-2m5v-pch6-74hx) (published 2026-10-27) |
| GHSA-4w7w-5xrc-9h26 / CVE-2026-109829 | High | Cross-origin redirects cause cache poisoning and cross-user disclosure. | 8.12.2 / 7.30.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-4w7w-5xrc-9h26) (published 2026-10-27) |
| GHSA-55wc-3pg8-jfw6 / CVE-2026-87029 | Moderate | Unhandled exception in the decompress interceptor (denial of service). | 8.12.2 / 7.30.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-55wc-3pg8-jfw6) (published 2026-10-27) |
| GHSA-9fm3-97px-rjf6 / CVE-2026-109932 | Moderate | WebSocket client buffers automatic PONG replies without bound (denial of service). | 8.12.2 / 7.30.1 / 6.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-9fm3-97px-rjf6) (published 2026-10-27) |
| GHSA-qq8j-7v2v-3rwp / CVE-2026-109855 | High | Failed HTTP/2 WebSocket handshake crashes the client (8.11.0 to 8.11.1 only). | 8.11.2 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-qq8j-7v2v-3rwp) (published 2026-10-27) |
| GHSA-qrxm-fqhp-jwvm / CVE-2026-87018 | High | TLS 1.2 renegotiation that changes the server certificate causes denial of service. | 8.12.2 / 7.30.1 / 6.29.1 | [GHSA](https://github.com/nodejs/undici/security/advisories/GHSA-qrxm-fqhp-jwvm) (published 2026-10-27) |

## Security Posture Notes

- Public evidence shows a broad but coherent vulnerability pattern rather than random one-offs. The biggest recurring themes are **redirect-boundary credential handling**, **header / request-construction validation**, and **resource-exhaustion bugs** in parser, buffering, decompression, and WebSocket code.
- That pattern fits undici's role: it sits very close to the HTTP wire format, proxy handling, and the Node.js `fetch()` compatibility layer, so small implementation mistakes can become protocol-boundary security bugs.
- The package is high-blast-radius infrastructure. Weekly npm downloads in this pass were ~80.1M, and undici also matters beyond direct npm installs because it underpins modern Node.js HTTP client behavior and is closely associated with the platform's `fetch()` stack.
- The advisory trail shows active maintenance across multiple major lines instead of "fix only latest" behavior. Several 2024-2026 records list coordinated fixes for both 5.x/6.x or 6.x/7.x, which is a good signal for downstream users pinned below latest.
- Upstream publishes a `SECURITY.md` and uses GitHub Security Advisories, which gives the package a cleaner public disclosure path than many similarly critical npm transport libraries.
- **2026-12-14 refresh.** GitHub published 33 more undici advisories between 2026-06-18 and 2026-10-27. Their fixes shipped in the 8.5.0 / 7.28.0 / 6.27.0 (2026-06-15), 8.9.0 / 7.29.0 / 6.28.0 (2026-07-24), 8.10.2 / 7.29.1 / 6.28.1 (2026-09-04) and 8.12.2 / 7.30.1 / 6.29.1 (2026-10-15) releases; 8.2.0 fixed the 8.x side of GHSA-hm92-r4w5-c3mj and 8.11.2 fixed the 8.11.x-only GHSA-qq8j-7v2v-3rwp. 13 are High, 15 Moderate, 5 Low. None is Critical and none is on CISA KEV (catalog 2026.12.11).
- Three High advisories are TLS certificate validation bypasses where a dispatcher silently dropped TLS or connect options: SOCKS5 `ProxyAgent` (`requestTls`, CVE-2026-9697), `BalancedPool` (CVE-2026-84961) and `Agent` (`tls`, CVE-2026-109383, affecting 4.0.0 onward). Code that passes custom CA or `rejectUnauthorized` settings through these dispatchers should be on a fixed release.
- The 7.x/8.x cache interceptor produced a cluster of cross-user disclosure and poisoning bugs (whitespace and `private` directive parsing, cached `Set-Cookie`, unsafe-method replay, cross-origin redirects, missing origin isolation). These matter for server-side code that shares one cache across users.
- **Minimum safe versions for the 56 mapped advisories:** 8.12.2 on 8.x, 7.30.1 on 7.x and 6.29.1 on 6.x. npm registry metadata on 2026-12-14 shows `latest` 8.14.1, `seven` 7.30.5 and `six` 6.29.2. The 5.x line (`five` dist-tag 5.29.0) gets no fixes: several 2026 advisories (for example GHSA-2m5v-pch6-74hx, GHSA-qrxm-fqhp-jwvm, GHSA-9fm3-97px-rjf6) list affected ranges that start in 4.x or 5.x with the first fix in 6.x.

## Recommendations for Developers

1. **Run 8.12.2 / 7.30.1 / 6.29.1 or newer.** Those are the lowest releases that clear every advisory mapped as of 2026-12-14; 5.x has no fixed release for several 2026 records.
2. **Treat upgrades as security-sensitive even when the changelog sounds protocol-specific.** For undici, many bugs live in low-level redirect, header, proxy, decompression, and WebSocket behavior that application owners may not realize they depend on.
3. **Be especially careful with user-controlled headers, redirect targets, proxy configuration, and upgrade / WebSocket paths.** Those are the most visibly repeated bug classes in the public advisory set.
4. **Check Node.js runtime exposure, not just direct package.json usage.** Undici is often present indirectly through frameworks, tooling, or platform integrations.
5. **Prioritize memory / resource guards at the application layer** for response buffering, decompression, and WebSocket traffic, because several newer advisories were denial-of-service issues rather than classic input-validation bugs.

## Dependencies of Note

- `undici` is not just another HTTP client dependency; it is part of the modern Node.js transport stack and has a wider ecosystem footprint than direct npm install counts alone suggest.
- Its position near `fetch()`, proxies, HTTP upgrade flows, and WebSockets means downstream risk depends heavily on how wrappers and runtimes expose those features.

## Open Questions

- Which Node.js release lines bundled vulnerable undici snapshots long enough to matter for users who never declared `undici` directly?
- Should the KB eventually track undici separately as both an npm package and a Node runtime component, given the overlap but non-identical upgrade paths?
- undici shipped 7.30.2 to 7.30.5, 6.29.2 and 8.12.3 to 8.14.1 between 2026-10-19 and 2026-12-04 with no matching GitHub-reviewed advisory as of 2026-12-14. Do any of those carry repository-level advisories not yet in the GitHub Advisory Database?
- Which Node.js releases bundled the fixed undici versions for the 2026-06 to 2026-10 batches?
- Are there additional public maintainer notes or release-post explanations that would sharpen the chronology of the 2026 WebSocket and decompression bug cluster?

## Related Pages

- [[npm/follow-redirects]]
- [[npm/axios]]
- [[python/requests]]
- [[python/urllib3]]
- [[npm/ws]]
- [[npm/index]]

---
*Last updated: 2026-12-14 | Sources: 9 (GitHub Advisory Database sparse clone 2026-12-14 for the 33 records added that day, CISA KEV catalog 2026.12.11, OSV.dev package query for npm/undici, GitHub Advisory Database / public GHSA pages for 22 published records, public CVE aliases surfaced through OSV, upstream SECURITY.md, npm registry metadata, npm downloads API, local proxy draft assist via the configured Claude-compatible proxy at 127.0.0.1:8319 used only as a drafting aid)*
