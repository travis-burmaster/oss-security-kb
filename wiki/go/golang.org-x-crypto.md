# golang.org/x/crypto (go)

**Registry:** pkg.go.dev
**Weekly Downloads:** unknown (as of 2026-12-27)
**Repository:** https://github.com/golang/crypto
**Security Contact:** https://go.dev/security/policy
**Disclosure Policy:** https://go.dev/security/policy
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-27 | OSS Security KB advisory review | GitHub-reviewed advisory sweep | manual | 13 GitHub-reviewed 2026 records added (7 Critical, 2 High, 4 Moderate), all fixed in 0.52.0; CVE-2025-47913 and CVE-2025-58181 severities corrected to GitHub's ratings | https://github.com/advisories?query=golang.org%2Fx%2Fcrypto |
| 2026-04-13 | OpenClaw recurring review | module advisory history | manual | 12 publicly disclosed module vulnerabilities curated from OSV, Go vuln records, GHSA, CVE aliases, and upstream fix / announcement references | https://osv.dev/list?ecosystem=Go&q=golang.org%2Fx%2Fcrypto |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2017-3204 / GHSA-xhjq-w7xm-p8qj / GO-2020-0013 | High | `ssh` clients did not require explicit host-key verification by default, making MITM exposure easy when callers forgot to set `ClientConfig.HostKeyCallback`. | `0.0.0-20170330155735-e4e2799dd7aa` | https://github.com/advisories/GHSA-xhjq-w7xm-p8qj |
| CVE-2019-11840 / GHSA-r5c5-pr8j-pfp7 / GO-2022-0209 | Moderate | The amd64 `salsa20/salsa` implementation could repeat keystream after very large inputs, risking confidentiality or RNG predictability in extreme-use cases. | `0.0.0-20190320223903-b7391e95e576` | https://github.com/advisories/GHSA-r5c5-pr8j-pfp7 |
| CVE-2019-11841 / GHSA-x3jr-pf6g-c48f / GO-2023-1992 | Moderate | `openpgp/clearsign` accepted malformed signed messages in ways that could mislead human readers about what text was actually verified. | `0.0.0-20190424203555-c05e17bb3b2d` | https://github.com/advisories/GHSA-x3jr-pf6g-c48f |
| CVE-2020-7919 / GO-2022-0229 | High | `cryptobyte` shared a 32-bit-architecture certificate / ASN.1 parsing panic with Go's stdlib `crypto/x509`; malformed input could crash affected clients. | `0.0.0-20200124225646-8b5121be2f68` | https://pkg.go.dev/vuln/GO-2022-0229 |
| CVE-2020-9283 / GHSA-ffhg-7mh4-33c4 / GO-2020-0012 | High | Crafted Ed25519 public keys could panic signature verification in `ssh`, enabling denial of service when verifying attacker-controlled keys. | `0.0.0-20200220183623-bac4c82f6975` | https://github.com/advisories/GHSA-ffhg-7mh4-33c4 |
| CVE-2020-29652 / GHSA-3vm4-22fp-5rfm / GO-2021-0227 | High | `ssh` servers could panic on crafted `gssapi-with-mic` authentication messages when `GSSAPIWithMICConfig` was nil. | `0.0.0-20201216223049-8b5274cf687f` | https://github.com/advisories/GHSA-3vm4-22fp-5rfm |
| CVE-2021-43565 / GHSA-gwc9-m7rh-j2ww / GO-2022-0968 | High | Unauthenticated malformed packets could panic `ssh` servers when AES-GCM or ChaCha20-Poly1305 was in use. | `0.0.0-20211202192323-5770296d904e` | https://github.com/advisories/GHSA-gwc9-m7rh-j2ww |
| CVE-2022-27191 / GHSA-8c26-wmh5-6g9v / GO-2021-0356 | High | `ssh` servers could crash if configured with a crafted or nonstandard `Signer` passed through `ServerConfig.AddHostKey`. | `0.0.0-20220314234659-1baeb1ce4c0b` | https://github.com/advisories/GHSA-8c26-wmh5-6g9v |
| CVE-2022-30636 / GO-2024-2961 | Moderate | On Windows, `acme/autocert` could perform a limited directory traversal when deriving HTTP-01 token cache paths, though the impact was constrained by a forced `+http-01` suffix. | `0.0.0-20220525230936-793ad666bf5e` | https://pkg.go.dev/vuln/GO-2024-2961 |
| CVE-2023-48795 / GHSA-45x7-px36-x8w8 / GO-2023-2402 | Moderate | The Terrapin SSH prefix-truncation weakness affected `ssh` secure-channel integrity and could suppress early post-handshake messages such as `SSH_MSG_EXT_INFO`. | `0.17.0` / `0.0.0-20231218163308-9d2ee975ef9f` | https://github.com/advisories/GHSA-45x7-px36-x8w8 |
| CVE-2024-45337 / GHSA-v778-237x-gjrc / GO-2024-3321 | Critical | Applications that misused `ServerConfig.PublicKeyCallback` could make authorization decisions based on a key the client never proved ownership of; `v0.31.0` added a partial mitigation and stronger guidance. | `0.31.0` | https://github.com/advisories/GHSA-v778-237x-gjrc |
| CVE-2025-22869 / GHSA-hcg3-q754-cr77 / GO-2025-3487 | High | `ssh` servers implementing file-transfer protocols could accumulate data in memory during slow or incomplete key exchange, enabling denial of service. | `0.35.0` | https://github.com/advisories/GHSA-hcg3-q754-cr77 |
| GO-2025-4116 / GHSA-56w8-48fp-6mgv / CVE-2025-47913 | High | `ssh/agent`: panic DoS when an SSH client receives `SSH_AGENT_SUCCESS` while expecting a typed response. | 0.43.0 | https://api.osv.dev/v1/vulns/GO-2025-4116 |
| GO-2025-4134 / GHSA-j5w8-q4qc-rx2x / CVE-2025-58181 | Moderate | `ssh`: unbounded memory consumption when parsing GSSAPI auth requests (mechanism count not validated). | 0.45.0 | https://api.osv.dev/v1/vulns/GO-2025-4134 |
| GO-2025-4135 / GHSA-f6x5-jh6r-wrfv / CVE-2025-47914 | Moderate | `ssh/agent`: malformed constraint message may panic (out-of-bounds read), causing denial of service. | 0.45.0 | https://api.osv.dev/v1/vulns/GO-2025-4135 |
| CVE-2026-42508 / GHSA-5cgq-3rg8-m6cv / GO-2026-5021 | Critical | `ssh/knownhosts`: a CA's `SignatureKey` marked `@revoked` was not checked, so certificates signed by a revoked CA key were still accepted. Both the key and its signing key are now checked. | 0.52.0 | https://github.com/advisories/GHSA-5cgq-3rg8-m6cv |
| CVE-2026-46595 / GHSA-x527-x647-q7gg / GO-2026-5023 | Critical | Incomplete fix of CVE-2024-45337: when a callback other than public-key auth was used, source-address (`VerifiedPublicKeyCallback` permissions) validation was skipped. | 0.52.0 | https://github.com/advisories/GHSA-x527-x647-q7gg |
| CVE-2026-39831 / GHSA-89gr-r52h-f8rx / GO-2026-5019 | Critical | `ssh`: `Verify()` for FIDO/U2F key types (`sk-ecdsa-sha2-nistp256@openssh.com`, `sk-ssh-ed25519@openssh.com`) ignored the User Presence flag, so signatures made without a physical touch were accepted. Servers that want the old behavior must return a `no-touch-required` extension from `PublicKeyCallback`. | 0.52.0 | https://github.com/advisories/GHSA-89gr-r52h-f8rx |
| CVE-2026-39832 / GHSA-f5wc-c3c7-36mc / GO-2026-5006 | Critical | `ssh/agent`: constraint extensions such as `restrict-destination-v00@openssh.com` were not serialized when adding a key to a remote agent, so forwarded keys lost their destination restrictions. `NewKeyring()` now rejects unsupported constraint extensions. | 0.52.0 | https://github.com/advisories/GHSA-f5wc-c3c7-36mc |
| CVE-2026-39833 / GHSA-jppx-rxg9-jmrx / GO-2026-5005 | Critical | `ssh/agent`: the in-memory keyring from `NewKeyring()` accepted the `ConfirmBeforeUse` constraint but never enforced it, signing without a prompt. It now returns an error for unsupported constraints. | 0.52.0 | https://github.com/advisories/GHSA-jppx-rxg9-jmrx |
| CVE-2026-39834 / GHSA-rm3j-f69w-wqmq / GO-2026-5020 | Critical | `ssh`: an integer overflow in payload sizing made a single channel `Write` larger than 4 GB loop forever sending empty packets. | 0.52.0 | https://github.com/advisories/GHSA-rm3j-f69w-wqmq |
| CVE-2026-39830 / GHSA-vgwf-h737-ff37 / GO-2026-5017 | Critical | `ssh`: a peer sending unsolicited global-request responses could fill an internal buffer and block the connection's read loop; `Close()` could not release it, leaking resources per connection. | 0.52.0 | https://github.com/advisories/GHSA-vgwf-h737-ff37 |
| CVE-2026-46597 / GHSA-q4h4-gmj2-qvw2 / GO-2026-5013 | High | `ssh`: a misplaced byte-to-int cast in the AES-GCM packet decoder let crafted packets panic the server. | 0.52.0 | https://github.com/advisories/GHSA-q4h4-gmj2-qvw2 |
| CVE-2026-39829 / GHSA-w879-237q-wc7r / GO-2026-5018 | High | `ssh`: RSA and DSA public-key parsers had no size limits, so an unauthenticated client presenting a huge key during public-key auth could burn minutes of CPU. RSA moduli are now capped at 8192 bits and DSA parameters validated per FIPS 186-2. | 0.52.0 | https://github.com/advisories/GHSA-w879-237q-wc7r |
| CVE-2026-39828 / GHSA-45gg-vh54-h5m9 / GO-2026-5014 | Moderate | `ssh`: `Permissions` returned with `PartialSuccessError` were discarded, which could drop certificate restrictions such as `force-command` after a second factor. That combination is now a connection error. | 0.52.0 | https://github.com/advisories/GHSA-45gg-vh54-h5m9 |
| CVE-2026-39827 / GHSA-qpw4-5x99-6vjp / GO-2026-5016 | Moderate | `ssh`: an authenticated client repeatedly opening channels that the server rejected caused unbounded memory growth and a server crash. | 0.52.0 | https://github.com/advisories/GHSA-qpw4-5x99-6vjp |
| CVE-2026-39835 / GHSA-78mq-xcr3-xm33 / GO-2026-5015 | Moderate | `ssh`: servers using `CertChecker` as a public-key callback without `IsUserAuthority` or `IsHostAuthority` set panicked when a client presented a certificate. | 0.52.0 | https://github.com/advisories/GHSA-78mq-xcr3-xm33 |
| CVE-2026-46598 / GHSA-9m57-25v3-79x9 / GO-2026-5033 | Moderate | `ssh`: crafted wire bytes were cast into an `ed25519.PrivateKey`, causing a client panic when the key was used. | 0.52.0 | https://github.com/advisories/GHSA-9m57-25v3-79x9 |

*Later public advisories also exist for the `ssh/agent` surface (`GO-2025-4116`, `GO-2025-4134`, `GO-2025-4135` / fixes in `0.43.0` and `0.45.0`), but the table above captures the clearest module-wide lineage for this first pass.*

### 2025 `ssh` / `ssh/agent` advisory cluster (Nov 2025)

Public OSV records (and their GHSA/CVE aliases) show multiple advisories disclosed in November 2025 affecting the `ssh` and `ssh/agent` surfaces within `golang.org/x/crypto`:

- `GO-2025-4116` (aliases: `GHSA-56w8-48fp-6mgv`, `CVE-2025-47913`) — fixed in **`0.43.0`**. Source: https://api.osv.dev/v1/vulns/GO-2025-4116
- `GO-2025-4134` (aliases: `GHSA-j5w8-q4qc-rx2x`, `CVE-2025-58181`) — fixed in **`0.45.0`**. Source: https://api.osv.dev/v1/vulns/GO-2025-4134
- `GO-2025-4135` (aliases: `GHSA-f6x5-jh6r-wrfv`, `CVE-2025-47914`) — fixed in **`0.45.0`**. Source: https://api.osv.dev/v1/vulns/GO-2025-4135

The original disclosure includes a Go announcement post that covers at least `GO-2025-4134` and `GO-2025-4135`: https://groups.google.com/g/golang-announce/c/w-oX3UxNcZA

## Security Posture Notes

- **Minimum safe release: 0.52.0** (tagged 2026-05-22 per proxy.golang.org) clears all 28 mapped advisories. Latest is 0.62.0 (2026-12-15). No x/crypto CVE is on CISA KEV (catalog 2026.12.23).
- The 13 2026 records (GO-2026-5005 to GO-2026-5033) were announced together in one golang-announce post (https://groups.google.com/g/golang-announce/c/a082jnz-LvI) and reached the GitHub Advisory Database on 2026-06-25. All are in `ssh`, `ssh/agent` or `ssh/knownhosts`. GitHub rates seven Critical; several of those are authorization gaps that matter only for servers using the affected feature (FIDO/U2F keys, `@revoked` CA lines, agent constraints, non-public-key callbacks), and two are availability bugs.
- CVE-2026-46595 is the second fix for the CVE-2024-45337 `PublicKeyCallback` pattern, so applications that relied on the 0.31.0 mitigation should move to 0.52.0.
- CVE-2026-39831 changes behavior: after 0.52.0, servers reject FIDO/U2F signatures made without a touch unless `PublicKeyCallback` returns the `no-touch-required` extension.
- Red Hat has shipped many RHSA errata for these CVEs in products that vendor x/crypto (cited in the GHSA records), a sign of how widely the module is embedded.
- `golang.org/x/crypto` is not one thing: the public advisory record spans SSH transport / auth flows, `openpgp` message handling, `acme/autocert` path handling, `cryptobyte` parsing, and low-level stream-cipher code. That breadth makes it an unusually important infrastructure package to track at module level.
- The densest cluster is clearly `golang.org/x/crypto/ssh`. Public advisories repeatedly hit handshake parsing, malformed-packet handling, auth callback semantics, and protocol-boundary assumptions rather than classic memory corruption.
- The 2024 `PublicKeyCallback` authorization-bypass advisory is especially worth highlighting because upstream described `v0.31.0` as a partial mitigation for a widely misused API pattern, not a magic fix for every application that stored callback state incorrectly.
- Terrapin (`CVE-2023-48795`) is partly a protocol problem rather than a Go-only implementation bug; the x/crypto fix aligns with the broader OpenSSH 9.6 "strict kex" hardening story.
- Operators should avoid reading the package as "safe if not on the latest tag". Several older fixes landed only as pseudo-versions before semantic tags caught up, so consumers pinned to older commits can easily miss important fixes.

## Dependencies of Note

- `golang.org/x/crypto/ssh` is the dominant high-risk surface and likely deserves a future dedicated sub-surface page if the KB starts tracking Go modules at package-path granularity.
- `golang.org/x/crypto/acme/autocert` matters for internet-facing certificate automation and can quietly widen blast radius on Windows-specific deployments.
- `golang.org/x/crypto/openpgp` remains relevant for legacy verification flows even though the wider OpenPGP ecosystem has been de-emphasized.

## Open Questions

- Should the KB eventually split large multi-surface Go modules like `golang.org/x/crypto` into companion pages (`ssh`, `autocert`, `openpgp`) once the module-level page becomes too dense?
- With 9 of 13 2026 records in `ssh` / `ssh/agent`, is it time for a dedicated `golang.org/x/crypto/ssh` sub-surface page?
- Are there enough public postmortems or ecosystem incident writeups around `PublicKeyCallback` misuse to justify a dedicated cross-project misuse-pattern appendix?

## Related Pages

- [[go/google.golang.org/grpc]]
- [[go/github.com/gin-gonic/gin]]
- [[go/index]]

---
*Last updated: 2026-12-27 | Sources: 26 (GitHub Advisory Database records for 13 2026 advisories, golang-announce post a082jnz-LvI, Go vuln IDs GO-2026-5005 to GO-2026-5033, proxy.golang.org version metadata, CISA KEV catalog 2026.12.23, earlier OSV / GHSA / golang-announce sources)*
