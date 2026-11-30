# curl (Homebrew)

**Registry:** Homebrew
**Weekly Downloads:** unknown (formulae.brew.sh API returns HTTP 403 from this environment; curl is one of the most-installed Homebrew formulae)
**Repository:** https://github.com/curl/curl (upstream); formula: https://github.com/Homebrew/homebrew-core/blob/master/Formula/c/curl.rb
**Security Contact:** curl-security@haxx.se
**Disclosure Policy:** https://curl.se/docs/security.html
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-11-30 | OSS Security KB | Homebrew `curl` formula (homebrew-core master, 8.23.0) mapped against curl's upstream advisory index (`curl/curl-www` `docs/vuln.pm`, read 2026-11-30) and the formula's configure flags | automated (advisory mapping, not an audit) | 78 upstream advisories added for 2025-02-05 to 2026-10-14 (1 High, 17 Medium, 60 Low by curl's rating); 3 earlier rows corrected; current formula 8.23.0 includes every listed fix; no curl CVE in CISA KEV (catalog 2026.11.27) | [vuln.pm](https://github.com/curl/curl-www/blob/master/docs/vuln.pm), [curl.rb](https://github.com/Homebrew/homebrew-core/blob/master/Formula/c/curl.rb) |

*Upstream curl maintains its own security release history at https://curl.se/docs/vuln.html.*

## Known Vulnerabilities

The Homebrew `curl` formula builds the upstream release tarball with no Homebrew patches, and the stable formula carries only the newest upstream release, so "Fixed in" is the Homebrew version as well as the upstream one. Severity is the curl project's own rating.

### 2025-2026 advisories (upstream curl security advisories)

All 78 curl advisories announced from 2025-02-05 through 2026-10-14, generated from the upstream advisory index (`docs/vuln.pm`). "Fixed in" is the first upstream release after the last affected version. No newer advisory was listed on 2026-11-30.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-107929 | Low | Local interface connection reuse mixup (affects 8.9.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-107929.html) |
| CVE-2026-107928 | Low | Info leak uploading over WebSockets with GnuTLS (affects 7.86.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-107928.html) |
| CVE-2026-94266 | Low | Password leak in CURLINFO_EFFECTIVE_URL (affects 7.62.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-94266.html) |
| CVE-2026-94265 | Low | Authorization: Negotiate sent to foreign origin (affects 8.21.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-94265.html) |
| CVE-2026-92392 | High | HTTP/2 upload Use-After-Free (affects 8.12.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92392.html) |
| CVE-2026-92391 | Low | Curl_mime_free stack overflow by recursion (affects 7.56.0 to 8.22.0; libcurl; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92391.html) |
| CVE-2026-92390 | Low | -J no-clobber guarantee bypassed with 103 early hints (affects 7.20.0 to 8.22.0; curl tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92390.html) |
| CVE-2026-92389 | Low | TFTP direction confusion (affects 7.15.0 to 8.22.0; libcurl; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92389.html) |
| CVE-2026-92388 | Low | FTP wildcard write callback mixup (affects 7.21.0 to 8.22.0; libcurl; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92388.html) |
| CVE-2026-92387 | Low | Never-ending loop via server response omission (affects 8.10.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92387.html) |
| CVE-2026-92386 | Low | Server-set cookie aborts cookie jar load (affects 8.7.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-92386.html) |
| CVE-2026-86415 | Low | Auto client cert connection reuse mixup (affects 8.21.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-86415.html) |
| CVE-2026-86414 | Low | Leaking host credentials to HTTP proxy (affects 7.10.8 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-86414.html) |
| CVE-2026-86413 | Low | Negotiate credentials sent to redirected origin (affects 8.21.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-86413.html) |
| CVE-2026-87866 | Low | WolfSSL public-key pinning bypass (affects 7.43.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-87866.html) |
| CVE-2026-87865 | Low | Knownhost callback mismatches key as missing (affects 7.69.1 to 8.22.0; libcurl; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-87865.html) |
| CVE-2026-86412 | Low | Server-set cookie erases cookie jar (affects 8.18.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-86412.html) |
| CVE-2026-86411 | Low | FTP connection reuse inherits client-certificate (affects 8.21.0 to 8.21.0; libcurl and tool; announced 2026-10-14) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-86411.html) |
| CVE-2026-86410 | Low | Redirect to SFTP or SCP bypasses host verification (affects 7.81.0 to 8.22.0; curl tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-86410.html) |
| CVE-2026-86409 | Low | Stale SigV4 headers sent unintended (affects 7.75.0 to 8.21.0; libcurl; announced 2026-10-14) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-86409.html) |
| CVE-2026-87864 | Low | IMAP APPEND plus CRLF conversion command injection (affects 7.30.0 to 8.21.0; libcurl and tool; announced 2026-10-14) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-87864.html) |
| CVE-2026-87863 | Low | HSTS response erases persisted entries (affects 8.2.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-87863.html) |
| CVE-2026-87862 | Low | HSTS cache import drops longer-lived child (affects 8.11.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-87862.html) |
| CVE-2026-87861 | Low | Cross-origin reuse of a Negotiate connection (affects 8.21.0 to 8.22.0; libcurl and tool; announced 2026-10-14) | 8.23.0 | [curl advisory](https://curl.se/docs/CVE-2026-87861.html) |
| CVE-2026-82208 | Low | WolfSSL CA-cache hit overrides callback (affects 8.9.1 to 8.21.0; libcurl; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-82208.html) |
| CVE-2026-82209 | Low | Domain-scoped PSL domain cookie (affects 7.46.0 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-82209.html) |
| CVE-2026-80255 | Low | Secure cookie attribute bypass with tab (affects 8.13.0 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-80255.html) |
| CVE-2026-80231 | Low | Native CA store conn reuse (affects 7.71.0 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-80231.html) |
| CVE-2026-80230 | Low | OpenSSL pinning bypass (affects 7.45.0 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-80230.html) |
| CVE-2026-80229 | Low | OpenSSL provider use-after-free (affects 8.14.0 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-80229.html) |
| CVE-2026-19931 | Medium | Negotiate ambient user conn reuse (affects 7.64.1 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-19931.html) |
| CVE-2026-18924 | Low | HTTP/2 server push UAF (affects 7.44.0 to 8.21.0; libcurl; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-18924.html) |
| CVE-2026-13608 | Low | OpenLDAP SASL authentication bypass (affects 7.82.0 to 8.21.0; libcurl and tool; announced 2026-09-02) | 8.22.0 | [curl advisory](https://curl.se/docs/CVE-2026-13608.html) |
| CVE-2026-12064 | Low | Proto-default skips SSH verification (affects 7.81.0 to 8.20.0; curl tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-12064.html) |
| CVE-2026-11856 | Medium | Cross-origin Digest auth state leak (affects 7.10.6 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-11856.html) |
| CVE-2026-11586 | Low | WS Auto-PONG memory exhaustion (affects 8.16.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-11586.html) |
| CVE-2026-11564 | Low | Native CA trust persist (affects 8.17.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-11564.html) |
| CVE-2026-11352 | Low | QUIC zero-length UDP datagrams busy-loop (affects 8.18.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-11352.html) |
| CVE-2026-9546 | Low | Sending old referer (affects 8.18.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-9546.html) |
| CVE-2026-10536 | Low | HTTP/2 stream-dependency tree UAF (affects 7.88.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-10536.html) |
| CVE-2026-9547 | Low | SSH improper host validation (affects 7.69.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-9547.html) |
| CVE-2026-9079 | Medium | Stale proxy password leak (affects 8.8.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-9079.html) |
| CVE-2026-9545 | Low | Exposing HTTP/3 early data (affects 8.11.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-9545.html) |
| CVE-2026-9080 | Low | UAF after pause in socket callback (affects 8.13.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-9080.html) |
| CVE-2026-8927 | Medium | Env-set cross-proxy Digest auth state leak (affects 7.12.0 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8927.html) |
| CVE-2026-8926 | Low | Password leak with netrc and user in URL (affects 8.11.1 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8926.html) |
| CVE-2026-8925 | Medium | SASL double-free (affects 8.15.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8925.html) |
| CVE-2026-8932 | Low | Incomplete mTLS config matching in conn reuse (affects 7.7 to 8.20.0; libcurl; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8932.html) |
| CVE-2026-8924 | Low | Trailing dot domain super cookie (affects 7.46.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8924.html) |
| CVE-2026-8458 | Low | Wrong reuse for different services (affects 7.43.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8458.html) |
| CVE-2026-8286 | Low | Wrong STARTTLS connection reuse (affects 7.30.0 to 8.20.0; libcurl and tool; announced 2026-06-24) | 8.21.0 | [curl advisory](https://curl.se/docs/CVE-2026-8286.html) |
| CVE-2026-7168 | Medium | Cross-proxy Digest auth state leak (affects 7.12.0 to 8.19.0; libcurl; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-7168.html) |
| CVE-2026-7009 | Medium | OCSP stapling bypass with Apple SecTrust (affects 8.17.0 to 8.19.0; libcurl and tool; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-7009.html) |
| CVE-2026-6429 | Medium | Netrc credential leak with reused proxy connection (affects 7.14.0 to 8.19.0; libcurl; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-6429.html) |
| CVE-2026-6276 | Low | Stale custom cookie host causes cookie leak (affects 7.71.0 to 8.19.0; libcurl; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-6276.html) |
| CVE-2026-6253 | Medium | Proxy credentials leak over redirect-to proxy (affects 7.14.1 to 8.19.0; libcurl and tool; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-6253.html) |
| CVE-2026-5773 | Low | Wrong reuse of SMB connection (affects 7.40.0 to 8.19.0; libcurl and tool; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-5773.html) |
| CVE-2026-5545 | Medium | Wrong reuse of HTTP Negotiate connection (affects 7.10.6 to 8.19.0; libcurl and tool; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-5545.html) |
| CVE-2026-4873 | Low | Connection reuse ignores TLS requirement (affects 7.20.0 to 8.19.0; libcurl and tool; announced 2026-04-29) | 8.20.0 | [curl advisory](https://curl.se/docs/CVE-2026-4873.html) |
| CVE-2026-3805 | Medium | Use after free in SMB connection reuse (affects 8.13.0 to 8.18.0; libcurl and tool; announced 2026-03-11) | 8.19.0 | [curl advisory](https://curl.se/docs/CVE-2026-3805.html) |
| CVE-2026-3784 | Low | Wrong proxy connection reuse with credentials (affects 7.7 to 8.18.0; libcurl and tool; announced 2026-03-11) | 8.19.0 | [curl advisory](https://curl.se/docs/CVE-2026-3784.html) |
| CVE-2026-3783 | Medium | Token leak with redirect and netrc (affects 7.33.0 to 8.18.0; libcurl and tool; announced 2026-03-11) | 8.19.0 | [curl advisory](https://curl.se/docs/CVE-2026-3783.html) |
| CVE-2026-1965 | Medium | Bad reuse of HTTP Negotiate connection (affects 7.10.6 to 8.18.0; libcurl and tool; announced 2026-03-11) | 8.19.0 | [curl advisory](https://curl.se/docs/CVE-2026-1965.html) |
| CVE-2025-15224 | Low | Libssh key passphrase bypass without agent set (affects 7.58.0 to 8.17.0; libcurl and tool; announced 2026-01-07) | 8.18.0 | [curl advisory](https://curl.se/docs/CVE-2025-15224.html) |
| CVE-2025-15079 | Low | Libssh global known_hosts override (affects 7.58.0 to 8.17.0; libcurl and tool; announced 2026-01-07) | 8.18.0 | [curl advisory](https://curl.se/docs/CVE-2025-15079.html) |
| CVE-2025-14819 | Low | OpenSSL partial chain store policy bypass (affects 7.87.0 to 8.17.0; libcurl; announced 2026-01-07) | 8.18.0 | [curl advisory](https://curl.se/docs/CVE-2025-14819.html) |
| CVE-2025-14524 | Low | Bearer token leak on cross-protocol redirect (affects 7.33.0 to 8.17.0; libcurl and tool; announced 2026-01-07) | 8.18.0 | [curl advisory](https://curl.se/docs/CVE-2025-14524.html) |
| CVE-2025-14017 | Medium | Broken TLS options for threaded LDAPS (affects 7.17.0 to 8.17.0; libcurl; announced 2026-01-07) | 8.18.0 | [curl advisory](https://curl.se/docs/CVE-2025-14017.html) |
| CVE-2025-13034 | Medium | No QUIC certificate pinning with GnuTLS (affects 8.8.0 to 8.17.0; libcurl and tool; announced 2026-01-07) | 8.18.0 | [curl advisory](https://curl.se/docs/CVE-2025-13034.html) |
| CVE-2025-10966 | Low | Missing SFTP host verification with wolfSSH (affects 7.69.0 to 8.16.0; libcurl and tool; announced 2025-11-05) | 8.17.0 | [curl advisory](https://curl.se/docs/CVE-2025-10966.html) |
| CVE-2025-10148 | Low | Predictable WebSocket mask (affects 8.11.0 to 8.15.0; libcurl and tool; announced 2025-09-10) | 8.16.0 | [curl advisory](https://curl.se/docs/CVE-2025-10148.html) |
| CVE-2025-9086 | Low | Out of bounds read for cookie path (affects 8.13.0 to 8.15.0; libcurl; announced 2025-09-10) | 8.16.0 | [curl advisory](https://curl.se/docs/CVE-2025-9086.html) |
| CVE-2025-5399 | Low | WebSocket endless loop (affects 8.13.0 to 8.14.0; libcurl; announced 2025-06-04) | 8.14.1 | [curl advisory](https://curl.se/docs/CVE-2025-5399.html) |
| CVE-2025-5025 | Medium | No QUIC certificate pinning with wolfSSL (affects 8.5.0 to 8.13.0; libcurl and tool; announced 2025-05-28) | 8.14.0 | [curl advisory](https://curl.se/docs/CVE-2025-5025.html) |
| CVE-2025-4947 | Medium | QUIC certificate check skip with wolfSSL (affects 8.8.0 to 8.13.0; libcurl and tool; announced 2025-05-28) | 8.14.0 | [curl advisory](https://curl.se/docs/CVE-2025-4947.html) |
| CVE-2025-0725 | Low | Gzip integer overflow (affects 7.10.5 to 8.11.1; libcurl and tool; announced 2025-02-05) | 8.12.0 | [curl advisory](https://curl.se/docs/CVE-2025-0725.html) |
| CVE-2025-0665 | Low | Eventfd double close (affects 8.11.1 to 8.11.1; libcurl and tool; announced 2025-02-05) | 8.12.0 | [curl advisory](https://curl.se/docs/CVE-2025-0665.html) |
| CVE-2025-0167 | Low | Netrc and default credential leak (affects 7.76.0 to 8.11.1; libcurl and tool; announced 2025-02-05) | 8.12.0 | [curl advisory](https://curl.se/docs/CVE-2025-0167.html) |

### Earlier advisories

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2024-8096 | Medium | OCSP stapling bypass with GnuTLS: revoked certificates can pass verification. Homebrew curl uses OpenSSL, so Homebrew installs are not affected | 8.10.0 | [curl advisory](https://curl.se/docs/CVE-2024-8096.html) |
| CVE-2024-7264 | Low | ASN.1 date parser overread when retrieving certificate information with `CURLINFO_CERTINFO` (affects 7.32.0 to 8.9.0; corrected 2026-11-30 from "Medium, use-after-free, 8.9.0") | 8.9.1 | [curl advisory](https://curl.se/docs/CVE-2024-7264.html) |
| CVE-2024-2004 | Low | Usage of disabled protocol: `--proto -all,-http` still allows plaintext requests (affects 7.85.0 to 8.6.0; upstream lists 8.7.0 as the first unaffected version, corrected 2026-11-30 from 8.7.1) | 8.7.0 | [curl advisory](https://curl.se/docs/CVE-2024-2004.html) |
| CVE-2023-38545 | High | SOCKS5 heap buffer overflow: too-long hostnames overflow a heap buffer in the SOCKS5 slow-path handshake | 8.4.0 | [curl advisory](https://curl.se/docs/CVE-2023-38545.html) |
| CVE-2023-38546 | Low | Cookie injection with none file (libcurl) | 8.4.0 | [curl advisory](https://curl.se/docs/CVE-2023-38546.html) |

## Security Posture Notes

**Current formula:** `curl` 8.23.0 on homebrew-core master (read 2026-11-30), which contains every fix listed. Homebrew users below 8.23.0 are exposed to CVE-2026-92392 (High, HTTP/2 upload use-after-free, 8.12.0 to 8.22.0), which the advisory says a malicious server can turn into code execution under narrow preconditions. Homebrew does not ship curl's 8.20.x, 8.16.x or 8.14.x backport branches, so 8.23.0 is the only Homebrew fix.

**Which backend-specific advisories apply:** The formula configures `--with-ssl` (OpenSSL, `openssl@4`) as the default TLS backend, `--with-libssh2` for SCP/SFTP, `--with-ngtcp2 --with-nghttp3` for HTTP/3, `--with-gssapi` (Negotiate/Kerberos), and on macOS `--with-apple-sectrust`. Read against those flags:
- Apply: the OpenSSL advisories (CVE-2026-80230 pinning bypass, CVE-2026-80229 provider use-after-free, CVE-2025-14819 partial chain policy bypass), the Negotiate connection-reuse and credential advisories (CVE-2026-19931, CVE-2026-5545, CVE-2026-1965, CVE-2026-94265, CVE-2026-87861, CVE-2026-86413), and on macOS CVE-2026-7009 (OCSP stapling bypass with Apple SecTrust, 8.17.0 to 8.19.0).
- Do not apply to the Homebrew build: the GnuTLS (CVE-2026-107928, CVE-2025-13034), wolfSSL (CVE-2026-87866, CVE-2026-82208, CVE-2025-5025, CVE-2025-4947), wolfSSH (CVE-2025-10966) and libssh (CVE-2025-15224, CVE-2025-15079) advisories.
- This split is derived from the formula's configure flags, not from a Homebrew statement.

**Homebrew vs system curl:** macOS ships `/usr/bin/curl` with the OS, patched on Apple's schedule. Homebrew's curl lives at `/opt/homebrew/bin/curl` (Apple Silicon) or `/usr/local/bin/curl` (Intel) and is keg-only on macOS, so it is not first in `$PATH` unless the user adds it. Scripts that call `curl` without a path often still use Apple's build.

**Libcurl consumers:** Applications that bundle their own libcurl are not updated by `brew upgrade curl`. Homebrew formulae that link Homebrew's libcurl pick up the fix on upgrade.

**Patch lag:** Homebrew formula update dates for the 2025 and 2026 releases were not verified in this pass. The 2026-10-14 release (8.23.0) fixed 24 CVEs.

## Dependencies of Note

- `openssl@4` — default TLS backend (the earlier version of this page named `openssl@3`). See [[homebrew/openssl@3]]; OpenSSL CVEs affect Homebrew curl independently of curl's own advisories.
- `libssh2` — SCP/SFTP support; libssh2 CVEs can reach curl.
- `libnghttp2`, `libngtcp2`, `libnghttp3` — HTTP/2 and HTTP/3 stacks.
- `brotli`, `zstd`, `libpsl`, `libidn2` (Linux and older macOS) — content decoding, public suffix list and IDN support.

## Open Questions

- Resolved 2026-11-30: current Homebrew curl is 8.23.0, and the post-8.12.0 advisories are now mapped.
- Confirm when homebrew-core shipped 8.23.0 (the CVE-2026-92392 fix) from commit history.
- Does the formula build LDAP support (CVE-2026-13608, CVE-2025-14017)? The configure flags do not set it explicitly.
- Does the OpenSSL-backed QUIC stack (ngtcp2) make CVE-2026-11352 (QUIC zero-length datagram busy loop, 8.18.0 to 8.20.0) reachable in Homebrew builds?

## Related Pages

- [[linux/curl]]
- [[homebrew/openssl@3]]
- [[homebrew/git]]
- [[homebrew/index]]

---
*Last updated: 2026-11-30 | Sources: curl/curl-www `docs/vuln.pm` and per-CVE `docs/CVE-<id>.md`, curl/curl release tags, homebrew-core `Formula/c/curl.rb` (8.23.0), CISA KEV catalog 2026.11.27*
