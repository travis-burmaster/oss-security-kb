# ws (npm)

**Registry:** npm
**Weekly Downloads:** ~184,200,000 (2026-04-07 to 2026-04-13; not refreshed 2026-12-04, npm downloads API returned no data)
**Repository:** https://github.com/websockets/ws
**Security Contact:** security@3rd-Eden.com
**Disclosure Policy:** https://github.com/websockets/ws/security/policy
**Current Status:** advisory mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-31 | nightly advisory review | GitHub-reviewed advisories published 2026-12-30 to 2026-12-31 | public-source curation (GitHub Advisory Database clone, npm registry metadata) | Added 4 High DoS advisories (CVE-2026-162250 to CVE-2026-162253); page now maps 12 records; 5.2.10 / 6.2.9 / 7.5.16 / 8.23.4 clear all | [GHSA-8862-65x6-997w](https://github.com/advisories/GHSA-8862-65x6-997w) |
| 2026-12-04 | nightly advisory review | GitHub-reviewed advisories published 2026-05 to 2026-12-04 | public-source curation (GitHub Advisory Database clone, npm registry metadata) | Added 3 advisories (2 High DoS, 1 Moderate memory disclosure); page now maps 8 records | [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr) |
| 2026-04-14 | OpenClaw recurring review | package advisory curation | public-source curation (OSV.dev, GitHub Advisory Database, public repository security advisories, upstream release notes, npm registry metadata) | 5 published records mapped; repeated header-parser and resource-exhaustion history confirmed | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-2mhh-w6q8-5hxw / CVE-2016-10518 | Low | A non-Buffer argument to `client.ping()` could cause allocation of a non-zeroed buffer and remote memory disclosure in older releases. | 1.0.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-2mhh-w6q8-5hxw), [1.0.1 release](https://github.com/websockets/ws/releases/tag/1.0.1) |
| GHSA-6663-c963-2gqg / CVE-2016-10542 | High | Older releases did not appropriately limit large incoming websocket payloads, enabling denial of service; public mitigation guidance also points to the `maxPayload` option. | 1.1.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-6663-c963-2gqg) |
| GHSA-5v72-xg48-5rpm | High | A crafted `Sec-WebSocket-Extensions` header using `Object.prototype` property names could crash the server during extension parsing. | 1.1.5 and 3.3.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-5v72-xg48-5rpm), [3.3.1 release](https://github.com/websockets/ws/releases/tag/3.3.1) |
| GHSA-6fc8-4gx4-v693 / CVE-2021-32640 | Moderate | A crafted `Sec-Websocket-Protocol` header could trigger regex-based denial of service; the fix was backported across the 5.x, 6.x, and 7.x lines. | 5.2.3 / 6.2.2 / 7.4.6 | [GitHub Advisory Database](https://github.com/advisories/GHSA-6fc8-4gx4-v693), [7.4.6 release](https://github.com/websockets/ws/releases/tag/7.4.6) |
| GHSA-3h5v-q93c-6h6q / CVE-2024-37890 | High | A request with enough HTTP headers to exceed `server.maxHeadersCount` could crash a `ws` server; the fix was backported across maintained major lines. | 5.2.4 / 6.2.3 / 7.5.10 / 8.17.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-3h5v-q93c-6h6q), [8.17.1 release](https://github.com/websockets/ws/releases/tag/8.17.1) |
| GHSA-58qx-3vcg-4xpx / CVE-2026-45736 | Moderate (CVSS 3.1 AV:N/AC:H/PR:H) | Uninitialized memory disclosure in the 8.x line. | 8.20.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-58qx-3vcg-4xpx) |
| GHSA-96hv-2xvq-fx4p / CVE-2026-48779 | High | Memory exhaustion denial of service from many tiny message fragments and data chunks; fixed on every maintained major line. | 5.2.5 / 6.2.4 / 7.5.11 / 8.21.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-96hv-2xvq-fx4p) |
| GHSA-37g9-w4hg-h9qr / CVE-2026-140009 | High | Memory exhaustion denial of service through unbounded automatic pong responses to pings; the advisory's workaround is rate limiting with heartbeats or setting `autoPong: false` where available. | 5.2.8 / 6.2.7 / 7.5.14 / 8.23.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), [fix commit](https://github.com/websockets/ws/commit/ace7248f685b10a87eff882e66c5b37fbee03d63) |
| GHSA-rx28-c24h-x234 / CVE-2026-162253 | High (CVSS 3.1 7.5) | Memory exhaustion: a peer sends an incomplete fragmented message and forces the receiver to retain a large backing buffer per fragment, while only a few bytes per fragment count toward `maxPayload`. Published 2026-12-30. | 5.2.9 / 6.2.8 / 7.5.15 / 8.23.2 | [GHSA](https://github.com/advisories/GHSA-rx28-c24h-x234), [upstream advisory](https://github.com/websockets/ws/security/advisories/GHSA-rx28-c24h-x234) |
| GHSA-w7p6-25gg-jppr / CVE-2026-162252 | High (CVSS 3.1 7.5) | Properly timed frames with `permessage-deflate` trigger an uncaught `TypeError` that crashes the receiving process (affects 5.0.0 and later). Published 2026-12-30. | 5.2.9 / 6.2.8 / 7.5.15 / 8.23.2 | [GHSA](https://github.com/advisories/GHSA-w7p6-25gg-jppr), [upstream advisory](https://github.com/websockets/ws/security/advisories/GHSA-w7p6-25gg-jppr) |
| GHSA-8862-65x6-997w / CVE-2026-162250 | High (CVSS 3.1 7.5) | With `permessage-deflate` enabled, zlib inflation continues after the payload limit is exceeded, so compact frames (under 5% of the maximum message size on the wire) cause gigabytes of work per frame and starve other connections (affects 2.0.0 and later). Published 2026-12-31. | 5.2.10 / 6.2.9 / 7.5.16 / 8.23.4 | [GHSA](https://github.com/advisories/GHSA-8862-65x6-997w), [upstream advisory](https://github.com/websockets/ws/security/advisories/GHSA-8862-65x6-997w) |
| GHSA-25qv-j4h4-x525 / CVE-2026-162251 | High (CVSS 3.1 7.5) | Quadratic time when processing many tiny buffered chunks blocks the receiver's event loop for seconds; easiest over TLS, where each record reaches the application as its own chunk (affects 2.0.0 and later). Published 2026-12-31. | 5.2.10 / 6.2.9 / 7.5.16 / 8.23.4 | [GHSA](https://github.com/advisories/GHSA-25qv-j4h4-x525), [upstream advisory](https://github.com/websockets/ws/security/advisories/GHSA-25qv-j4h4-x525) |

## Security Posture Notes

- `ws` has a long public security history, but the pattern is fairly consistent: network-triggerable denial of service and parser-boundary bugs in HTTP upgrade headers or websocket payload handling, rather than a sprawling mix of unrelated vulnerability classes.
- The upstream security-policy page publicly lists a disclosure address and also records a concise timeline of four security events: the 2016 buffer disclosure, the 2017 `Sec-WebSocket-Extensions` DoS, the 2021 `Sec-Websocket-Protocol` ReDoS, and the 2024 header-count crash. That makes the project's public response trail unusually easy to verify.
- Public release and advisory material shows active backporting discipline across older major lines. Both the 2021 ReDoS and 2024 header-count DoS were fixed on several supported branches instead of only in the latest major release.
- The package's operational blast radius is high: npm download data in this review was ~184.2M per week, putting even "just DoS" bugs in a high-impact ecosystem position because `ws` is frequently pulled in transitively by developer tooling and server frameworks.
- 2026 added three records: an 8.x uninitialized memory disclosure (fixed 8.20.1) and two remotely triggerable memory-exhaustion DoS issues (tiny fragments, fixed 2026-06; automatic pong responses, published 2026-12-01 with fixes released 2026-11-12), both backported to 5.x, 6.x and 7.x. npm `latest` on 2026-12-04 is 8.23.1. No ws CVE is in CISA KEV (catalog 2026.11.30).
- **2026-12-30 / 12-31 batch:** GitHub published four more High (CVSS 7.5) network-triggerable DoS records, each with an upstream websockets/ws advisory: retained backing buffers per fragment (CVE-2026-162253) and an uncaught `TypeError` crash under `permessage-deflate` (CVE-2026-162252), fixed 2026-12-09 in 5.2.9 / 6.2.8 / 7.5.15 / 8.23.2; and unaborted decompression after the payload limit (CVE-2026-162250) plus quadratic tiny-chunk processing that blocks the event loop (CVE-2026-162251), fixed 2026-12-18 in 5.2.10 / 6.2.9 / 7.5.16 / 8.23.4. The fixes shipped before the records were published. Two records start at 2.0.0 and one at 0, but list no fix for the 2.x, 3.x or 4.x lines. npm `latest` on 2026-12-31 is 8.23.4. None of these CVEs is in CISA KEV (catalog 2026.12.30).

## Recommendations for Developers

1. **Run a patched line**: at minimum `5.2.10`, `6.2.9`, `7.5.16`, or `8.23.4` (needed for CVE-2026-162250 and CVE-2026-162251), and preferably the current latest on your active branch.
2. **Review `permessage-deflate`**: two of the 2026-12 DoS records need it enabled; disable it where compression is not needed.
3. **Set `maxPayload` explicitly** for production servers so payload-size handling is not left entirely to defaults.
4. **Use Node.js header limits defensively** (`server.maxHeadersCount`, `maxHeaderSize`, and/or `--max-http-header-size`) because multiple public `ws` advisories center on upgrade-header parsing pressure.
5. **Check transitive consumers**, not just direct dependencies — `ws` often arrives through build tooling, test tooling, and higher-level websocket stacks.
6. **Watch upstream security advisories and release notes** if you are pinned to an older major line, since the project has historically shipped targeted backports for security fixes.

## Dependencies of Note

- `ws` is often deployed directly in network-facing services and also transitively through build/dev tooling, which means lagging indirect upgrades can keep old vulnerable major lines alive in practice.
- The package ships optional native performance addons in some environments, but the public vulnerability set gathered in this pass centered on JavaScript parser and resource-handling behavior rather than native-code memory-safety bugs.

## Open Questions

- Has the project published any newer hardening guidance around safe default `maxPayload` sizing for internet-facing deployments beyond the advisory-level workaround text?
- Which large downstream projects still pin the older 5.x–7.x lines, keeping the backport branches operationally important?
- Should the KB eventually add a separate note for high-blast-radius transitive packages like `ws` that are frequently present even when developers never depend on them directly?

## Related Pages

- [[npm/debug]]
- [[npm/express]]
- [[npm/path-to-regexp]]
- [[npm/index]]

---
*Last updated: 2026-12-31 | Sources: 9 (upstream websockets/ws GHSA advisories for the 2026-12-30 / 12-31 batch, GitHub Advisory Database records via github/advisory-database clone for the 2026 GHSA set, OSV.dev package query for npm/ws, GitHub Advisory Database entries for the published GHSA/CVE set, upstream repository security-policy page, GitHub release notes for 1.0.1 / 3.3.1 / 7.4.6 / 8.17.1, npm registry metadata, npm downloads API)*
