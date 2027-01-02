# orjson (python)

**Registry:** PyPI
**Weekly Downloads:** unknown (pypistats.org unreachable from the review environment, as of 2027-01-02)
**Repository:** https://github.com/ijl/orjson
**Security Contact:** none listed in PyPI metadata during this review
**Disclosure Policy:** none published upstream that this review could find; the December 2026 issues were disclosed by Trail of Bits while unfixed
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-10 | Trail of Bits (published research, not a commissioned audit) | orjson serializer and deserializer (Rust extension) | Published vulnerability research; methodology not reviewed here (post cited by the GHSA records) | Four memory-safety and logic flaws (CVE-2026-120506, CVE-2026-111186, CVE-2026-111189, CVE-2026-111182), all unfixed as of 3.13.0 | https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson |

## Known Vulnerabilities

Source: GitHub-reviewed records in github/advisory-database, read from a sparse clone on 2027-01-02. Each record also links a PYSEC ID in pypa/advisory-database. The current PyPI release is 3.13.0 (uploaded 2026-10-07), and four of the five records list it as `last_affected` with no fixed version.

Totals: 5 advisories (1 Critical, 3 High, 1 Moderate). 4 have no fixed release.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-120506 / GHSA-x24x-6cph-g679 / PYSEC-2026-4406 | Critical (GHSA); CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H | Out-of-bounds heap write in the compact serializer when closing nested arrays (`Formatter::end_array` through 3.11.9, `CompactFormatter::array_close` in 3.12.0 and 3.13.0). The capacity checks before each closing `]` are `debug_assert!` calls compiled out of release builds, so serializing nested arrays with `orjson.dumps()` can write past the output buffer. Affects 3.10.6 through 3.13.0 on all platforms plus certain 3.8.4 to 3.8.9 wheels. Published 2026-12-08; CERT/CC VU#691395. | No fix (3.13.0 affected) | [GHSA-x24x-6cph-g679](https://github.com/advisories/GHSA-x24x-6cph-g679), [VU#691395](https://kb.cert.org/vuls/id/691395) |
| CVE-2026-111186 / GHSA-gxwc-9pfr-x84p / PYSEC-2026-4404 | High (GHSA); CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H | Heap buffer overflow in `orjson.dumps()` when a list or tuple holds strings followed by numbers: encoded strings can use space reserved for later numbers, which are written without rechecking capacity. Can crash the process, leak data from an earlier request into returned JSON, or with a suitable heap layout allow code execution. Affects 3.12.0 and 3.13.0. Published 2026-12-10. | No fix (3.13.0 affected) | [GHSA-gxwc-9pfr-x84p](https://github.com/advisories/GHSA-gxwc-9pfr-x84p) |
| CVE-2026-111182 / GHSA-8w9h-qcf8-jg86 / PYSEC-2026-4403 | High (GHSA); CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:N | `orjson.loads()` caches object keys by a 64-bit non-cryptographic hash (XXH3 from 3.10.6, WyHash / AHash before) and reuses a cached key on a hash match without comparing strings. A colliding key can assign a value to the wrong field in the same document or in a later request in the same process, which can hide or overwrite an authorization field even after a byte-level signature check such as a JWT. Affects 2.0.10 through 3.13.0. Published 2026-12-10. | No fix (3.13.0 affected) | [GHSA-8w9h-qcf8-jg86](https://github.com/advisories/GHSA-8w9h-qcf8-jg86) |
| CVE-2026-111189 / GHSA-xx49-6mph-j9xm / PYSEC-2026-4405 | Moderate (GHSA); CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H | Use-after-free in `orjson.loads()` when passed a released C-contiguous `memoryview`: the decoder reads through a dangling pointer, which can crash the process or disclose another request's data. Requires the application to pass an already-released view. Affects 3.5.0 through 3.13.0. Published 2026-12-10. | No fix (3.13.0 affected) | [GHSA-xx49-6mph-j9xm](https://github.com/advisories/GHSA-xx49-6mph-j9xm) |
| CVE-2025-67221 / GHSA-hx9q-6w63-j58v / PYSEC-2026-107 | High (GHSA); CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P | `orjson.dumps()` does not limit recursion for deeply nested documents, allowing denial of service. Published 2026-01-22. | 3.11.6 | [GHSA-hx9q-6w63-j58v](https://github.com/advisories/GHSA-hx9q-6w63-j58v), [fix commit 62bb185](https://github.com/ijl/orjson/commit/62bb185b70785ded49c79c26f8c9781f1e6fe370) |

CVSS vectors are copied from the GHSA records, which carry no numeric base score.

## Security Posture Notes

- orjson is a Rust extension that replaces the standard `json` module in many Python web stacks (several web frameworks offer it as an optional faster JSON backend), so the serializer flaws are reachable wherever a service calls `orjson.dumps()` on attacker-influenced lists.
- As of 2027-01-02 there is no fixed release for the four December 2026 records. The CHANGELOG's newest entry is 3.13.0, and PyPI has had no upload since 2026-10-07. Downgrading does not help much: CVE-2026-111182 reaches back to 2.0.10 and CVE-2026-120506 to 3.10.6. 3.11.6 to 3.11.9 avoid only CVE-2026-111186.
- The GHSA records state no known exploitation in the wild. None is in CISA KEV (catalog 2026.12.31).
- Practical mitigations until a fix ships: switch affected services to the standard library `json` module or another serializer; avoid using orjson to parse documents whose key-to-value mapping drives authorization decisions (CVE-2026-111182).

## Dependencies of Note

- orjson ships prebuilt wheels with no runtime Python dependencies. Many packages list it as an optional extra, so inventory it as a transitive dependency too.

## Open Questions

- Watch for an orjson release after 3.13.0 that fixes the four December 2026 records and update the "Fixed in" column.
- Weekly download count was not refreshed because pypistats.org is unreachable from this environment.

## Related Pages

- [[python/fastapi]]
- [[python/starlette]]
- [[python/pyjwt]]
- [[python/index]]

---
*Last updated: 2027-01-02 | Sources: 5 GitHub-reviewed GHSA records (github/advisory-database), PyPI JSON metadata for orjson, upstream CHANGELOG.md, Trail of Bits 2026-12-10 disclosure post (via GHSA references), CERT/CC VU#691395 (via GHSA references), cisagov/kev-data 2026.12.31*
