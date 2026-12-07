# websocket-driver (npm)

**Registry:** npm
**Weekly Downloads:** unknown (api.npmjs.org downloads API returns HTTP 403 in this environment; not fetched 2026-12-07)
**Repository:** https://github.com/faye/websocket-driver-node
**Security Contact:** none listed (no SECURITY.md found on the default branch; advisories are published as GitHub repository advisories)
**Disclosure Policy:** GitHub Security Advisories on faye/websocket-driver-node
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-07 | nightly advisory review | All GitHub-reviewed advisories for npm `websocket-driver` (2026-07-15 to 2026-12-04) | public-source curation (GitHub Advisory Database clone, npm registry metadata, upstream CHANGELOG.md) | 10 advisories mapped (2 Critical, 7 High, 1 Moderate); all are remote, unauthenticated, and fixed by 0.8.3 | [GitHub Advisory Database](https://github.com/advisories?query=websocket-driver) |

*No independent source audits on record.* The two July 2026 advisories credit Pranjali Thakur (DepthFirst Security Research Team).

## Known Vulnerabilities

Severities are GitHub's ratings, with the CVSS version and vector from each GHSA record.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-54466 / GHSA-xv26-6w52-cph6 | Critical (CVSS 4.0, AV:N/AC:L/AT:N/PR:N, VI:H) | Draft-75/76 frame length headers accept an unbounded run of bytes with the high bit set; the length overflows JavaScript number precision and the following payload is parsed incorrectly (message corruption). Published 2026-07-15. | 0.7.5 | [GHSA-xv26-6w52-cph6](https://github.com/advisories/GHSA-xv26-6w52-cph6), [0.7.5 release](https://github.com/faye/websocket-driver-node/releases/tag/0.7.5) |
| CVE-2026-54490 / GHSA-mp7j-qc5w-4988 | Moderate (CVSS 4.0, AV:N/AC:L/AT:P) | With `permessage-deflate`, `maxLength` was checked against compressed frame lengths, so decompressed messages could exceed the configured limit. Published 2026-07-15. | 0.7.5 | [GHSA-mp7j-qc5w-4988](https://github.com/advisories/GHSA-mp7j-qc5w-4988) |
| CVE-2026-140004 / GHSA-v36f-rjg3-3v46 | Critical (CVSS 3.1, AV:N/AC:L/PR:N, I:H/A:H) | Draft-75/76 parser bug: a short crafted byte sequence duplicates received messages or crashes the server. 0.8.0 fixes the parser and disables draft protocols by default (`allowDrafts: true` re-enables them). Published 2026-12-01. | 0.8.0 | [GHSA-v36f-rjg3-3v46](https://github.com/advisories/GHSA-v36f-rjg3-3v46) |
| CVE-2026-140003 / GHSA-c4gv-fww2-jp3r | High (CVSS 3.1, A:H) | Crafted draft-76 `Sec-WebSocket-Key1` / `Key2` headers produce values over 32 bits, throwing in Node's `Buffer` and crashing the process. Published 2026-12-01. | 0.8.0 | [GHSA-c4gv-fww2-jp3r](https://github.com/advisories/GHSA-c4gv-fww2-jp3r) |
| CVE-2026-140005 / GHSA-9g4r-f5gq-qjrr | High (CVSS 3.1, A:H) | Pong callbacks were stored in a plain object keyed by ping payload, so a pong whose payload names an `Object.prototype` property (for example `hasOwnProperty`) made the driver call a non-function and crash the process (Node.js 22 and below, per the advisory). Published 2026-12-01. | 0.8.0 | [GHSA-9g4r-f5gq-qjrr](https://github.com/advisories/GHSA-9g4r-f5gq-qjrr) |
| CVE-2026-140001 / GHSA-7487-9gcw-9w8w | High (CVSS 3.1, A:H) | An endless stream of zero-length fragment frames grows an array of empty `Buffer` objects until the heap is exhausted. Published 2026-12-01. | 0.8.1 | [GHSA-7487-9gcw-9w8w](https://github.com/advisories/GHSA-7487-9gcw-9w8w) |
| CVE-2026-140002 / GHSA-v674-7268-hvqh | High (CVSS 3.1, A:H) | After sending a close frame, a client can hold its side of the TCP connection half-open and keep sending data, which the driver buffers but never consumes (memory exhaustion). Published 2026-12-01. | 0.8.1 | [GHSA-v674-7268-hvqh](https://github.com/advisories/GHSA-v674-7268-hvqh) |
| CVE-2026-140000 / GHSA-j7r2-xppq-m353 | High (CVSS 3.1, A:H) | Default configuration: small fragment frames embedded in large TCP chunks keep `Buffer.slice()` references to whole TCP reads alive, inflating memory until the server crashes. Published 2026-12-03. | 0.8.2 | [GHSA-j7r2-xppq-m353](https://github.com/advisories/GHSA-j7r2-xppq-m353) |
| CVE-2026-144302 / GHSA-pgmr-8h6h-x8vv | High (CVSS 3.1, A:H) | After the server sends a Close frame, a client that keeps sending message data on a half-open socket bypasses `maxLength` validation and makes the server buffer without limit. Published 2026-12-04. | 0.8.3 | [GHSA-pgmr-8h6h-x8vv](https://github.com/advisories/GHSA-pgmr-8h6h-x8vv), [0.8.3 release](https://github.com/faye/websocket-driver-node/releases/tag/0.8.3) |
| CVE-2026-144303 / GHSA-mxfr-rg9v-vp3c | High (CVSS 3.1, A:H) | Servers using `websocket.http()` with the documented `upgrade` pattern crash when a client sends RFC 6455 message data in the same TCP chunk as its handshake headers, because the `body` passed to `driver.io.write()` before `start()` was mishandled. Published 2026-12-04. | 0.8.3 | [GHSA-mxfr-rg9v-vp3c](https://github.com/advisories/GHSA-mxfr-rg9v-vp3c) |

## Security Posture Notes

- websocket-driver is the protocol layer of the Faye project; `faye-websocket` and `sockjs` build on it. Upstream had no release between 0.7.4 (2020-05-22) and 0.7.5 (2026-06-04), then shipped 0.8.0 to 0.8.3 between 2026-11-16 and 2026-12-01 (npm registry). Each advisory was published after its fix release.
- All ten advisories are reachable by an unauthenticated remote WebSocket peer. Eight of them (published 2026-12-01 to 12-04) are fixed only on the 0.8 line; 0.7.5 fixes only the two July advisories. Upstream has published no 0.7.x release after 0.7.5.
- Three of the advisories (CVE-2026-54466, CVE-2026-140003, CVE-2026-140004) are in the pre-RFC draft-75/76 code paths, and the 0.8.3 CHANGELOG adds a draft-75/76 `maxLength` fix. 0.8.0 disables those protocols by default, which removes that surface for servers that do not set `allowDrafts: true`.
- **Pinned downstream:** `sockjs` 0.3.24 (its latest npm release; registry last modified 2023-02-07) depends on `websocket-driver ^0.7.4`, which cannot resolve to 0.8.x. `webpack-dev-server` 4.15.2 and 5.2.7 depend on `sockjs ^0.3.24`, so their dependency trees install websocket-driver 0.7.x, which is affected by the eight 0.8-line advisories. Whether that copy is reachable depends on which WebSocket server type the dev server is configured to use (not verified this pass). `webpack-dev-server` 6.2.0 (current `latest`) no longer depends on sockjs. `faye-websocket` 0.12.0 requires `websocket-driver >=0.8.0`.
- The same maintainers publish the Ruby gem `websocket-driver` (and `permessage-deflate`), which has parallel 2026 advisories (for example CVE-2026-140016, Critical). RubyGems is outside the KB's ecosystems and those records are not mapped here.
- No websocket-driver CVE is in CISA KEV (catalog 2026.12.04).

## Recommendations for Developers

1. Upgrade to **0.8.3** or later, and refresh lockfiles so transitive copies under `faye-websocket` move too.
2. If a dependency pins `websocket-driver ^0.7.x` (for example through `sockjs`), use an npm `overrides` / Yarn `resolutions` entry to force 0.8.3, test it, or move off that dependency (for example `webpack-dev-server` 6.x). Keep dev servers off untrusted networks either way.
3. Leave `allowDrafts` off unless legacy draft-75/76 clients are a hard requirement.

## Dependencies of Note

- `websocket-extensions` (same maintainers) handles extension negotiation; it is not part of these advisories.
- Reverse dependencies that set the exposure: `faye-websocket` (requires >=0.8.0 in 0.12.0) and `sockjs` (pins ^0.7.4 in 0.3.24).

## Open Questions

- What are current weekly downloads? (api.npmjs.org blocked; retry from another source.)
- Will `sockjs` publish a release that allows websocket-driver 0.8.x, or will upstream backport the 0.8 fixes to a 0.7.6?
- Do sockjs-based servers expose the draft-75/76 and `websocket.http()` code paths touched by CVE-2026-140004 and CVE-2026-144303?

## Related Pages

- [[npm/ws]]
- [[npm/webpack-dev-server]]
- [[npm/index]]

---
*Last updated: 2026-12-07 | Sources: 15 (10 GitHub Advisory Database records via github/advisory-database clone, npm registry metadata for websocket-driver, faye-websocket, sockjs and webpack-dev-server, faye/websocket-driver-node CHANGELOG.md)*
