# protobufjs (npm)

**Registry:** npm  
**Weekly Downloads:** 62,149,725 (npm downloads API, 2026-05-05 to 2026-05-11; not refreshed 2026-12-11, api.npmjs.org blocked)  
**Repository:** https://github.com/protobufjs/protobuf.js  
**Security Contact:** GitHub private vulnerability reporting / upstream SECURITY.md  
**Disclosure Policy:** https://github.com/protobufjs/protobuf.js/security/policy  
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-05-12 | OpenClaw recurring review | public advisory mapping for the npm `protobufjs` package | public-source curation (OSV.dev package query and individual vulnerability records, GitHub Advisory Database records, public CVE aliases, npm registry/download metadata, upstream SECURITY.md and release notes, local Claude-compatible proxy draft assist) | Added initial page mapping 11 public advisories across prototype pollution / injection, generated-code code injection, parser / recursion / option-path DoS, overlong UTF-8 decoding, and legacy regex DoS. Current npm `latest` was `8.2.0` during review, with maintained 7.x and 8.x release trains visible in upstream releases. | https://osv.dev/list?ecosystem=npm&q=protobufjs |
| 2026-12-11 | nightly advisory review | GitHub-reviewed advisories naming npm `protobufjs`, 2026-05 to 2026-12-11 | public-source curation (GitHub Advisory Database clone current to 2026-12-11 03:37 UTC, registry.npmjs.org metadata) | 9 advisories added (CVE-2026-45740, -48712, -54269, -54270, -59876, -59877, -137192, -137193, -137194; 1 High, 7 Moderate, 1 Low); 20 mapped in total. npm `latest` 8.8.1, `latest-7` 7.6.6. | [raw/advisory-review-20261211-0459/notes.md](../../raw/advisory-review-20261211-0459/notes.md) |
| *No public proactive source-code audit on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

This table is a package-level public advisory map from OSV.dev / GitHub Advisory Database for `protobufjs`, cross-checked against public CVE aliases where available.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2018-3738 / GHSA-762f-c2wg-m8c8 | MEDIUM | Denial of Service in protobufjs | 6.8.6, 5.0.3 | https://osv.dev/vulnerability/GHSA-762f-c2wg-m8c8 ; https://github.com/advisories/GHSA-762f-c2wg-m8c8 ; https://www.cve.org/CVERecord?id=CVE-2018-3738 |
| CVE-2022-25878 / GHSA-g954-5hwp-pp24 | HIGH | Prototype Pollution in protobufjs | 6.11.3, 6.10.3 | https://osv.dev/vulnerability/GHSA-g954-5hwp-pp24 ; https://github.com/advisories/GHSA-g954-5hwp-pp24 ; https://www.cve.org/CVERecord?id=CVE-2022-25878 |
| CVE-2023-36665 / GHSA-h755-8qp9-cq85 | CRITICAL | protobufjs Prototype Pollution vulnerability | 6.11.4, 7.2.5 | https://osv.dev/vulnerability/GHSA-h755-8qp9-cq85 ; https://github.com/advisories/GHSA-h755-8qp9-cq85 ; https://www.cve.org/CVERecord?id=CVE-2023-36665 |
| CVE-2026-41242 / GHSA-xq3m-2v4x-88gg | CRITICAL | Arbitrary code execution in protobufjs | 8.0.1, 7.5.5 | https://osv.dev/vulnerability/GHSA-xq3m-2v4x-88gg ; https://github.com/advisories/GHSA-xq3m-2v4x-88gg ; https://www.cve.org/CVERecord?id=CVE-2026-41242 |
| CVE-2026-44288 / GHSA-q6x5-8v7m-xcrf | MEDIUM | protobufjs has overlong UTF-8 decoding | 7.5.6, 8.0.2, 1.1.1 | https://osv.dev/vulnerability/GHSA-q6x5-8v7m-xcrf ; https://github.com/advisories/GHSA-q6x5-8v7m-xcrf ; https://www.cve.org/CVERecord?id=CVE-2026-44288 |
| CVE-2026-44289 / GHSA-685m-2w69-288q | HIGH | protobuf.js: Denial of service through unbounded protobuf recursion | 7.5.6, 8.0.2 | https://osv.dev/vulnerability/GHSA-685m-2w69-288q ; https://github.com/advisories/GHSA-685m-2w69-288q ; https://www.cve.org/CVERecord?id=CVE-2026-44289 |
| CVE-2026-44290 / GHSA-jvwf-75h9-cwgg | HIGH | protobuf.js: Process-wide denial of service through unsafe option paths | 7.5.6, 8.0.2 | https://osv.dev/vulnerability/GHSA-jvwf-75h9-cwgg ; https://github.com/advisories/GHSA-jvwf-75h9-cwgg ; https://www.cve.org/CVERecord?id=CVE-2026-44290 |
| CVE-2026-44291 / GHSA-75px-5xx7-5xc7 | HIGH | protobuf.js: Code generation gadget after prototype pollution | 7.5.6, 8.0.2 | https://osv.dev/vulnerability/GHSA-75px-5xx7-5xc7 ; https://github.com/advisories/GHSA-75px-5xx7-5xc7 ; https://www.cve.org/CVERecord?id=CVE-2026-44291 |
| CVE-2026-44292 / GHSA-fx83-v9x8-x52w | MEDIUM | protobuf.js: Prototype injection in generated message constructors | 7.5.6, 8.0.2 | https://osv.dev/vulnerability/GHSA-fx83-v9x8-x52w ; https://github.com/advisories/GHSA-fx83-v9x8-x52w ; https://www.cve.org/CVERecord?id=CVE-2026-44292 |
| CVE-2026-44293 / GHSA-66ff-xgx4-vchm | HIGH | protobuf.js: Code injection through bytes field defaults in generated toObject code | 7.5.6, 8.0.2 | https://osv.dev/vulnerability/GHSA-66ff-xgx4-vchm ; https://github.com/advisories/GHSA-66ff-xgx4-vchm ; https://www.cve.org/CVERecord?id=CVE-2026-44293 |
| CVE-2026-44294 / GHSA-2pr8-phx7-x9h3 | MEDIUM | protobuf.js: Denial of service from crafted field names in generated code | 7.5.6, 8.0.2 | https://osv.dev/vulnerability/GHSA-2pr8-phx7-x9h3 ; https://github.com/advisories/GHSA-2pr8-phx7-x9h3 ; https://www.cve.org/CVERecord?id=CVE-2026-44294 |
| CVE-2026-45740 / GHSA-jggg-4jg4-v7c6 | MEDIUM (CVSS 3.1 5.3) | Unbounded recursion when `Root.fromJSON()` / `Namespace.addJSON()` expand deeply nested JSON descriptors; stack exhaustion. Published 2026-05-19. | 7.5.8, 8.2.0 | [GHSA-jggg-4jg4-v7c6](https://github.com/advisories/GHSA-jggg-4jg4-v7c6) |
| CVE-2026-48712 / GHSA-wcpc-wj8m-hjx6 | HIGH (CVSS 3.1 7.5) | Unbounded recursion converting decoded messages with deeply nested `google.protobuf.Any` values to JSON / plain objects (`toJSON()`, `toObject(..., { json: true })`); crafted binary input crashes the process. Published 2026-06-15. | 7.6.1, 8.4.1 | [GHSA-wcpc-wj8m-hjx6](https://github.com/advisories/GHSA-wcpc-wj8m-hjx6) |
| CVE-2026-54269 / GHSA-f38q-mgvj-vph7 | MEDIUM (CVSS 3.1 5.3) | Schema-derived names (`hasOwnProperty` fields, `$type` in JSON descriptors, `rpcCall` service methods) shadow runtime helpers, causing exceptions or recursion (DoS) when an attacker controls schemas. Published 2026-06-15. | 7.6.3, 8.6.0 | [GHSA-f38q-mgvj-vph7](https://github.com/advisories/GHSA-f38q-mgvj-vph7) |
| CVE-2026-54270 / GHSA-94rc-8x27-4472 | MEDIUM (CVSS 3.1 5.3) | Binary decode retains every unknown field in `message.$unknowns` (added in 8.2.0) with no way to discard them, so crafted payloads amplify memory use. 8.5.0 adds decode options; 8.6.2 discards unknown fields by default. 8.x only. Published 2026-06-15. | 8.5.0 | [GHSA-94rc-8x27-4472](https://github.com/advisories/GHSA-94rc-8x27-4472) |
| CVE-2026-59877 / GHSA-j3f2-48v5-ccww | MEDIUM (CVSS 3.1 5.3) | `.proto` option parser loops forever on an option declaration that ends before `=`, blocking the event loop (`parse`, `Root.load`, `Root.loadSync`). Affects 7.5.0+ and 8.x. Published 2026-07-20. | 7.6.5, 8.6.6 | [GHSA-j3f2-48v5-ccww](https://github.com/advisories/GHSA-j3f2-48v5-ccww) |
| CVE-2026-59876 / GHSA-jfj6-75fj-8934 | MEDIUM (CVSS 3.1 4.8) | Optional Text Format extension (`protobufjs/ext/textformat`) lets a `__proto__` key in a string-keyed map entry change that map object's prototype (per-object, not global pollution). Affects 8.2.0+. Published 2026-07-20. | 8.6.5 | [GHSA-jfj6-75fj-8934](https://github.com/advisories/GHSA-jfj6-75fj-8934) |
| CVE-2026-137192 / GHSA-v773-3wx6-qc35 | MEDIUM (CVSS 3.1 5.3) | ProtoJSON and Text Format extensions pass unbounded textual integers to `BigInt`, so oversized values or map keys burn CPU. Affects 8.2.0+. The advisory's workaround text says 8.7.3, which was never published to npm; the affected range and release link give 8.8.0. Published 2026-12-09. | 8.8.0 | [GHSA-v773-3wx6-qc35](https://github.com/advisories/GHSA-v773-3wx6-qc35) |
| CVE-2026-137193 / GHSA-85hq-9rm8-3w8q | LOW (CVSS 3.1 3.7) | Malformed nested messages, map entries, packed fields, groups or unknown fields can be decoded across field and message boundaries (reflection and generated static code). Security impact needs a second trust boundary, such as a validator that reads the bytes differently. Published 2026-12-09. | 7.6.6, 8.8.0 | [GHSA-85hq-9rm8-3w8q](https://github.com/advisories/GHSA-85hq-9rm8-3w8q) |
| CVE-2026-137194 / GHSA-vr58-973w-rrxh | MEDIUM (CVSS 4.0, VA:L) | `google.protobuf.Any` `fromObject` wrapper has no recursion limit; a `@type` resolving to `Any` itself re-enters until a stack-overflow `RangeError`. Published 2026-12-09. | 7.6.6, 8.8.0 | [GHSA-vr58-973w-rrxh](https://github.com/advisories/GHSA-vr58-973w-rrxh) |

*Full OSV package listing: https://osv.dev/list?ecosystem=npm&q=protobufjs*

## Security Posture Notes

- 2026-12-11 update: nine more advisories were published from 2026-05-19 to 2026-12-09, all denial-of-service or input-confusion issues; none is rated Critical. The three published 2026-12-09 (CVE-2026-137192, -137193, -137194) were fixed in 7.6.6 / 8.8.0, released 2026-08-27, so installs current since late August are already clear. Minimum versions that clear all 20 mapped advisories: **7.6.6** on 7.x and **8.8.0** on 8.x (npm `latest` is 8.8.1). The 6.x line (`latest-6` 6.11.6) has no fix for any 2026 advisory after CVE-2026-41242.
- Three 2026 advisories (CVE-2026-54270, -59876, -137192) affect only 8.2.0+, where unknown-field retention and the optional ProtoJSON / Text Format extensions arrived.
- `protobufjs` is high-blast-radius infrastructure: npm reported more than 62 million weekly downloads during this review, and it is commonly used transitively for protobuf parsing / serialization in Node.js applications and tooling.
- Prototype-pollution and prototype-injection boundaries recur across the public record. The 2022 and 2023 advisories cover direct prototype-pollution issues, while the 2026 cluster includes generated-message constructor and code-generation gadget variants that become important when `.proto` definitions or message data can be attacker influenced.
- Dynamic code-generation paths are a distinct risk theme. Public records include `CVE-2026-41242` arbitrary code execution fixed in `7.5.5` / `8.0.1`, followed by `CVE-2026-44293` code injection through bytes-field defaults fixed in `7.5.6` / `8.0.2`.
- Resource-exhaustion records span older parser-regex DoS (`CVE-2018-3738`) and newer recursion / option-path / crafted-field-name DoS issues fixed in `7.5.6` and `8.0.2`.
- Upstream `SECURITY.md` lists only `8.x` and `7.5.x` as supported release lines, states that `< 7.5` is unsupported, and says malformed or adversarial `.proto` / JSON descriptor input is now considered part of the supported input surface for active lines.
- Upstream releases show active parallel maintenance for the 7.x and 8.x lines in 2026: `protobufjs-v7.5.5` explicitly backported two reported security fixes, `protobufjs-v7.5.6` backported input hardening and CLI fixes, and `protobufjs-v8.0.2` carried the corresponding 8.x hardening.
- The review did not perform active vulnerability hunting or exploit validation; it only normalized already-public advisory and release-note evidence.

## Dependencies of Note

- Consumers should inventory both direct `protobufjs` usage and transitive usage through code-generation / API-client tooling, because application exposure depends heavily on whether untrusted schemas, descriptors, options, or message payloads reach parser and generated-code paths.
- Package managers may resolve either 7.x or 8.x depending on dependency constraints. Public fixed versions often list both `7.5.x` and `8.0.x`, so remediation checks should verify the actually installed major line rather than assuming npm `latest` applies everywhere.

## Open Questions

- Are there public downstream incident reports or maintainer write-ups that clarify reachability for the 2026 generated-code and option-path vulnerabilities in common frameworks or API-client generators?
- Should future passes split CLI / static-code-generation exposure from runtime parser / reflection exposure for packages that use `protobufjs` only at build time?

## Related Pages

- [[npm/jsonwebtoken]]
- [[npm/js-yaml]]
- [[npm/lodash]]
- [[npm/yargs-parser]]
- [[npm/index]]

---
*Last updated: 2026-12-11 | Sources: GitHub Advisory Database records for the nine 2026-05 to 2026-12 advisories and registry.npmjs.org version metadata (2026-12-11 pass); OSV package query and individual vulnerability records for `protobufjs`; GitHub Advisory Database records; public CVE aliases; npm registry and downloads API; upstream SECURITY.md and GitHub releases; local proxy draft assist via the configured Claude-compatible proxy at 127.0.0.1:8319 used only as a drafting aid.*
