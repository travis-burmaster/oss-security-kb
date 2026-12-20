# node-forge (npm)

**Registry:** npm
**Weekly Downloads:** ~33,510,143 (2026-05-06 to 2026-05-12; not refreshed 2026-12-20, api.npmjs.org blocked)
**Repository:** https://github.com/digitalbazaar/forge
**Security Contact:** GitHub Security Advisories / repository maintainers
**Disclosure Policy:** https://github.com/digitalbazaar/forge/security/advisories
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-20 | OSS Security KB (nightly pass) | public advisory database mapping | sparse clone of github/advisory-database (GitHub-reviewed 2026 records), npm registry metadata | 22 GHSA records published 2026-10-30 to 2026-12-01 added (8 High, 7 Moderate, 7 Low); 1 withdrawn duplicate excluded; 1.4.4 clears all mapped advisories | [GitHub Advisory Database](https://github.com/advisories?query=node-forge) |
| 2026-05-14 | OpenClaw recurring review | package advisory mapping | public-source curation (OSV.dev, GitHub Advisory Database / upstream repository advisories surfaced through OSV, public CVE / NVD records, upstream commits / PRs referenced by public advisories, npm registry metadata, npm downloads API, GitHub repository metadata, local Claude-compatible proxy synthesis used as a drafting aid) | Added an advisory-mapped baseline for `node-forge`, covering public signature-verification, certificate-chain-validation, ASN.1 parsing, BigInteger denial-of-service, URL parsing / open redirect, and legacy prototype-pollution advisories through the `1.4.0` fix train. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| *No public proactive audits on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-140099 / GHSA-w73w-hhm4-q25p | Low | `pki.privateKeyFromPem()` / `privateKeyFromAsn1()` ignore `otherPrimeInfos`, so a multi-prime RSA key is read as two-prime; signatures made with it are invalid and each one reveals a factor of the modulus. | 1.4.4 | [GHSA-w73w-hhm4-q25p](https://github.com/advisories/GHSA-w73w-hhm4-q25p) |
| CVE-2026-85393 / GHSA-2g46-22mc-6gwp | High | RSASSA-PKCS1-v1_5 verification (also used for X.509 and PKCS#7) ignored extra elements in the nested DigestAlgorithm SEQUENCE, allowing signature forgery for low-exponent (e=3) RSA keys. Incomplete fix of CVE-2026-33894. GHSA-86w9-cpqp-85rv was withdrawn as its duplicate. | 1.4.1 | [GHSA-2g46-22mc-6gwp](https://github.com/advisories/GHSA-2g46-22mc-6gwp) |
| CVE-2026-125335 / GHSA-6889-vf6x-f3g5 | Low | `ed25519.verify()` does not reject small-order public keys (such as the identity point), so `S = 0` signatures verify for many or all messages under such a key. | 1.4.3 | [GHSA-6889-vf6x-f3g5](https://github.com/advisories/GHSA-6889-vf6x-f3g5) |
| CVE-2026-125333 / GHSA-6cv4-p8m7-4r25 | Moderate | ReDoS in `forge.http` response header and `Set-Cookie` trimming (`/\s*$/`); one large header from a server or on-path attacker blocks the client for minutes. Affects 0.1.2 onward. | 1.4.3 | [GHSA-6cv4-p8m7-4r25](https://github.com/advisories/GHSA-6cv4-p8m7-4r25) |
| CVE-2026-125334 / GHSA-j8rw-jp99-435v | Moderate | `forge.tls` client throws an uncaught `TypeError` on a ServerHello received with no session (after `close_notify` / `close()` or before `handshake()`), terminating the Node.js process. | 1.4.3 | [GHSA-j8rw-jp99-435v](https://github.com/advisories/GHSA-j8rw-jp99-435v) |
| CVE-2026-125332 / GHSA-w4xr-hqv8-ch44 | Moderate | `forge.tls` client accepts any ServerHello compression method; an unknown method throws an uncaught `Error` before the server is authenticated. | 1.4.3 | [GHSA-w4xr-hqv8-ch44](https://github.com/advisories/GHSA-w4xr-hqv8-ch44) |
| CVE-2026-119192 / GHSA-6qrw-m8cv-hcxf | High | RSASSA-PKCS1-v1_5 verification accepted non-canonical BER DigestInfo encodings (NULL parameters with content, non-minimal lengths), allowing signature forgery for e=3 RSA keys, including in X.509 and PKCS#7 verification. | 1.4.1 | [GHSA-6qrw-m8cv-hcxf](https://github.com/advisories/GHSA-6qrw-m8cv-hcxf) |
| CVE-2026-119191 / GHSA-rhr8-3pm8-cq29 | High | `asn1.fromDer()` BIT STRING decoding ignored `maxDepth` (incomplete fix of CVE-2025-66031) and copied nested contents at each level; small crafted DER / PEM input exhausts CPU and memory. | 1.4.1 | [GHSA-rhr8-3pm8-cq29](https://github.com/advisories/GHSA-rhr8-3pm8-cq29) |
| CVE-2026-119189 / GHSA-h46v-rmh6-fq4f | Moderate | `verifyCertificateChain()` enforced `pathLenConstraint` only when the CA certificate also had a `keyUsage` extension, accepting over-long chains. | 1.4.1 | [GHSA-h46v-rmh6-fq4f](https://github.com/advisories/GHSA-h46v-rmh6-fq4f) |
| CVE-2026-118774 / GHSA-9wg5-mj3p-v49q | Low | Certificate verification chose the RSA padding scheme (PKCS#1 v1.5 or PSS) from the issuer's own signature algorithm instead of the child certificate's. | 1.4.1 | [GHSA-9wg5-mj3p-v49q](https://github.com/advisories/GHSA-9wg5-mj3p-v49q) |
| CVE-2026-118776 / GHSA-2vgq-wchc-25w7 | Low | CBC / ECB `decipher.finish()` checked only the last PKCS#7 padding byte, so malformed padding was accepted and up to four blocks of plaintext could be silently removed. | 1.4.1 | [GHSA-2vgq-wchc-25w7](https://github.com/advisories/GHSA-2vgq-wchc-25w7) |
| CVE-2026-119190 / GHSA-5x38-2vff-x55p | High | Deprecated extension OIDs `2.5.29.10` / `2.5.29.13` are parsed as `basicConstraints`; a forged `cA` TRUE extension placed before the genuine one makes `verifyCertificateChain()` accept a leaf as a CA. | 1.4.1 | [GHSA-5x38-2vff-x55p](https://github.com/advisories/GHSA-5x38-2vff-x55p) |
| CVE-2026-118782 / GHSA-jc66-7q78-782g | High | `pkcs12FromAsn1()` accepts a MAC iteration count of zero, so the KDF returns a constant key: an attacker can modify a PKCS#12 / PFX file with a MAC that verifies under any password, and PBE-encrypted keys prepared the same way decrypt with any password. | 1.4.1 | [GHSA-jc66-7q78-782g](https://github.com/advisories/GHSA-jc66-7q78-782g) |
| CVE-2026-119187 / GHSA-hqq3-7jhf-c5jx | High | `forge.tls` connections process records recursively; one chunk of thousands of small pre-handshake records exhausts the call stack and terminates the process. | 1.4.1 | [GHSA-hqq3-7jhf-c5jx](https://github.com/advisories/GHSA-hqq3-7jhf-c5jx) |
| CVE-2026-119188 / GHSA-8hrf-8g6f-7xwp | High | A record of another content type interleaved with a fragmented handshake message throws an uncaught `TypeError` from `process()`; 18 unauthenticated bytes terminate the process. | 1.4.1 | [GHSA-8hrf-8g6f-7xwp](https://github.com/advisories/GHSA-8hrf-8g6f-7xwp) |
| CVE-2026-118779 / GHSA-7wch-p9px-956x | High | ReDoS in `pem.decode()`, used by every PEM-parsing API: a few tens of kilobytes without a matching END line, or long header lines, block the event loop for seconds to minutes. | 1.4.1 | [GHSA-7wch-p9px-956x](https://github.com/advisories/GHSA-7wch-p9px-956x) |
| CVE-2026-119186 / GHSA-5cwg-6vw7-rj6p | Moderate | AES-GCM does not validate `tagLength`; a value of 0 (or `null`, `false`, `''`, `'0'`) yields an empty tag and `decipher.finish()` returns true for any ciphertext. | 1.4.1 | [GHSA-5cwg-6vw7-rj6p](https://github.com/advisories/GHSA-5cwg-6vw7-rj6p) |
| CVE-2026-118777 / GHSA-6wvx-3r32-xmcg | Moderate | Prototype pollution in `forge.http` cookie storage through a malicious `Set-Cookie` name such as `__proto__`. | 1.4.1 | [GHSA-6wvx-3r32-xmcg](https://github.com/advisories/GHSA-6wvx-3r32-xmcg) |
| CVE-2026-118778 / GHSA-525v-9gp9-w22h | Moderate | The TLS client's missing-server-certificate check read the wrong property and never ran; a malicious server or on-path attacker removing the Certificate message crashes the client with a `TypeError`. | 1.4.1 | [GHSA-525v-9gp9-w22h](https://github.com/advisories/GHSA-525v-9gp9-w22h) |
| CVE-2026-118781 / GHSA-h6cr-wjv9-3cpp | Low | `BigInteger.modInverse()` loops forever on negative input (for example a negative public exponent to `rsa.generateKeyPair()`). Incomplete fix of CVE-2026-33891. | 1.4.1 | [GHSA-h6cr-wjv9-3cpp](https://github.com/advisories/GHSA-h6cr-wjv9-3cpp) |
| CVE-2026-118775 / GHSA-4642-5mcj-2rqw | Low | `asn1.oidToDer()` did not range-check the first two OID arcs, so strings such as `0.42.840.113549.1.1.1` encode as a different OID (rsaEncryption). Incomplete fix of CVE-2025-66030. | 1.4.1 | [GHSA-4642-5mcj-2rqw](https://github.com/advisories/GHSA-4642-5mcj-2rqw) |
| CVE-2026-118780 / GHSA-4487-j8r4-4g2f | Low | With two or more CA certificates sharing a subject, `verifyCertificateChain()` permanently removes them from the CA store while trying each as issuer, so a peer can make later verifications fail. | 1.4.1 | [GHSA-4487-j8r4-4g2f](https://github.com/advisories/GHSA-4487-j8r4-4g2f) |
| CVE-2026-33896 / GHSA-2328-f5f3-gj25 | High | Public advisory describes an RFC 5280 certificate-chain verification bypass involving `basicConstraints` handling. | 1.4.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-2328-f5f3-gj25 |
| CVE-2026-33894 / GHSA-ppp5-5v6c-4jwp | High | RSA-PKCS signature forgery due to accepting ASN.1 structures with an extra field in the encoded digest information. | 1.4.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-ppp5-5v6c-4jwp |
| CVE-2026-33895 / GHSA-q67f-28xg-22rw | High | Ed25519 signature forgery / malleability because verification missed the `S > L` order-bound check. | 1.4.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-q67f-28xg-22rw |
| CVE-2026-33891 / GHSA-5m6q-g25r-mvwx | High | Denial of service from an infinite loop in `BigInteger.modInverse()` when called with zero input. | 1.4.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-5m6q-g25r-mvwx |
| CVE-2025-66031 / GHSA-554w-wpv2-vw27 | High | ASN.1 parser unbounded recursion can allow denial of service on crafted nested input. | 1.3.2 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-554w-wpv2-vw27 |
| CVE-2025-12816 / GHSA-5gfm-wpxj-wjgq | High | ASN.1 validator desynchronization / interpretation-conflict issue in public advisory data. | 1.3.2 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-5gfm-wpxj-wjgq |
| CVE-2025-66030 / GHSA-65ch-62r8-g69g | Moderate | ASN.1 OID integer-truncation vulnerability that can alter interpreted object identifiers. | 1.3.2 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-65ch-62r8-g69g |
| CVE-2022-24771 / GHSA-cfm4-qjh2-4765 | High | Improper cryptographic-signature verification in `node-forge`; public records tie the fix to the 1.3.0 signature-validation release. | 1.3.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-cfm4-qjh2-4765 |
| CVE-2022-24772 / GHSA-x4jg-mjrx-434g | High | Improper cryptographic-signature verification in `node-forge`, fixed alongside the 2022 1.3.0 signature-validation cluster. | 1.3.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-x4jg-mjrx-434g |
| CVE-2022-24773 / GHSA-2r2c-g63r-vccr | Moderate | Improper cryptographic-signature verification in `node-forge`, fixed alongside the 2022 1.3.0 signature-validation cluster. | 1.3.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-2r2c-g63r-vccr |
| CVE-2022-0122 / GHSA-8fr3-hfg3-gpgp / GHSA-gf8q-jrpm-jvxq | Moderate | URL parsing / open-redirect behavior; OSV includes both a CVE-backed record and an upstream GHSA record for the same public vulnerability lineage. | 1.0.0 | https://github.com/advisories/GHSA-8fr3-hfg3-gpgp |
| GHSA-5rrq-pxf6-6jx5 | Low | Prototype pollution in the legacy `node-forge` debug API. | 1.0.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-5rrq-pxf6-6jx5 |
| CVE-2020-7720 / GHSA-92xj-mqp7-vmcj | High | Prototype pollution in `node-forge`, fixed in the 0.10.0 line according to public OSV / advisory records. | 0.10.0 | https://github.com/advisories/GHSA-92xj-mqp7-vmcj |
| GHSA-wxgw-qj99-44c2 | Low | Prototype pollution in the `util.setPath` API. | 0.10.0 | https://github.com/digitalbazaar/forge/security/advisories/GHSA-wxgw-qj99-44c2 |

## Security Posture Notes

- `node-forge` is a high-blast-radius JavaScript cryptography and PKI package, with roughly 33.5M npm downloads per week as of May 2026 (not refreshed).
- **Late-2026 fix train.** After the March 2026 batch fixed in 1.4.0, GitHub reviewed 22 more records between 2026-10-30 and 2026-12-01: 17 fixed in 1.4.1 (2026-10-27), 4 in 1.4.3 (2026-11-04) and 1 in 1.4.4 (2026-11-23). By GitHub severity, 8 are High, 7 Moderate and 7 Low. **1.4.4 is the minimum release that clears every mapped advisory**; npm `latest` is 1.4.5 (2026-12-14), which has no matching GitHub-reviewed advisory yet. Every 2026 record lists `introduced: 0` (one, CVE-2026-125333, from 0.1.2), and no record names a backport, so all 0.x and 1.0 to 1.3 pins are affected.
- **Incomplete earlier fixes.** Four records are explicitly incomplete fixes of earlier CVEs: RSA DigestInfo forgery (CVE-2026-85393 for CVE-2026-33894), ASN.1 recursion (CVE-2026-119191 for CVE-2025-66031), OID truncation (CVE-2026-118775 for CVE-2025-66030) and `modInverse()` loops (CVE-2026-118781 for CVE-2026-33891). A fifth, CVE-2026-119192, is another route to the same e=3 RSA PKCS#1 v1.5 forgery class.
- **Certificate-chain validation.** `verifyCertificateChain()` had four more flaws: deprecated-OID `basicConstraints` spoofing that makes a leaf act as a CA (CVE-2026-119190), `pathLenConstraint` ignored without `keyUsage` (CVE-2026-119189), padding scheme taken from the wrong certificate (CVE-2026-118774) and CA-store corruption (CVE-2026-118780). Applications that make trust decisions with node-forge should upgrade before relying on it for X.509 validation.
- **`forge.tls` and `forge.http` availability.** Seven records let a peer crash or stall the pure-JavaScript TLS client / connection or HTTP client with an uncaught exception, call-stack exhaustion or ReDoS. These affect only code that uses `forge.tls` / `forge.http`, not Node.js's built-in TLS.
- **Symmetric crypto and PKCS#12.** AES-GCM accepts a zero-length tag (CVE-2026-119186), CBC / ECB unpadding is lax (CVE-2026-118776) and PKCS#12 accepts zero MAC iterations, making MAC and PBE keys password-independent (CVE-2026-118782).
- No node-forge CVE is on CISA KEV (catalog 2026.12.18).

## Dependencies of Note

- Frequently appears transitively in JavaScript cryptography, certificate, PKI, TLS, WebCrypto-polyfill, and signing workflows.
- Highest-risk deployments are those verifying attacker-supplied certificates or signatures, parsing attacker-supplied ASN.1, or using older utility APIs with untrusted object paths.

## Open Questions

- Which top-level npm packages still pin `node-forge` below `1.4.4` after the 2026 advisory clusters?
- Does the 1.4.5 release (2026-12-14) carry security fixes that have not yet reached the GitHub Advisory Database?
- Are downstream applications relying on `node-forge` for certificate-chain decisions that should instead use platform TLS / PKI validation?
- Would a cross-package JavaScript crypto-primitives page help compare recurring issues across `node-forge`, `elliptic`, `jsonwebtoken`, `crypto-js`, and platform APIs?

## Related Pages

- [[npm/elliptic]]
- [[npm/jsonwebtoken]]
- [[npm/index]]

---
*Last updated: 2026-12-20 | Sources: 43 (22 GitHub-reviewed 2026 GHSA records added this pass from github/advisory-database, plus the 21 sources listed for the 2026-05-14 baseline: OSV.dev, GitHub Advisory Database / upstream repository advisories, public CVE / NVD records, upstream commits / PRs, npm registry metadata, npm downloads API, GitHub repository metadata; npm registry metadata re-checked 2026-12-20)*
