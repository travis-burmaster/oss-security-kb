# openssl (linux)

**Registry:** distro
**Weekly Downloads:** unknown (install base tracked by distro, not registry download counts)
**Repository:** https://github.com/openssl/openssl
**Security Contact:** https://www.openssl.org/community/omc.html
**Disclosure Policy:** https://www.openssl.org/policies/secpolicy.html
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| *No distro-normalized proactive audits on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

All entries reference the **upstream OpenSSL C library** release lines. Distro packages (Debian `libssl`, RHEL `openssl`, Alpine `libssl3`, etc.) backport fixes and may carry the upstream fix at a different package version — consult the relevant distro security tracker for the patched package release.

### Historical High-Severity CVEs

| CVE / Issue | Severity | Description | Fixed in (upstream) | Source |
|-------------|----------|-------------|---------------------|--------|
| CVE-2014-0160 | Critical | **Heartbleed** — Out-of-bounds read in the TLS/DTLS heartbeat extension (RFC 6520): a malformed heartbeat request with a length field larger than the payload causes OpenSSL to return up to 64 KB of server-process memory per request, exposing private keys, session tokens, and passwords without authentication and without leaving a log trace. Affected 1.0.1a–1.0.1f and 1.0.2-beta1. | 1.0.1g (2014-04-07) | https://www.openssl.org/news/secadv/20140407.txt |
| CVE-2022-0778 | High (CVSS 7.5) | **BN_mod_sqrt() infinite loop** — The BN_mod_sqrt() function enters an infinite loop for non-prime moduli; it is internally used when parsing certificates with compressed EC public keys or explicit EC parameters. A malformed certificate can trigger the loop before signature verification, making any TLS client or server that parses untrusted certificates vulnerable to remote DoS. | 1.0.2zd / 1.1.1n / 3.0.2 (2022-03-15) | https://github.com/advisories/GHSA-x3mh-jvjw-3xwx |
| CVE-2022-3602 | High (CVSS 9.8 — initially Critical) | **X.509 email address 4-byte stack overflow** — A 4-byte stack buffer overrun occurs during X.509 name constraint checking after certificate-chain signature validation. An attacker-controlled malicious CA or a CA-signed certificate can trigger the overrun. RCE is theoretically possible but mitigated by stack-layout variability; DoS (crash) is the practical impact in most deployments. | 3.0.7 (2022-11-01) | https://github.com/advisories/GHSA-8rwr-x37p-mx23 |
| CVE-2022-3786 | High (CVSS 7.5) | **X.509 email address arbitrary-length stack overflow** — A closely related name constraint flaw to CVE-2022-3602; crafting a malicious email address with multiple `.` characters overflows the stack with arbitrary length, reliably crashing the process (DoS). Fixed in the same release as CVE-2022-3602. | 3.0.7 (2022-11-01) | https://github.com/advisories/GHSA-h8jm-2x53-xhp5 |
| CVE-2023-0215 | High (CVSS 7.5) | **BIO_new_NDEF use-after-free** — When `BIO_new_NDEF()` fails (e.g., invalid CMS recipient public key) the BIO chain is not properly cleaned up and the caller's `BIO` retains stale internal pointers. A subsequent `BIO_pop()` call triggers use-after-free, typically crashing. Affected SMIME, CMS, and PKCS7 streaming APIs. | 1.0.2zj / 1.1.1t / 3.0.8 (2023-02-07) | https://github.com/advisories/GHSA-r7jw-wp68-3xch |
| CVE-2023-0286 | High | **X.400 address type confusion in X.509 GeneralName** — Type confusion between `X400Address` (ASN.1 `ASN1_STRING`) and `ASN1_TYPE` allows an attacker to pass arbitrary pointers to a `memcmp()` call, enabling memory reads or DoS. Most likely to affect applications using CRLs obtained from untrusted network sources. | 1.0.2zj / 1.1.1t / 3.0.8 (2023-02-07) | https://www.openssl.org/news/secadv/20230207.txt |
| CVE-2024-0727 | Moderate (CVSS 7.1 / AV:L) | **PKCS12 null pointer dereference** — Processing a maliciously formatted PKCS12 file (which the spec permits to contain NULL fields) causes a null pointer dereference and crash. Affected APIs: `PKCS12_parse()`, `PKCS12_unpack_p7data()`, `PKCS12_unpack_p7encdata()`, `PKCS12_unpack_authsafes()`, `PKCS12_newpass()`. FIPS modules in 3.0/3.1/3.2 unaffected. | 1.1.1y / 3.0.13 / 3.1.5 / 3.2.1 (2024-01-09) | https://github.com/advisories/GHSA-9v9h-cgj8-h64p |
| CVE-2024-5535 | Low | **SSL_select_next_proto buffer overread** — Calling `SSL_select_next_proto` with an empty (zero-length) supported-client-protocols buffer causes it to return a pointer to memory immediately past the list, potentially exposing up to 255 bytes of private data. Typically only reachable when an application accidentally passes an empty list, which ALPN prevents by construction (only NPN callers at risk). FIPS modules unaffected. | 3.0.15 / 3.1.7 / 3.2.3 / 3.3.2 (2024-09-03; advisory published 2024-06-27) | https://github.com/advisories/GHSA-4fc7-mvrr-wv2c ; https://openssl-library.org/news/secadv/20240627.txt |

### Advisories fixed 2024-09 to 2026-09

Severity is OpenSSL's own rating from the CNA record (OpenSSL rates by real-world impact, so many CVSS 7.5+ records are Low). Fixed versions and release dates come from the `CHANGES.md` file on each `openssl/openssl` release branch. Source column: OpenSSL advisory text (cited by the CVE record) and the matching GitHub Advisory Database record where one exists. None of these CVEs is in CISA KEV (catalog 2026.11.27).

| CVE / Issue | Severity (OpenSSL) | Description | Fixed in (upstream) | Source |
|-------------|----------|-------------|---------------------|--------|
| CVE-2024-6119 | Moderate | Possible denial of service in X.509 name checks. | 3.0.15 / 3.1.7 / 3.2.3 / 3.3.2 (2024-09-03) | https://openssl-library.org/news/secadv/20240903.txt ; GHSA-7m4m-pwhv-49c5 |
| CVE-2024-12797 | High | RFC7250 handshakes with unauthenticated servers don't abort as expected. | 3.2.4 / 3.3.3 / 3.4.1 (2025-02-11) | https://openssl-library.org/news/secadv/20250211.txt |
| CVE-2024-13176 | Low | Timing side-channel in ECDSA signature computation. | 3.0.16 / 3.1.8 / 3.2.4 / 3.3.3 / 3.4.1 (2025-02-11) | https://openssl-library.org/news/secadv/20250120.txt ; GHSA-r9fv-h47r-823f |
| CVE-2024-9143 | Low | Low-level invalid GF(2^m) parameters lead to OOB memory access. | 3.0.16 / 3.1.8 / 3.2.4 / 3.3.3 (2025-02-11) | https://openssl-library.org/news/secadv/20241016.txt ; GHSA-q764-r57m-9wp9 |
| CVE-2025-4575 | Low | The x509 application adds trusted use instead of rejected use. | 3.5.1 (2025-07-01) | https://openssl-library.org/news/secadv/20250522.txt ; GHSA-v8qh-5c5w-48pp |
| CVE-2025-9230 | Moderate | Out-of-bounds read & write in RFC 3211 KEK Unwrap. | 3.0.18 / 3.2.6 / 3.3.5 / 3.4.3 / 3.5.4 (2025-09-30) | https://openssl-library.org/news/secadv/20250930.txt |
| CVE-2025-9231 | Moderate | Timing side-channel in SM2 algorithm on 64 bit ARM. | 3.2.6 / 3.3.5 / 3.4.3 / 3.5.4 (2025-09-30) | https://openssl-library.org/news/secadv/20250930.txt ; GHSA-9mrx-mqmg-gwj9 |
| CVE-2025-9232 | Low | Out-of-bounds read in HTTP client no_proxy handling. | 3.0.18 / 3.2.6 / 3.3.5 / 3.4.3 / 3.5.4 (2025-09-30) | https://openssl-library.org/news/secadv/20250930.txt ; GHSA-76r2-c3cg-f5r9 |
| CVE-2025-11187 | Moderate | Improper validation of PBMAC1 parameters in PKCS#12 MAC verification. | 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-hpc7-gcqm-58fv |
| CVE-2025-15467 | High | Stack buffer overflow in CMS (Auth)EnvelopedData parsing. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-wvhq-3h88-rf6g |
| CVE-2025-15468 | Low | NULL dereference in SSL_CIPHER_find() function on unknown cipher ID. | 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-rhx3-fg8p-f9m4 |
| CVE-2025-15469 | Low | 'openssl dgst' one-shot codepath silently truncates inputs >16MB. | 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-v2vr-926q-29fr |
| CVE-2025-66199 | Low | TLS 1.3 CompressedCertificate excessive memory allocation. | 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-5888-36j9-c92p |
| CVE-2025-68160 | Low | Heap out-of-bounds write in BIO_f_linebuffer on short writes. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-g78j-46j5-97cr |
| CVE-2025-69418 | Low | Unauthenticated/unencrypted trailing bytes with low-level OCB function calls. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-78qr-24v5-7q73 |
| CVE-2025-69419 | Low | Out of bounds write in PKCS12_get_friendlyname() UTF-8 conversion. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-x77r-97gw-wh89 |
| CVE-2025-69420 | Low | Missing ASN1_TYPE validation in TS_RESP_verify_response() function. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-w42r-ph9f-9x66 |
| CVE-2025-69421 | Low | NULL Pointer Dereference in PKCS12_item_decrypt_d2i_ex function. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-w9rv-xc8m-cmqp |
| CVE-2026-22795 | Low | Missing ASN1_TYPE validation in PKCS#12 parsing. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-3vqq-45qg-2xf6 |
| CVE-2026-22796 | Low | ASN1_TYPE Type Confusion in the PKCS7_digest_from_attributes() function. | 3.0.19 / 3.3.6 / 3.4.4 / 3.5.5 / 3.6.1 (2026-01-27) | https://openssl-library.org/news/secadv/20260127.txt ; GHSA-r9hf-rxjm-gv2f |
| CVE-2026-2673 | Low | OpenSSL TLS 1.3 server may choose unexpected key agreement group. | 3.5.6 / 3.6.2 (2026-04-07) | https://openssl-library.org/news/secadv/20260313.txt ; GHSA-wj64-gh9j-xm82 |
| CVE-2026-28387 | Low | Potential Use-after-free in DANE Client Code. | 3.0.20 / 3.3.7 / 3.4.5 / 3.5.6 / 3.6.2 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-h2cc-wx97-xp8v |
| CVE-2026-28388 | Low | NULL Pointer Dereference When Processing a Delta CRL. | 3.0.20 / 3.3.7 / 3.4.5 / 3.5.6 / 3.6.2 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-rpg5-467j-c25q |
| CVE-2026-28389 | Low | Possible NULL Dereference When Processing CMS KeyAgreeRecipientInfo. | 3.0.20 / 3.3.7 / 3.4.5 / 3.5.6 / 3.6.2 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-7x88-9hgc-69gf |
| CVE-2026-28390 | Low | Possible NULL Dereference When Processing CMS KeyTransportRecipientInfo. | 3.0.20 / 3.3.7 / 3.4.5 / 3.5.6 / 3.6.2 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-fgpp-q3px-3xhc |
| CVE-2026-31789 | Low | Heap Buffer Overflow in Hexadecimal Conversion. | 3.0.20 / 3.3.7 / 3.4.5 / 3.5.6 / 3.6.2 (2026-04-07) | https://openssl-library.org/news/secadv/20260407.txt ; GHSA-j79m-9jxq-788r |
| CVE-2026-31790 | Moderate | Incorrect failure handling in RSA KEM RSASVE encapsulation — `EVP_PKEY_encapsulate()` can return success with stale ciphertext buffer contents when given an invalid RSA public key without prior key validation via `EVP_PKEY_public_check()`. | 3.0.20 / 3.3.7 / 3.4.5 / 3.5.6 / 3.6.2 | https://openssl-library.org/news/secadv/20260407.txt |
| CVE-2026-28386 | Low | OOB read in AES-CFB-128 on x86_64 with AVX-512 + VAES support during partial cipher-block processing; DoS only if over-read hits an unmapped page; no info disclosure because over-read bytes are not written to output; TLS/DTLS unaffected (CFB mode not used). | 3.6.2 | https://openssl-library.org/news/secadv/20260407.txt |
| CVE-2026-34180 | Low | Heap Buffer Over-read in ASN.1 Content Parsing. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-3c8f-qq7h-7qv6 |
| CVE-2026-34181 | Low | PKCS#12 Files with PBMAC1 Are Accepted with Short HMAC Keys. | 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-4jgc-cj59-f9mm |
| CVE-2026-34182 | Moderate | CMS AuthEnvelopedData Processing May Accept Forged Messages. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-f9v2-4w9p-2cwc |
| CVE-2026-34183 | Moderate | Unbounded Memory Growth in the QUIC PATH_CHALLENGE Handler. | 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-f5vx-f6jp-89j6 |
| CVE-2026-35188 | Moderate | Double-free When Checking OCSP Stapled Response. | 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-vc8w-w49c-4jgj |
| CVE-2026-42764 | Moderate | NULL Pointer Dereference in QUIC Server Initial Packet Handling. | 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-5pg7-f6xv-j6m4 |
| CVE-2026-42765 | Low | NULL Dereference in Certificate Verification with OCSP Checking. | 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-vm8w-j6fw-jc7r |
| CVE-2026-42766 | Low | Possible NULL Dereference in Password-Based CMS Decryption. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-58mv-qqmv-gqgv |
| CVE-2026-42767 | Low | NULL Pointer Dereference in CRMF EncryptedValue Decryption. | 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-gxhg-7jx8-m22j |
| CVE-2026-42768 | Low | Multi-RecipientInfo Bleichenbacher Oracle in CMS_decrypt() and PKCS7_decrypt(). | 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-5m8f-m8jv-3rp3 |
| CVE-2026-42769 | Low | Trust-Anchor Substitution via cert/issuer Typo in CMP rootCaKeyUpdate. | 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-rpj2-p5pj-r33v |
| CVE-2026-42770 | Low | FFC-DH Peer Validation Uses Attacker-Supplied q. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-3cxm-476w-ghm2 |
| CVE-2026-42771 | Low | Possible Out of Bounds Read in X509_VERIFY_PARAM_set1_email(). | 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-6fmj-jmjq-qcmg |
| CVE-2026-45445 | Moderate | AES-OCB IV Ignored on EVP_Cipher() Path. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-v446-xwfm-x7mr |
| CVE-2026-45446 | Low | Incorrect Tag Processing for Empty Messages in AES-GCM-SIV and AES-SIV modes. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-7phf-qpm5-q6p3 |
| CVE-2026-45447 | High | Heap Use-After-Free in the PKCS7_verify() Function. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-f684-cpcq-j565 |
| CVE-2026-7383 | Low | Possible Heap Buffer Overflow in ASN.1 Multibyte String Conversion. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-w853-v86g-gv7j |
| CVE-2026-9076 | Low | Out-of-Bounds Read in CMS Password-Based Decryption. | 3.0.21 / 3.4.6 / 3.5.7 / 3.6.3 / 4.0.1 (2026-06-09) | https://openssl-library.org/news/secadv/20260609.txt ; GHSA-q98x-73c3-57gj |
| CVE-2026-14456 | Low | Unbounded Memory Growth in QUIC Server Incoming Channel Queue. | 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260813.txt ; GHSA-9x89-v382-mjh7 |
| CVE-2026-14457 | Low | RPK Server Signature Algorithm Selection Can Dereference a Missing Certificate. | 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-6m2h-7hrp-6jw8 |
| CVE-2026-18798 | Moderate | QUIC Server May Trigger Double Free When Processing INITIAL Packet. | 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-3j55-qf57-hqc2 |
| CVE-2026-54874 | Low | Excessive Memory Use Buffering DTLS Records for a Future Epoch. | 3.0.22 / 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-97g4-hhwh-c697 |
| CVE-2026-54876 | Low | Client-Side Memory Leak in OCSP Response Checking. | 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260805.txt ; GHSA-5cfw-78wc-wvjq |
| CVE-2026-63072 | Moderate | Heap Buffer Overflow in CMS Key Unwrapping. | 3.0.22 / 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-wp5f-6q39-q2f4 |
| CVE-2026-63073 | Low | Untrusted Sender DN Used as Format String in CMP Response Validation. | 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-826x-qg76-xqjx |
| CVE-2026-63074 | Low | CMP Indefinite Cache Growth of ExtraCerts. | 3.0.22 / 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-2q27-mpm9-44m4 |
| CVE-2026-63075 | Low | QUIC ACK-only Packet Retention Can Cause Memory Exhaustion. | 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-cj75-r57j-r5v8 |
| CVE-2026-63076 | Moderate | Invalid Pointer Dereference in CMP Server via Crafted protectionAlg. | 3.0.22 / 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-r3hf-pf7x-wgqg |
| CVE-2026-75803 | Low | AEAD Forgeries with Empty Ciphertext When Using EVP_Cipher(). | 3.0.22 / 3.4.7 / 3.5.8 / 3.6.4 / 4.0.2 (2026-08-25) | https://openssl-library.org/news/secadv/20260825.txt ; GHSA-vr27-9w4v-hjw2 |
| CVE-2026-35189 | Low | Excessive Memory Allocation in Relative CRLDP Processing. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-3r46-fh9h-qv77 |
| CVE-2026-35191 | Low | QUIC Unvalidated Amplification Credit may be Over Accounted. | 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-5p85-47cf-3663 |
| CVE-2026-42772 | Low | Potential CPU DoS via O(n^2) Fragment Reassembly in QUIC. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-5r49-x3jp-qp9h |
| CVE-2026-54872 | Low | Timing Side-Channel in Scalar Multiplication for Non-NIST EC Curves. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-rv5h-5m9v-ccwc |
| CVE-2026-54873 | Low | QUIC STREAM Fragment Metadata DoS. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-8jj8-6qjx-8659 |
| CVE-2026-54875 | Low | Non-Constant-Time SM2 Scalar Multiplication on ARM64 and RISC-V. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-q4gq-r6f8-q6q9 |
| CVE-2026-72897 | Low | Out-of-Bounds Access After SSL_set_SSL_CTX() During a Handshake. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-x8gv-f6w5-h79g |
| CVE-2026-75804 | Low | QUIC Connection-Level Flow Control is Not Enforced for Streams. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-gjmh-wx93-r4pw |
| CVE-2026-75805 | Low | NULL Pointer Dereference in CMP Client Revocation Response Handling. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-gpg3-m652-f2vc |
| CVE-2026-75806 | Low | Unauthenticated and Undersized DTLS 1.2 AEAD Record Causes DoS. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-4h8f-fwpc-hwwf |
| CVE-2026-77696 | Low | Timing Side-Channel in SM2 Signature Generation. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-9qr7-mmm2-9f2r |
| CVE-2026-84782 | High | DTLS Retransmits Handshake Messages From a Stale Buffer Offset. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-6w84-hw79-7wgf |
| CVE-2026-84783 | Moderate | Use-After-Free in X.509 Extension Cache Under Concurrent Use. | 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-2pj2-4hfp-vxp8 |
| CVE-2026-84784 | Low | QUIC: Unbounded RETIRE_CONNECTION_ID Backlog. | 3.4.8 / 3.5.9 / 3.6.5 / 4.0.3 (2026-09-29) | https://openssl-library.org/news/secadv/20260929.txt ; GHSA-4fx9-95x6-pq4q |

### Advisories fixed 2026-12-01 (3.5.10 / 4.0.4 / 4.1.1)

OpenSSL released 3.5.10, 4.0.4 and 4.1.1 on 2026-12-01 (`CHANGES.md` dates and `openssl/openssl` tags). The releases fix the 12 Low-severity advisories published between 2026-11-10 and 2026-11-24 and four more CVEs disclosed with the release in advisory 20261201: three Moderate issues that affect only 4.0 and 4.1 (two in Encrypted Client Hello code, one ASN.1 re-encoding overflow) and one Low AES-SIV issue that also affects 3.5. The CNA records do not list the 3.4 or 3.6 lines, and the `openssl-3.0` and `openssl-3.6` branches show no fixes queued for 3.0.23 or 3.6.6. None of these CVEs is in CISA KEV (catalog 2026.11.30).

| CVE / Issue | Severity (OpenSSL) | Description | Fixed in (upstream) | Source |
|-------------|----------|-------------|---------------------|--------|
| CVE-2026-107496 | Low | Infinite Loop in CMS_encrypt() With an EC Group Order of 1. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) (CNA also lists 3.0.24 / 1.1.1zk / 1.0.2zt, premium-support lines) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-vv67-6crp-mvmp |
| CVE-2026-88822 | Low | QUIC Uses Uninitialized Stack Bytes During Automated Peer Detection. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-m2vh-6qf5-47p9 |
| CVE-2026-88823 | Low | AES-GCM-SIV AAD Forgery After Zero-length Incremental AAD Update. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-mwpv-32cf-mj9v |
| CVE-2026-95691 | Low | Retransmitted QUIC CRYPTO Frames Can Cause DoS or One-byte Disclosure. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-q8c3-jq6j-fc5f |
| CVE-2026-95692 | Low | Out-of-Bounds Read and Incorrect IV Length Handling in AES-GCM-SIV. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261110.txt ; GHSA-529p-7xq5-2rq6 |
| CVE-2026-107493 | Low | Use-After-Free in PEM_X509_INFO_read_bio_ex() when appending to a caller-supplied stack fails. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) (CNA also lists 3.0.24 / 1.1.1zk / 1.0.2zt, premium-support lines) | https://openssl-library.org/news/secadv/20261117.txt ; GHSA-jvvm-vvmf-jf3r |
| CVE-2026-124709 | Low | Unbounded Memory Retention in QUIC Server for Rejected Streams. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261117.txt ; GHSA-v2xh-2vwr-xq7g |
| CVE-2026-35190 | Low | Out-of-Bounds Read in TLS 1.3 Key-Share Processing with Suite B Certificate Flag. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261117.txt ; GHSA-r3mj-hq6x-h82q |
| CVE-2026-107494 | Low | Unbounded QUIC RETIRE_CONNECTION_ID Frame Sending Queue. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-9x26-7724-x23j |
| CVE-2026-121482 | Low | Relative CRL Distribution Point Names Rebuilt per CRL in X.509 Verification. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-frqh-hqg8-j36v |
| CVE-2026-84786 | Low | Possible NULL Dereference in Non-SMTP DANE Clients. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) (CNA also lists 3.0.24 / 1.1.1zk, premium-support lines) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-fwhc-6r4g-7gqw |
| CVE-2026-84785 | Low | Unbounded Out-of-Order Fragment Reassembly in QUIC Streams. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) | https://openssl-library.org/news/secadv/20261124.txt ; GHSA-p7pj-vwgw-498c |
| CVE-2026-120665 | Moderate | ECH Server Name Verification Bypass after HelloRetryRequest. A client using Encrypted Client Hello can accept a certificate for an attacker-chosen domain; an attacker who can forge DNS responses can impersonate any server the client reaches over ECH. | 4.0.4 / 4.1.1 (2026-12-01); 3.x not affected per CNA record | https://openssl-library.org/news/secadv/20261201.txt ; GHSA-qv5w-cr2g-2wfg |
| CVE-2026-123780 | Moderate | Unbounded Memory Growth in ECH Transcript Buffer From Repeated ClientHellos. An unauthenticated peer can exhaust TLS/DTLS server memory; `CHANGES.md` says default-configured servers are affected even without ECH enabled. | 4.0.4 / 4.1.1 (2026-12-01); 3.x not affected per CNA record | https://openssl-library.org/news/secadv/20261201.txt ; GHSA-qmh5-x56h-9gfj |
| CVE-2026-120667 | Moderate | Heap Buffer Overflow When Re-Encoding Cached ASN.1 Items Above INT_MAX (crafted DER CRL, certificate or CSR parsed from a buffer larger than 4 GiB; DoS). | 4.0.4 / 4.1.1 (2026-12-01); 3.x not affected per CNA record | https://openssl-library.org/news/secadv/20261201.txt ; GHSA-6qvh-54gx-q3g6 |
| CVE-2026-120666 | Low | AES-SIV Silently Ignores Additional Authenticated Data Supplied After Plaintext. | 3.5.10 / 4.0.4 / 4.1.1 (2026-12-01) (CNA also lists 3.0.24, premium-support line) | https://openssl-library.org/news/secadv/20261201.txt ; GHSA-jmxr-64pp-4vfg |

## Security Posture Notes

- OpenSSL is the most widely deployed TLS/cryptographic library on Linux and is a direct security boundary for essentially every TLS-terminating service on the internet.
- **Distro packaging complicates version tracking**: upstream fix versions above are for the OpenSSL release; Debian, Ubuntu, RHEL/CentOS, Alpine, and others backport fixes to their own package versions (e.g., Debian Bullseye ships `openssl 1.1.1n-0+deb11u6` even though upstream 1.1.1 EOL is 2023-09-11). Always check the distro security tracker for the actual patched package release.
- OpenSSL 1.0.2 reached EOL 2019-12-31 (premium support only), 1.1.1 reached EOL 2023-09-11, and 3.0 reached public EOL 2026-09-07: the last public 3.0 tag is 3.0.22 (2026-08-25), so the September 2026 fixes have no public 3.0 release. The 3.3 branch received no fix after 3.3.7 (2026-04-07). The 2026-11 and 2026-12 CVE records list fixes for 3.5 (LTS), 4.0 and 4.1 only. Upstream tags in `openssl/openssl` show 3.4.8 and 3.6.5 (2026-09-29), 4.1.0 (2026-10-23), and 3.5.10, 4.0.4 and 4.1.1 (2026-12-01).
- **2024-09 to 2026-12 at a glance:** 85 CVEs (4 High, 16 Moderate, 65 Low by OpenSSL's rating): 81 added on 2026-12-01 and 4 more disclosed with the 2026-12-01 releases. The High issues are CVE-2024-12797 (RFC 7250 raw public key clients miss server authentication failure, 3.2 to 3.4), CVE-2025-15467 (pre-authentication stack overflow parsing CMS (Auth)EnvelopedData with AEAD ciphers; OpenSSL says RCE is possible), CVE-2026-45447 (PKCS#7 / S/MIME `PKCS7_verify()` use-after-free) and CVE-2026-84782 (DTLS retransmission heap over-read that can disclose memory to the peer).
- **Recurring themes in 2026:** CMS / PKCS#7 / PKCS#12 parsing (S/MIME), the CMP and CRMF client and server code, and the QUIC stack (memory-exhaustion and flow-control issues in 3.5 and later). Applications that do not parse untrusted CMS/PKCS#7 data and do not use QUIC or CMP avoid most of the 2026 records.
- The Heartbleed (CVE-2014-0160) incident remains the most impactful OpenSSL vulnerability and shaped the modern security landscape; its architecture (heartbeat without bounds check) motivated deep structural audits.
- The November 2022 pair (CVE-2022-3602 / CVE-2022-3786) was initially designated Critical, causing widespread concern given the "next Log4Shell" narrative; the actual RCE risk was lower than feared due to stack-layout mitigations, and the advisory was later revised to High.

## Dependencies of Note

- Nearly every TLS-dependent Linux package (`curl`, `openssh`, `nginx`, `postgresql`, `python` cryptography wheels) either links or bundles OpenSSL. Pages for [[linux/curl]], [[linux/openssh]], and [[linux/nginx]] should be read alongside this page for a fuller TLS-stack picture.
- The Rust `openssl` (sfackler/rust-openssl) and `openssl-src` crates are language bindings and a bundled source copy respectively; their advisory history is tracked separately at [[rust/openssl]].
- [[homebrew/openssl@3]] tracks the macOS Homebrew formula for the 3.x branch.

## Open Questions

- Which distros should be tracked as first-class coverage targets for distro-specific backport notes (Debian, RHEL, Alpine)?
- Should future Linux pages add "distro-patched-in" columns to support easier filtering for site operators?
- Resolved 2026-12-01: the 2024-09 to 2026-04 window is now mapped from the release-branch `CHANGES.md` files.
- Resolved 2026-12-02: 3.5.10, 4.0.4 and 4.1.1 shipped on 2026-12-01 with all 12 November fixes (confirmed from `CHANGES.md` and release tags).
- Are the 3.4 and 3.6 lines affected by the November and December advisories? The CNA records name neither line, and neither branch has a newer release than 2026-09-29; not verified whether 3.6 is out of public support.
- Three advisories (CVE-2024-5535, CVE-2024-12797, CVE-2025-9230) had no GitHub Advisory Database record in the sparse clone used for this update.

## Related Pages

- [[homebrew/openssl@3]]
- [[linux/curl]]
- [[linux/openssh]]
- [[linux/nginx]]
- [[rust/openssl]]
- [[linux/index]]

---
*Last updated: 2026-12-02 | Sources: 8 earlier (GHSA-x3mh-jvjw-3xwx, GHSA-8rwr-x37p-mx23, GHSA-h8jm-2x53-xhp5, GHSA-r7jw-wp68-3xch, GHSA-9v9h-cgj8-h64p, GHSA-4fc7-mvrr-wv2c via github/advisory-database; openssl-library.org advisory references for CVE-2014-0160 / CVE-2023-0286 / CVE-2026-31790 / CVE-2026-28386) plus, for the 2024-09 to 2026-11 tables, OpenSSL advisories 20240627 to 20261201 via CVEProject/cvelistV5 CNA records, openssl/openssl `CHANGES.md` on branches 3.0 to 3.6, 4.0 and 4.1 plus release tags, and 85 GitHub Advisory Database records; CISA KEV catalog 2026.11.30*

---

## CVE-2014-0160 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** openssl | **Ecosystem:** Linux

The TLS and DTLS implementations in OpenSSL do not properly handle Heartbeat Extension packets, which allows remote attackers to obtain sensitive information. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: openssl, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2014-0160 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** openssl | **Ecosystem:** Linux

The TLS and DTLS implementations in OpenSSL do not properly handle Heartbeat Extension packets, which allows remote attackers to obtain sensitive information. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: openssl, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None
