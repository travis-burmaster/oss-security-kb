# axios (npm)

**Registry:** npm
**Weekly Downloads:** ~98,174,477 (last-week npm downloads API snapshot saved 2026-05-05; not refreshed 2026-12-14 because api.npmjs.org is blocked)
**Repository:** https://github.com/axios/axios
**Security Contact:** none listed
**Disclosure Policy:** none listed
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-14 | Claude Code nightly advisory review | public advisory refresh | public-source curation (GitHub Advisory Database records from a sparse clone current to 2026-12-14 03:37 UTC, npm registry metadata, CISA KEV catalog 2026.12.11) | Added 31 GHSA records published 2026-05-29 to 2026-09-30 (15 High, 15 Moderate, 1 Low); page now maps 57. More prototype-pollution gadgets, NO_PROXY bypasses, proxy credential leaks, HTTP/2 and fetch-adapter control bypasses, and DoS. | `raw/advisory-review-20261214-0459/notes.md` |
| 2026-05-05 | OpenClaw recurring review | public advisory refresh | public-source curation (OSV.dev package query and vulnerability records, GitHub Advisory Database links, public CVE aliases, npm registry/download metadata, local proxy synthesis used only as a drafting aid) | Refreshed axios to 25 public OSV/GHSA records, adding the May 2026 cluster around prototype-pollution gadgets, proxy bypasses, streamed size-limit bypasses, CRLF/null-byte injection, and form-data recursion DoS. | `raw/advisory-review-20260505-1439/` |
| 2026-04-12 | OpenClaw recurring review | public advisory refresh | public-source curation (OSV.dev, GitHub Advisory Database, public maintainer postmortem, npm registry metadata) | 12 published records mapped, including 1 malicious publish record and a broader SSRF / DoS / CSRF / ReDoS history | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-42xw-2xvc-qx8m / CVE-2019-10742 | High | Axios had a denial-of-service issue in older releases. | 0.18.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-42xw-2xvc-qx8m) |
| GHSA-4w2v-q235-vp99 / CVE-2020-28168 | High | Server-side request forgery in older request handling. | 0.21.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-4w2v-q235-vp99) |
| GHSA-cph5-m8f7-6c5x / CVE-2021-3749 | Moderate | Inefficient regular-expression handling could enable ReDoS. | 0.21.2 | [GitHub Advisory Database](https://github.com/advisories/GHSA-cph5-m8f7-6c5x) |
| GHSA-wf5p-g6vw-rhxx / CVE-2023-45857 | Moderate | Cross-site request forgery behavior in affected 1.x releases. | 1.6.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-wf5p-g6vw-rhxx) |
| GHSA-8hc4-vh64-cxmj / CVE-2024-39338 | High | SSRF in affected 1.x releases. | 1.7.4 | [GitHub Advisory Database](https://github.com/advisories/GHSA-8hc4-vh64-cxmj) |
| GHSA-jr5f-v2jv-69x6 / CVE-2025-27152 | High | Absolute URLs could bypass `baseURL` expectations, leading to SSRF and credential leakage in affected call patterns. | 1.8.2 | [GitHub Advisory Database](https://github.com/advisories/GHSA-jr5f-v2jv-69x6) |
| GHSA-4hjh-wcwx-xvwj / CVE-2025-58754 | Moderate | Lack of a data-size check could enable denial of service. | 1.12.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-4hjh-wcwx-xvwj) |
| GHSA-3p68-rc4w-qgx5 / CVE-2025-62718 | High | `NO_PROXY` hostname normalization mistakes could let `localhost.` (trailing dot) or IPv6 literals like `[::1]` skip NO_PROXY matching and go through the configured proxy unexpectedly, undermining SSRF defenses. | 1.15.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-3p68-rc4w-qgx5) |
| GHSA-qj83-cq47-w5f8 / CVE-2026-39865 | High | HTTP/2 session cleanup state corruption vulnerability. | 1.13.2 | [GitHub Advisory Database](https://github.com/advisories/GHSA-qj83-cq47-w5f8) |
| GHSA-fvcv-3m26-pcqx / CVE-2026-40175 | Critical | Axios did not sanitize CRLF (`\r\n`) in header values; when combined with prototype pollution elsewhere, polluted properties could be merged into headers and used for header injection / request smuggling chains (including cloud-metadata exfiltration scenarios). | 1.15.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-fvcv-3m26-pcqx) |
| GHSA-43fc-jf86-j433 / CVE-2026-25639 | Moderate | A `__proto__` key in `mergeConfig` could trigger denial of service in affected 1.x releases. | 1.13.5 | [GitHub Advisory Database](https://github.com/advisories/GHSA-43fc-jf86-j433) |
| GHSA-fw8c-xr5c-95f9 / MAL-2026-2307 | Critical | Malicious npm publishes of `axios` 1.14.1 and 0.30.4 injected `plain-crypto-js@4.2.1`, with public postmortem material saying the versions were live for about 3 hours before removal. GitHub's malware advisory warns any machine that installed or ran them should be treated as fully compromised. | No patched version for the malicious builds; avoid 1.14.1 and 0.30.4, treat 1.14.0 / 0.30.3 as known-clean rollback targets, and prefer current clean releases such as 1.16.0 | [GitHub Advisory Database](https://github.com/advisories/GHSA-fw8c-xr5c-95f9) |
| GHSA-pf86-5x62-jrwf / CVE-2026-42033 | High | Prototype-pollution read-side gadgets could affect response tampering, data exfiltration, and request hijacking paths in affected 1.x / 0.x releases. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-pf86-5x62-jrwf) |
| GHSA-5c9x-8gcm-mpgx / CVE-2026-42034 | Moderate | HTTP adapter streamed uploads could bypass `maxBodyLength` when `maxRedirects: 0`, weakening upload-size controls. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-5c9x-8gcm-mpgx) |
| GHSA-6chq-wfr3-2hj9 / CVE-2026-42035 | High | Prototype-pollution gadget path could lead to header injection in affected releases. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-6chq-wfr3-2hj9) |
| GHSA-vf2m-468p-8v99 / CVE-2026-42036 | Moderate | HTTP adapter streamed responses could bypass `maxContentLength`, weakening response-size controls. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-vf2m-468p-8v99) |
| GHSA-445q-vr5w-6q77 / CVE-2026-42037 | Moderate | Multipart/form-data streaming could allow CRLF injection through unsanitized `Blob.type` metadata. | 1.15.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-445q-vr5w-6q77) |
| GHSA-m7pr-hjqh-92cm / CVE-2026-42038 | Moderate | `no_proxy` matching could be bypassed with IP alias forms, creating an SSRF-relevant proxy-boundary issue. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-m7pr-hjqh-92cm) |
| GHSA-62hf-57xw-28j9 / CVE-2026-42039 | Moderate | Deeply nested request data passed to `toFormData` could trigger unbounded recursion and denial of service. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-62hf-57xw-28j9) |
| GHSA-xhjh-pmcv-23jw / CVE-2026-42040 | Low | Reverse-encoding behavior in `AxiosURLSearchParams` could produce a null-byte injection issue. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-xhjh-pmcv-23jw) |
| GHSA-w9j2-pvgh-6h63 / CVE-2026-42041 | Moderate | Prototype-pollution gadget in `validateStatus` merge behavior could affect status-based authentication or authorization checks. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-w9j2-pvgh-6h63) |
| GHSA-xx6v-rp6x-q39c / CVE-2026-42042 | Moderate | Prototype-pollution gadget in `withXSRFToken` boolean coercion could leak XSRF tokens cross-origin in affected call patterns. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-xx6v-rp6x-q39c) |
| GHSA-pmwg-cvhr-8vh7 / CVE-2026-42043 | High | Incomplete `NO_PROXY` fix for CVE-2025-62718 allowed bypass through RFC 1122 loopback subnet forms such as 127.0.0.0/8. | 1.15.1 / 0.31.1 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-pmwg-cvhr-8vh7) |
| GHSA-3w6x-2g7m-8v23 / CVE-2026-42044 | Moderate | Prototype-pollution gadget in `parseReviver` could enable invisible JSON response tampering. | 1.15.2 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-3w6x-2g7m-8v23) |
| GHSA-q8qp-cvcw-x6jj / CVE-2026-42264 | High | Prototype-pollution read-side gadgets in the HTTP adapter could allow credential injection and request hijacking. | 1.15.2 | [GitHub Advisory Database](https://github.com/axios/axios/security/advisories/GHSA-q8qp-cvcw-x6jj) |
| GHSA-35jp-ww65-95wh / CVE-2026-44494 | High | Prototype-pollution gadget in `config.proxy` lets polluted properties route requests through an attacker proxy, giving a full man-in-the-middle position. | 1.16.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-35jp-ww65-95wh) (published 2026-05-29) |
| GHSA-3g43-6gmg-66jw / CVE-2026-44495 | High | Prototype-pollution gadget in config merge enables credential theft and response hijacking. | 1.15.2 / 0.31.1 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-3g43-6gmg-66jw) (published 2026-05-29) |
| GHSA-654m-c8p4-x5fp / CVE-2026-44489 | Low | Patch bypass of the 1.15.2 null-prototype fix: polluted properties can still inject a `Proxy-Authorization` header. | 1.16.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-654m-c8p4-x5fp) (published 2026-05-29) |
| GHSA-898c-q2cr-xwhg / CVE-2026-44490 | Moderate | Read-side prototype-pollution gadgets in axios merge functions allow denial of service and header injection. | 1.16.0 / 0.32.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-898c-q2cr-xwhg) (published 2026-05-29) |
| GHSA-pjwm-pj3p-43mv / CVE-2026-44492 | High | `shouldBypassProxy` does not recognize IPv4-mapped IPv6 addresses, so `NO_PROXY` can be bypassed (incomplete fix for CVE-2025-62718). | 1.16.0 / 0.32.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-pjwm-pj3p-43mv) (published 2026-05-29) |
| GHSA-777c-7fjr-54vf / CVE-2026-44488 | High | Allocation of resources without limits or throttling allows denial of service. | 1.16.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-777c-7fjr-54vf) (published 2026-06-04) |
| GHSA-hfxv-24rg-xrqf / CVE-2026-44496 | High | ReDoS through cookie-name injection. | 1.16.0 / 0.32.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-hfxv-24rg-xrqf) (published 2026-06-04) |
| GHSA-j5f8-grm9-p9fc / CVE-2026-44486 | High | `Proxy-Authorization` header leaks to the redirect target when the proxy decision is re-evaluated to a direct connection. | 1.16.0 / 0.32.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-j5f8-grm9-p9fc) (published 2026-06-04) |
| GHSA-p92q-9vqr-4j8v / CVE-2026-44487 | High | Node.js HTTP adapter leaks `Proxy-Authorization` credentials to the origin server across an HTTP-to-HTTPS redirect. | 1.16.0 / 0.32.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-p92q-9vqr-4j8v) (published 2026-06-04) |
| GHSA-42h9-826w-cgv3 / CVE-2026-67313 | Moderate | Excessive recursion in `formDataToJSON` can cause denial of service. | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-42h9-826w-cgv3) (published 2026-07-20) |
| GHSA-7q8q-rj6j-mhjq / CVE-2026-67319 | Moderate | Nested axios option objects can consume polluted prototype values. | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-7q8q-rj6j-mhjq) (published 2026-07-20) |
| GHSA-f4gw-2p7v-4548 / CVE-2026-67315 | Moderate | `NO_PROXY` bypass for `0.0.0.0` local addresses. | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-f4gw-2p7v-4548) (published 2026-07-20) |
| GHSA-gcfj-64vw-6mp9 / CVE-2026-67320 | High | Node HTTP adapter can use an inherited (prototype) proxy after interceptor config cloning. | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-gcfj-64vw-6mp9) (published 2026-07-20) |
| GHSA-hcpx-6fm6-wx23 / CVE-2026-67321 | Moderate | Form serializer `maxDepth` limit bypassed through the `{}` metatoken (denial of service). | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-hcpx-6fm6-wx23) (published 2026-07-20) |
| GHSA-jqh4-m9w3-8hp9 / CVE-2026-67317 | Moderate | Fetch adapter `ReadableStream` uploads bypass `maxBodyLength`. | 1.18.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-jqh4-m9w3-8hp9) (published 2026-07-20) |
| GHSA-mmx7-hfxf-jppx / CVE-2026-67316 | Moderate | Prototype-pollution gadgets can alter request construction. | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-mmx7-hfxf-jppx) (published 2026-07-20) |
| GHSA-mwf2-3pr3-8698 / CVE-2026-67318 | Moderate | HTTP/2 streamed uploads bypass `maxBodyLength`. | 1.18.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-mwf2-3pr3-8698) (published 2026-07-20) |
| GHSA-pmv8-rq9r-6j72 / CVE-2026-67312 | Moderate | Deep `formToJSON` key recursion can cause denial of service. | 1.18.0 / 0.33.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-pmv8-rq9r-6j72) (published 2026-07-20) |
| GHSA-xj6q-8x83-jv6g / CVE-2026-67314 | Moderate | Polluted `auth` subfields can inject HTTP Basic credentials. | 1.18.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-xj6q-8x83-jv6g) (published 2026-07-20) |
| GHSA-3pq3-5fj3-cg6v / CVE-2026-101898 | High | HTTP/2 adapter bypasses the configured DNS `lookup` and proxy controls. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-3pq3-5fj3-cg6v) (published 2026-09-30) |
| GHSA-44g4-m2mj-wpvx / CVE-2026-101899 | Moderate | CIDR-form `NO_PROXY` entries are ignored, so requests to internal IP ranges still go through the proxy. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-44g4-m2mj-wpvx) (published 2026-09-30) |
| GHSA-4hqw-qxg8-jxx2 / CVE-2026-101900 | Moderate | Fetch adapter header injection through an inherited `FormData` `getHeaders`. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-4hqw-qxg8-jxx2) (published 2026-09-30) |
| GHSA-542g-h47m-68v8 / CVE-2026-101901 | High | Unhandled `error` event during HTTP/2 `ClientHttp2Session` initialization crashes the process (denial of service). | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-542g-h47m-68v8) (published 2026-09-30) |
| GHSA-9fr6-4gfg-395g / CVE-2026-101902 | Moderate | Prototype-pollution gadget in the default instance: an inherited `Object.prototype.method` overrides the HTTP method. | 1.20.0 / 0.34.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-9fr6-4gfg-395g) (published 2026-09-30) |
| GHSA-c29m-xwm3-cm6r / CVE-2026-101903 | High | ReDoS in the `fromDataURI` `data:` URL parser freezes the Node event loop. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-c29m-xwm3-cm6r) (published 2026-09-30) |
| GHSA-j8rh-479h-cp32 / CVE-2026-101904 | Moderate | Header injection through inherited `headers` after a minimal interceptor. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-j8rh-479h-cp32) (published 2026-09-30) |
| GHSA-m8m8-qj5v-23w3 / CVE-2026-101905 | High | Node HTTP adapter prototype-pollution gadget allows request socket hijack through an inherited `createConnection`. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-m8m8-qj5v-23w3) (published 2026-09-30) |
| GHSA-mghh-pgcx-3jjj / CVE-2026-101906 | High | Quadratic ReDoS in `shouldBypassProxy` host normalization, reachable through an untrusted redirect `Location`. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-mghh-pgcx-3jjj) (published 2026-09-30) |
| GHSA-r4gj-5m52-g5wh / CVE-2026-101907 | High | Fetch adapter does not enforce `maxRedirects: 0`, allowing redirect-based SSRF. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-r4gj-5m52-g5wh) (published 2026-09-30) |
| GHSA-vh66-26gq-q6x8 / CVE-2026-101908 | Moderate | Prototype-pollution gadget in the fetch adapter can alter outbound requests. | 1.20.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-vh66-26gq-q6x8) (published 2026-09-30) |
| GHSA-x97p-jq2g-jp4f / CVE-2026-101909 | High | Prototype-pollution gadget in `toFormData` options. | 1.20.0 / 0.34.0 | [GHSA](https://github.com/axios/axios/security/advisories/GHSA-x97p-jq2g-jp4f) (published 2026-09-30) |

## Security Posture Notes

- Axios has a substantial public advisory history spanning classic library flaws and one major supply-chain incident: SSRF, proxy / URL-handling mistakes, denial of service, ReDoS, CSRF-style request handling issues, HTTP/2 state corruption, prototype-pollution gadget chains, streamed size-limit bypasses, form-data / URL encoding injection, and the March 2026 malicious publish event.
- The public record shows SSRF-adjacent behavior recurring across multiple years: older SSRF in 0.x, absolute-URL / `baseURL` credential leakage in 1.8.2, `NO_PROXY` normalization mistakes fixed in 1.15.0, and the May 2026 follow-on IP-alias / loopback-subnet bypasses fixed in 1.15.1 / 0.31.1. That makes outbound-request policy and URL construction one of the package's clearest long-term risk themes.
- The March 2026 malicious publish stands apart from normal code defects. Public maintainer postmortem material says compromised versions `1.14.1` and `0.30.4` injected `plain-crypto-js@4.2.1`, were available for about 3 hours, and should be treated as host-compromise events rather than ordinary vulnerable versions.
- The May 2026 advisory cluster also shows that axios can become a gadget surface when applications have prototype pollution elsewhere: several records describe polluted properties influencing headers, credentials, XSRF-token behavior, JSON response parsing, or status validation.
- Public remediation guidance around the malicious publish is unusually strong: GitHub's advisory says affected machines should be considered fully compromised and secrets should be rotated from a different machine; the maintainer postmortem additionally points defenders at `sfrclak.com` and `142.11.206.73` as indicators mentioned during response.
- Axios's blast radius is unusually large because the package remains one of npm's most widely downloaded HTTP clients (~97.7M weekly downloads in this pass), so even narrowly scoped request-handling flaws can have broad downstream impact.
- **2026-12-14 refresh.** GitHub published 31 more axios advisories on 2026-05-29, 06-04, 07-20 and 09-30. Their fixes shipped in 1.15.2 / 0.31.1 (one record), 1.16.0 / 0.32.0 (2026-05-02 / 05-04), 1.18.0 / 0.33.0 (2026-06-14) and 1.20.0 / 0.34.0 (2026-08-26 / 09-16). 15 are High, 15 Moderate, 1 Low. None is Critical and none is on CISA KEV (catalog 2026.12.11).
- The 2026 pattern did not stop after May. 11 of the 31 are described by GHSA as prototype-pollution gadgets (in `config.proxy`, config merge, merge functions, nested options, request construction, `auth`, the default instance's `method`, `createConnection`, the fetch adapter and `toFormData`), and three more involve inherited `proxy`, `headers` or `FormData.getHeaders` properties. GHSA-654m-c8p4-x5fp is a patch bypass of the 1.15.2 null-prototype fix. These only matter when the application already has a prototype-pollution bug, but several give credential theft, proxy MITM or socket hijack when it does.
- `NO_PROXY` handling needed four more fixes after CVE-2025-62718 and CVE-2026-42043: IPv4-mapped IPv6 (1.16.0), `0.0.0.0` (1.18.0), CIDR entries ignored (1.20.0) and an O(N²) ReDoS in host normalization (1.20.0). Two 1.16.0 fixes stop `Proxy-Authorization` leaking to redirect targets.
- Newer adapters added new bypasses: the HTTP/2 adapter skipped the configured DNS `lookup` and proxy (CVE-2026-101898) and could crash on an unhandled session `error` (CVE-2026-101901); the fetch adapter ignored `maxRedirects: 0` (redirect SSRF, CVE-2026-101907) and `maxBodyLength` for `ReadableStream` uploads.
- **Minimum safe versions for the 57 mapped advisories:** 1.20.0 on 1.x and 0.34.0 on 0.x. npm registry metadata on 2026-12-14 shows `latest` 1.22.0 (2026-12-02) and `v0x` 0.36.0. No GitHub-reviewed advisory names a version above 1.20.0 / 0.34.0 as of this pass.

## Dependencies of Note

- `plain-crypto-js@4.2.1` was the malicious dependency injected into the compromised 2026 npm publishes.
- Because multiple public advisories center on URL parsing, proxy handling, headers, config merge behavior, and prototype-pollution read-side gadgets, downstream applications should also treat adjacent config-merging and prototype-pollution bugs in their own stacks as part of the practical exposure picture.

## Open Questions

- Has axios published a formal SECURITY.md or disclosure workflow since the March 2026 compromise, beyond the public postmortem issue?
- Which of axios's newer request-routing and proxy-hardening changes were driven by independent bug reports versus follow-on fixes after earlier SSRF findings?
- Should a future KB pass split axios into thematic subsections (SSRF/proxy, prototype-pollution gadgets, size-limit/DoS, injection, supply-chain incident) so the table remains readable as public records continue to grow?

## Related Pages

- [[npm/index]]
- [[npm/express]]
- [[python/requests]]
- [[python/urllib3]]

---
*Last updated: 2026-12-14 | Sources: 9 (GitHub Advisory Database sparse clone 2026-12-14 for the 31 records added that day, CISA KEV catalog 2026.12.11, OSV.dev package query and vulnerability records for npm/axios, GitHub Advisory Database entries linked from OSV, public CVE/NVD aliases referenced by OSV/GHSA records, axios maintainer postmortem issue on the March 2026 compromise, npm registry metadata, npm downloads API, local Claude-compatible proxy synthesis saved under `raw/advisory-review-20260505-1439/` and used only as a drafting aid)*
