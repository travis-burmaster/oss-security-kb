# openssl@3 (homebrew)

**Registry:** Homebrew
**Stable Version:** 3.5.10 (homebrew-core formula, checked 2026-12-02)
**30-day Installs:** 534,400 (Homebrew analytics; as of 2026-04-27)
**Repository:** https://github.com/openssl/openssl
**Security Contact:** https://www.openssl.org/community/omc.html
**Disclosure Policy:** https://www.openssl.org/policies/secpolicy.html
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| *No public proactive formula-specific audits on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

The `openssl@3` formula now builds the OpenSSL 3.5 LTS line: the formula URL is `openssl-3.5.10.tar.gz` (checked 2026-12-02), its livecheck regex matches only `3.5.x`, and it cites OpenSSL's 3.0 end-of-life post. This page recorded 3.6.2 on 2026-04-27; the date Homebrew moved the formula to 3.5 was not verified. The table therefore lists every OpenSSL advisory from 2025-05 onward whose CVE record names an affected 3.5 range, with the first 3.5.x release that fixes it. Severity is OpenSSL's own rating. Fixed releases and dates come from `openssl/openssl` `CHANGES.md` on the `openssl-3.5` branch. Homebrew bottle dates per release were not verified (formulae.brew.sh is blocked). None of these CVEs is in CISA KEV (catalog 2026.11.30).

### Fixed in 3.5.1 to 3.5.9

| CVE / Issue | Severity (OpenSSL) | Description | Fixed in (Homebrew `openssl@3`, 3.5 line) | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2025-4575 | Low | The x509 application adds trusted use instead of rejected use. | 3.5.1 (2025-07-01) | https://openssl-library.org/news/secadv/20250522.txt ; GHSA-v8qh-5c5w-48pp |
| CVE-2025-9230 | Moderate | Out-of-bounds read & write in RFC 3211 KEK Unwrap. | 3.5.4 (2025-09-30) | https://openssl-library.org/news/secadv/20250930.txt |
| CVE-2025-9231 | Moderate | Timing side-channel in SM2 algorithm on 64 bit ARM. | 3.5.4 (2025-09-30) | https://openssl-library.org/news/secadv/20250930.txt ; GHSA-9mrx-mqmg-gwj9 |
| CVE-2025-9232 | Low | Out-of-bounds read in HTTP client no_proxy handling. | 3.5.4 (2025-09-30) | https://openssl-library.org/news/secadv/20250930.txt ; GHSA-76r2-c3cg-f5r9 |
| CVE-2025-11187 | Moderate | Improper validation of PBMAC1 parameters in PKCS#12 MAC verification. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-hpc7-gcqm-58fv |
| CVE-2025-15467 | High | Stack buffer overflow in CMS (Auth)EnvelopedData parsing. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-wvhq-3h88-rf6g |
| CVE-2025-15468 | Low | NULL dereference in SSL_CIPHER_find() function on unknown cipher ID. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-rhx3-fg8p-f9m4 |
| CVE-2025-15469 | Low | 'openssl dgst' one-shot codepath silently truncates inputs >16MB. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-v2vr-926q-29fr |
| CVE-2025-66199 | Low | TLS 1.3 CompressedCertificate excessive memory allocation. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-5888-36j9-c92p |
| CVE-2025-68160 | Low | Heap out-of-bounds write in BIO_f_linebuffer on short writes. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-g78j-46j5-97cr |
| CVE-2025-69418 | Low | Unauthenticated/unencrypted trailing bytes with low-level OCB function calls. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-78qr-24v5-7q73 |
| CVE-2025-69419 | Low | Out of bounds write in PKCS12_get_friendlyname() UTF-8 conversion. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-x77r-97gw-wh89 |
| CVE-2025-69420 | Low | Missing ASN1_TYPE validation in TS_RESP_verify_response() function. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-w42r-ph9f-9x66 |
| CVE-2025-69421 | Low | NULL Pointer Dereference in PKCS12_item_decrypt_d2i_ex function. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-w9rv-xc8m-cmqp |
| CVE-2026-22795 | Low | Missing ASN1_TYPE validation in PKCS#12 parsing. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-3vqq-45qg-2xf6 |
| CVE-2026-22796 | Low | ASN1_TYPE Type Confusion in the PKCS7_digest_from_attributes() function. | 3.5.5 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-r9hf-rxjm-gv2f |
| CVE-2026-2673 | Low | OpenSSL TLS 1.3 server may choose unexpected key agreement group. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260313.txt ; GHSA-wj64-gh9j-xm82 |
| CVE-2026-28387 | Low | Potential Use-after-free in DANE Client Code. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-h2cc-wx97-xp8v |
| CVE-2026-28388 | Low | NULL Pointer Dereference When Processing a Delta CRL. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-rpg5-467j-c25q |
| CVE-2026-28389 | Low | Possible NULL Dereference When Processing CMS KeyAgreeRecipientInfo. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-7x88-9hgc-69gf |
| CVE-2026-28390 | Low | Possible NULL Dereference When Processing CMS KeyTransportRecipientInfo. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-fgpp-q3px-3xhc |
| CVE-2026-31789 | Low | Heap Buffer Overflow in Hexadecimal Conversion. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-j79m-9jxq-788r |
| CVE-2026-31790 | Moderate | Incorrect Failure Handling in RSA KEM RSASVE Encapsulation. | 3.5.6 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-vgxx-5xj5-q97x |
| CVE-2026-34180 | Low | Heap Buffer Over-read in ASN.1 Content Parsing. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-3c8f-qq7h-7qv6 |
| CVE-2026-34181 | Low | PKCS#12 Files with PBMAC1 Are Accepted with Short HMAC Keys. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-4jgc-cj59-f9mm |
| CVE-2026-34182 | Moderate | CMS AuthEnvelopedData Processing May Accept Forged Messages. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-f9v2-4w9p-2cwc |
| CVE-2026-34183 | Moderate | Unbounded Memory Growth in the QUIC PATH_CHALLENGE Handler. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-f5vx-f6jp-89j6 |
| CVE-2026-42764 | Moderate | NULL Pointer Dereference in QUIC Server Initial Packet Handling. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-5pg7-f6xv-j6m4 |
| CVE-2026-42766 | Low | Possible NULL Dereference in Password-Based CMS Decryption. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-58mv-qqmv-gqgv |
| CVE-2026-42767 | Low | NULL Pointer Dereference in CRMF EncryptedValue Decryption. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-gxhg-7jx8-m22j |
| CVE-2026-42768 | Low | Multi-RecipientInfo Bleichenbacher Oracle in CMS_decrypt() and PKCS7_decrypt(). | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-5m8f-m8jv-3rp3 |
| CVE-2026-42769 | Low | Trust-Anchor Substitution via cert/issuer Typo in CMP rootCaKeyUpdate. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-rpj2-p5pj-r33v |
| CVE-2026-42770 | Low | FFC-DH Peer Validation Uses Attacker-Supplied q. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-3cxm-476w-ghm2 |
| CVE-2026-45445 | Moderate | AES-OCB IV Ignored on EVP_Cipher() Path. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-v446-xwfm-x7mr |
| CVE-2026-45446 | Low | Incorrect Tag Processing for Empty Messages in AES-GCM-SIV and AES-SIV modes. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-7phf-qpm5-q6p3 |
| CVE-2026-45447 | High | Heap Use-After-Free in the PKCS7_verify() Function. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-f684-cpcq-j565 |
| CVE-2026-7383 | Low | Possible Heap Buffer Overflow in ASN.1 Multibyte String Conversion. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-w853-v86g-gv7j |
| CVE-2026-9076 | Low | Out-of-Bounds Read in CMS Password-Based Decryption. | 3.5.7 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-q98x-73c3-57gj |
| CVE-2026-14456 | Low | Unbounded Memory Growth in QUIC Server Incoming Channel Queue. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260813.txt ; GHSA-9x89-v382-mjh7 |
| CVE-2026-14457 | Low | RPK Server Signature Algorithm Selection Can Dereference a Missing Certificate. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-6m2h-7hrp-6jw8 |
| CVE-2026-18798 | Moderate | QUIC Server May Trigger Double Free When Processing INITIAL Packet. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-3j55-qf57-hqc2 |
| CVE-2026-54874 | Low | Excessive Memory Use Buffering DTLS Records for a Future Epoch. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-97g4-hhwh-c697 |
| CVE-2026-63072 | Moderate | Heap Buffer Overflow in CMS Key Unwrapping. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-wp5f-6q39-q2f4 |
| CVE-2026-63073 | Low | Untrusted Sender DN Used as Format String in CMP Response Validation. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-826x-qg76-xqjx |
| CVE-2026-63074 | Low | CMP Indefinite Cache Growth of ExtraCerts. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-2q27-mpm9-44m4 |
| CVE-2026-63075 | Low | QUIC ACK-only Packet Retention Can Cause Memory Exhaustion. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-cj75-r57j-r5v8 |
| CVE-2026-63076 | Moderate | Invalid Pointer Dereference in CMP Server via Crafted protectionAlg. | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-r3hf-pf7x-wgqg |
| CVE-2026-75803 | Low | AEAD Forgeries with Empty Ciphertext When Using EVP_Cipher(). | 3.5.8 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-vr27-9w4v-hjw2 |
| CVE-2026-35189 | Low | Excessive Memory Allocation in Relative CRLDP Processing. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-3r46-fh9h-qv77 |
| CVE-2026-35191 | Low | QUIC Unvalidated Amplification Credit may be Over Accounted. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-5p85-47cf-3663 |
| CVE-2026-42772 | Low | Potential CPU DoS via O(n^2) Fragment Reassembly in QUIC. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-5r49-x3jp-qp9h |
| CVE-2026-54872 | Low | Timing Side-Channel in Scalar Multiplication for Non-NIST EC Curves. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-rv5h-5m9v-ccwc |
| CVE-2026-54873 | Low | QUIC STREAM Fragment Metadata DoS. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-8jj8-6qjx-8659 |
| CVE-2026-54875 | Low | Non-Constant-Time SM2 Scalar Multiplication on ARM64 and RISC-V. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-q4gq-r6f8-q6q9 |
| CVE-2026-72897 | Low | Out-of-Bounds Access After SSL_set_SSL_CTX() During a Handshake. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-x8gv-f6w5-h79g |
| CVE-2026-75804 | Low | QUIC Connection-Level Flow Control is Not Enforced for Streams. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-gjmh-wx93-r4pw |
| CVE-2026-75805 | Low | NULL Pointer Dereference in CMP Client Revocation Response Handling. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-gpg3-m652-f2vc |
| CVE-2026-75806 | Low | Unauthenticated and Undersized DTLS 1.2 AEAD Record Causes DoS. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-4h8f-fwpc-hwwf |
| CVE-2026-77696 | Low | Timing Side-Channel in SM2 Signature Generation. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-9qr7-mmm2-9f2r |
| CVE-2026-84782 | High | DTLS Retransmits Handshake Messages From a Stale Buffer Offset. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-6w84-hw79-7wgf |
| CVE-2026-84784 | Low | QUIC: Unbounded RETIRE_CONNECTION_ID Backlog. | 3.5.9 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-4fx9-95x6-pq4q |

### Fixed in 3.5.10 (2026-12-01)

OpenSSL released 3.5.10 on 2026-12-01 with fixes for the 12 Low-severity advisories published between 2026-11-10 and 2026-11-24 and for CVE-2026-120666, disclosed with the release. The homebrew-core formula already points at 3.5.10 (checked 2026-12-02), so the current formula fixes all 74 advisories on this page. The bottle publication date was not verified.

| CVE / Issue | Severity (OpenSSL) | Description | Fixed in (Homebrew `openssl@3`, 3.5 line) | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-107496 | Low | Infinite Loop in CMS_encrypt() With an EC Group Order of 1. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-vv67-6crp-mvmp |
| CVE-2026-88822 | Low | QUIC Uses Uninitialized Stack Bytes During Automated Peer Detection. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-m2vh-6qf5-47p9 |
| CVE-2026-88823 | Low | AES-GCM-SIV AAD Forgery After Zero-length Incremental AAD Update. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-mwpv-32cf-mj9v |
| CVE-2026-95691 | Low | Retransmitted QUIC CRYPTO Frames Can Cause DoS or One-byte Disclosure. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-q8c3-jq6j-fc5f |
| CVE-2026-95692 | Low | Out-of-Bounds Read and Incorrect IV Length Handling in AES-GCM-SIV. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-529p-7xq5-2rq6 |
| CVE-2026-107493 | Low | Use-After-Free in PEM_X509_INFO_read_bio_ex() when appending to a caller-supplied stack fails. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261117.txt ; GHSA-jvvm-vvmf-jf3r |
| CVE-2026-124709 | Low | Unbounded Memory Retention in QUIC Server for Rejected Streams. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261117.txt ; GHSA-v2xh-2vwr-xq7g |
| CVE-2026-35190 | Low | Out-of-Bounds Read in TLS 1.3 Key-Share Processing with Suite B Certificate Flag. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261117.txt ; GHSA-r3mj-hq6x-h82q |
| CVE-2026-107494 | Low | Unbounded QUIC RETIRE_CONNECTION_ID Frame Sending Queue. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-9x26-7724-x23j |
| CVE-2026-121482 | Low | Relative CRL Distribution Point Names Rebuilt per CRL in X.509 Verification. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-frqh-hqg8-j36v |
| CVE-2026-84786 | Low | Possible NULL Dereference in Non-SMTP DANE Clients. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-fwhc-6r4g-7gqw |
| CVE-2026-84785 | Low | Unbounded Out-of-Order Fragment Reassembly in QUIC Streams. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-p7pj-vwgw-498c |
| CVE-2026-120666 | Low | AES-SIV Silently Ignores Additional Authenticated Data Supplied After Plaintext. | 3.5.10 (2026-12-01) | https://openssl-library.org/news/secadv/20261201.txt ; GHSA-jmxr-64pp-4vfg |

### Not applicable to the 3.5 line

- Advisories fixed before 3.5.0 (2025-04-08), such as CVE-2024-6119, CVE-2024-9143, CVE-2024-12797 and CVE-2024-13176, are not listed: their CVE records name no affected 3.5 range. See [[linux/openssl]].
- CVE-2026-28386, CVE-2026-35188, CVE-2026-42765, CVE-2026-42771, CVE-2026-54876 and CVE-2026-84783 affect only 3.6 and/or 4.0 per their CVE records. They applied to this formula while it shipped 3.6.x.
- CVE-2026-120665, CVE-2026-120667 and CVE-2026-123780 (Moderate, advisory 20261201) affect only 4.0 and 4.1 per their CVE records.

## Security Posture Notes

- `openssl@3` is a high-value Homebrew anchor because many developer tools and local services rely on it directly or indirectly for TLS, certificate handling, and cryptographic primitives on macOS systems.
- Homebrew analytics currently report 534,400 installs over 30 days (as of 2026-04-27), which makes this formula useful as a site seed even though formula analytics are not equivalent to registry package downloads.
- Since 2025-05 the 3.5 line has 74 advisories (3 High, 11 Moderate, 60 Low by OpenSSL's rating): 61 fixed in 3.5.1 to 3.5.9 and 13 fixed in 3.5.10 (2026-12-01). The High issues are CVE-2025-15467 (CMS AuthEnvelopedData stack overflow, fixed 3.5.5), CVE-2026-45447 (`PKCS7_verify()` use-after-free, fixed 3.5.7) and CVE-2026-84782 (DTLS retransmission over-read, fixed 3.5.9).
- Formula state: the formula file has no `patch` blocks, is keg-only (`keg_only :versioned_formula`) and is set to deprecate on 2030-04-08 and disable on 2031-04-08, matching the 3.5 LTS window.
- Still open: how quickly Homebrew shipped each upstream release, and whether any lag created exposure windows.

## Dependencies of Note

- `curl`, `git`, and many language runtimes on macOS can inherit behavior from the local OpenSSL toolchain or linked libraries, making this a strong cross-link candidate once more Homebrew pages exist.

## Open Questions

- How often has the Homebrew formula lagged upstream OpenSSL security releases in a way that meaningfully affected users?
- Resolved 2026-12-01: this page lists advisories that affect the 3.5 line the formula ships; [[linux/openssl]] lists all branches.
- When did homebrew-core move `openssl@3` from 3.6.x to 3.5.x, and does Homebrew ship a separate formula for OpenSSL 4.x?
- Should Homebrew pages track bottle rebuild timing and patch-level drift as first-class fields for the future Vercel site?

## Related Pages

- [[linux/openssl]]
- [[homebrew/index]]

---
*Last updated: 2026-12-02 | Sources: Homebrew formula API and formula page (2026-04-27 install count); homebrew-core `Formula/o/openssl@3.rb` (2026-12-02); openssl/openssl `CHANGES.md` (openssl-3.5 branch) and release tags; OpenSSL advisories 20250522 to 20261201 via CVEProject/cvelistV5 CNA records; GitHub Advisory Database records listed per row*
