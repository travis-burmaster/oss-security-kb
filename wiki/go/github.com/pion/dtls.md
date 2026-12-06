# github.com/pion/dtls (Go)

**Registry:** pkg.go.dev (modules `github.com/pion/dtls`, `/v2`, `/v3`, `/v4`)
**Weekly Downloads:** unknown (as of 2026-12-06)
**Repository:** https://github.com/pion/dtls
**Security Contact:** security [at] pion [dot] ly (Pion organization `SECURITY.md`)
**Disclosure Policy:** https://github.com/pion/.github/blob/master/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|

*No audits on record.*

## Known Vulnerabilities

Pure-Go DTLS 1.2 implementation used by Pion WebRTC and other UDP-based TLS users. Rows come from GitHub-reviewed advisories; "Fixed in" follows each GHSA range per major module. "No fix" means the GHSA lists a last affected version and no patched release for that module line.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-135389 / GHSA-hhpj-h56m-9f2p | Critical (CVSS v3.1 AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N) | **Client authentication bypass through premature DTLS 1.2 session caching.** Sessions are saved before client authentication finishes, so an unauthenticated attacker can resume an unfinished session and skip required client-certificate authentication. The advisory says WebRTC users are not affected. Published 2026-12-03. | v3.1.14 / v4.0.0-rc.6; **v2 no fix** (≤ 2.2.12) | [GHSA-hhpj-h56m-9f2p](https://github.com/advisories/GHSA-hhpj-h56m-9f2p) |
| CVE-2026-135388 / GHSA-7c2r-jhm9-43vf | Critical (CVSS v3.1 AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N) | **Handshake signature-scheme confusion allows peer impersonation.** The signature scheme was not checked against the certificate's key type and required hash, letting an attacker bypass proof of possession of the private key. Published 2026-11-30. v4 not listed as affected. | v3.1.13; **v2 no fix** (2.0.0 to 2.2.12) | [GHSA-7c2r-jhm9-43vf](https://github.com/advisories/GHSA-7c2r-jhm9-43vf) |
| CVE-2026-135390 / GHSA-cqhp-ggp7-58qj | High (CVSS v3.1 AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N) | **Client authentication bypass with a shared SessionStore.** Client- and server-created sessions are not distinguished, so a malicious server the application connected to can reuse that session against the application's listener. WebRTC users not affected per the advisory. Published 2026-12-03. | v3.1.14 / v4.0.0-rc.6; **v2 no fix** (2.1.0 to 2.2.12) | [GHSA-cqhp-ggp7-58qj](https://github.com/advisories/GHSA-cqhp-ggp7-58qj) |
| CVE-2026-135392 / GHSA-jm57-r6vj-mwg9 | High (CVSS v4.0 VA:H, unauthenticated network) | **Unbounded handshake cache memory exhaustion**; the cache kept accepting entries after handshake completion. Published 2026-12-02. v4 not listed as affected. | v3.1.13; **v2 no fix** (2.1.4 to 2.2.12) | [GHSA-jm57-r6vj-mwg9](https://github.com/advisories/GHSA-jm57-r6vj-mwg9) |
| CVE-2026-135391 / GHSA-jp25-wc3w-p9xp | Moderate (CVSS v4.0 VA:L) | Oversized peer RSA keys cause excessive CPU during handshake verification; fix rejects keys above 8,192 bits as `crypto/tls` does. Published 2026-12-02. | v3.1.13 / v4.0.0-rc.6; **v2 no fix** | [GHSA-jp25-wc3w-p9xp](https://github.com/advisories/GHSA-jp25-wc3w-p9xp) |
| CVE-2026-135393 / GHSA-qpgj-64qg-5m4r | Moderate (CVSS v4.0 VA:L) | Repeated client-certificate verification while the server waits for Finished lets a client burn server CPU. Published 2026-12-02. | v3.1.13 / v4.0.0-rc.6; **v1 (1.2.2 to 1.5.4) and v2 no fix** | [GHSA-qpgj-64qg-5m4r](https://github.com/advisories/GHSA-qpgj-64qg-5m4r) |
| CVE-2026-54908 / GHSA-wg4g-wm44-ch5j | Moderate (CVSS v4.0 VA:L) | Panic (remote DoS) parsing a crafted ECDHE_PSK ServerKeyExchange message. Published 2026-07-31. | v3.1.4 (GHSA range; the record's release reference names v3.1.3) | [GHSA-wg4g-wm44-ch5j](https://github.com/advisories/GHSA-wg4g-wm44-ch5j) |
| CVE-2026-26014 / GHSA-9f3f-wv7r-qc8r | Moderate (CVSS v3.1 AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N) | Random nonce generation with AES-GCM risks nonce reuse and authentication-key recovery ("forbidden attack"). Published 2026-02-11. | v3.0.11 / v3.1.1; **v1 and v2 no fix** | [GHSA-9f3f-wv7r-qc8r](https://github.com/advisories/GHSA-9f3f-wv7r-qc8r) |
| GHSA-4xgv-j62q-h3rj | Moderate | Panic unmarshalling a Hello Verify Request. | v2.2.4; v1 no fix (≤ 1.5.4) | [GHSA-4xgv-j62q-h3rj](https://github.com/advisories/GHSA-4xgv-j62q-h3rj) |
| GHSA-hxp2-xqf3-v83h | Moderate | Panic unmarshalling a Hello Verify Request (second record with the same summary and ranges). | v2.2.4; v1 no fix (≤ 1.5.4) | [GHSA-hxp2-xqf3-v83h](https://github.com/advisories/GHSA-hxp2-xqf3-v83h) |
| CVE-2022-29222 / GHSA-w45j-f832-hxvh | Moderate | Client certificates accepted without CertificateVerify. | v2.1.5 | [GHSA-w45j-f832-hxvh](https://github.com/advisories/GHSA-w45j-f832-hxvh) |
| CVE-2022-29190 / GHSA-cm8f-h6j3-p25c | High | Header reconstruction can enter an infinite loop. | v2.1.4 | [GHSA-cm8f-h6j3-p25c](https://github.com/advisories/GHSA-cm8f-h6j3-p25c) |
| CVE-2022-29189 / GHSA-cx94-mrg9-rq4j | Moderate | Unbounded buffer for inbound DTLS fragments. | v2.1.4 | [GHSA-cx94-mrg9-rq4j](https://github.com/advisories/GHSA-cx94-mrg9-rq4j) |
| CVE-2019-20786 / GHSA-7gfg-6934-mqq2 | Critical | Improper authentication (v1). | v1.5.2 | [GHSA-7gfg-6934-mqq2](https://github.com/advisories/GHSA-7gfg-6934-mqq2) |

Live record: https://osv.dev/list?ecosystem=Go&q=github.com/pion/dtls

## Security Posture Notes

GitHub published six advisories from 2026-11-30 to 2026-12-03 (2 Critical, 2 High, 2 Moderate). Two are authentication bypasses that matter to applications using DTLS client-certificate authentication directly; the advisories say Pion WebRTC users are not affected by those two. The signature-scheme confusion (CVE-2026-135388) allows peer impersonation without the private key. The records credit an automated scanner for all six.

Every 2026 fix landed in v3.1.13 and v3.1.14 (proxy.golang.org timestamps 2026-10-16), about six weeks before disclosure, and in v4 from 4.0.0-rc.6. Current releases at this pass: v3.1.16 (2026-11-14) and v4.0.2 (2026-11-12) carry all fixes.

**The v2 module has no fixes.** Its latest release is v2.2.12 (2024-07-20), and the GHSA records list it as last affected for all six 2026 advisories and for CVE-2026-26014. v2 consumers must move to v3 or v4. The v1 module is also unpatched for CVE-2026-135393 and CVE-2026-26014.

No pion/dtls CVE is in CISA KEV (catalog 2026.12.04).

## Dependencies of Note

- Consumed by Pion WebRTC (`github.com/pion/webrtc`), which has no KB page yet; WebRTC deployments inherit the DoS and impersonation advisories.
- `golang.org/x/crypto`: see [[go/golang.org-x-crypto]]

## Open Questions

- Which Pion WebRTC major versions pin dtls v2 versus v3 / v4, and whether WebRTC is affected by CVE-2026-135388 and the DoS advisories in practice (the records only exclude WebRTC from the two session-resumption bypasses).
- Download / importer counts were not collected (pkg.go.dev not queried).

## Related Pages

- [[go/golang.org-x-crypto]]
- [[go/github.com/quic-go/quic-go]]
- [[go/index]]

---
*Last updated: 2026-12-06 | Sources: 16*
