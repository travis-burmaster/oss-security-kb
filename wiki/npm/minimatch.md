# minimatch (npm)

**Registry:** npm
**Weekly Downloads:** ~107,981,168 (week before 2026-04-23; not refreshed 2027-01-01 because api.npmjs.org is blocked from the review environment)
**Current Version:** 11.0.33 (`latest`, published 2026-12-31); legacy dist-tags 9.0.9, 8.0.7, 7.4.9, 6.2.3, 5.1.9, 4.2.6, 3.1.5
**Repository:** https://github.com/isaacs/minimatch
**Security Contact:** GitHub Security Advisories
**Disclosure Policy:** https://github.com/isaacs/minimatch/security/advisories
**Current Status:** advisory mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2027-01-01 | OSS Security KB | advisory update | GHSA database lookup (sparse clone of github/advisory-database, current to 2027-01-01 03:40 UTC) + npm registry metadata | 5 new advisories mapped (published 2026-12-30 / 12-31), all 11.x-only: a residual of the `mergeRows` quadratic-compile fix, two more matcher-cache poisoning paths, and two memory-retention flaws (DFA cache eviction bypass, cache weight ignoring `optimizationLevel: 2` rows). Fix floor moves from 11.0.10 to 11.0.25. | [github/advisory-database](https://github.com/github/advisory-database), [npm registry](https://registry.npmjs.org/minimatch) |
| 2026-12-08 | OSS Security KB | advisory update | GHSA database lookup (sparse clone of github/advisory-database, 2025-2026 reviewed records) + npm registry metadata | 5 new advisories mapped (2026-10-30 to 2026-12-04): globparts amplification, `escape()` contract break, quadratic compile, cache memory exhaustion, `__proto__` cache poisoning. Four are 11.x-only regressions or need 11.x to fix; GHSA lists no fix on the 7.x to 10.x lines for two of them. Severity labels for CVE-2026-26996 and CVE-2026-27903 corrected to GHSA's current High. | [github/advisory-database](https://github.com/github/advisory-database), [npm registry](https://registry.npmjs.org/minimatch) |
| 2026-04-23 | OpenClaw recurring review | package gap review / new page | public-source curation (OSV.dev package query, GitHub Advisory Database records, upstream advisory pages / fix references, upstream changelog, GitHub releases API, npm registry metadata, npm downloads API) | Added a new KB page mapping 5 published ReDoS records; the public history clusters tightly around regex/backtracking hardening in glob, extglob, and GLOBSTAR processing. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

## Known Vulnerabilities

### October to December 2026 advisories (newest first)

Severity is the GitHub Advisory Database label; a CVSS 3.1 score is shown where the GHSA record carries a 3.1 vector (the others carry only a CVSS 4.0 vector). Affected ranges, given at the end of each description, are as listed in each GHSA record.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-69rp-mmxg-f33g / CVE-2026-162208 | Moderate — CVSS 3.1 5.9 | DFA cache eviction bypass: the bundled matching engine from `@isaacs/nonrecursive-glob-match` checks its transition-cache budget only when it creates a new state, so untrusted non-ASCII characters that lead to existing states are retained across calls without eviction. Reachable with fixed, trusted patterns and untrusted strings to match; the advisory reports about 90 MB retained from four patterns and 6,400 file names, and a fatal allocation error under a 64 MiB heap. CWE-770. Published 2026-12-31. Affected: >= 11.0.0, < 11.0.23 (also `@isaacs/nonrecursive-glob-match` >= 1.0.1, < 1.1.11). | 11.0.23 | [GHSA-69rp-mmxg-f33g](https://github.com/advisories/GHSA-69rp-mmxg-f33g) |
| GHSA-x3pc-7mcg-p4r2 / CVE-2026-162209 | Moderate — CVSS 3.1 5.9 | The cache weight added in 11.0.8 (the CVE-2026-140007 fix) ignores rows produced by the `optimizationLevel: 2` preprocessor: a 144-byte pattern with 14 `**/..` pairs weighs 289 but expands to 16,384 rows, retaining about 50 MB per cached entry. The advisory crashed a 256 MB-heap HTTP service with six small requests. CWE-400 / CWE-770. Published 2026-12-31. Affected: >= 11.0.8, < 11.0.14. | 11.0.14 | [GHSA-x3pc-7mcg-p4r2](https://github.com/advisories/GHSA-x3pc-7mcg-p4r2) |
| GHSA-2mvf-44v5-7m6v / CVE-2026-162249 | Low — CVSS 3.1 3.7 | Incomplete fix for the `__proto__` cache poisoning (GHSA-3924-r96c-gp9w): options passed through a `minimatch.defaults()` function have their `__proto__` key turned into a real prototype by `ext()`, and `optionsKey()`'s JSON key leaves out inherited options that the cached matcher still uses, so a later caller can get, for example, a case-insensitive matcher. Does not modify `Object.prototype`. CWE-1321. Published 2026-12-30. Affected: >= 11.0.6, < 11.0.11. | 11.0.11 | [GHSA-2mvf-44v5-7m6v](https://github.com/advisories/GHSA-2mvf-44v5-7m6v) |
| GHSA-49wm-jrhm-7jr8 / CVE-2026-162211 | Low — CVSS 3.1 3.7 | Cache poisoning through `optionsKey()` value coercion: `JSON.stringify` writes `null`, `NaN` and `±Infinity` all as `null`, so a call with `maxGlobstarRecursion` or `braceExpandMax` set to `Infinity` (for example `1e999` from attacker JSON) fills the cache entry a later call using `null` reads, changing its match result. CWE-1289. Published 2026-12-30. Affected: >= 11.0.3, < 11.0.12. | 11.0.12 | [GHSA-49wm-jrhm-7jr8](https://github.com/advisories/GHSA-49wm-jrhm-7jr8) |
| GHSA-p9q2-3w37-w9wr / CVE-2026-162207 | Moderate — CVSS 3.1 5.9 | Residual of the `mergeRows` quadratic-compile fix (GHSA-cf2h-pxjq-68xw): under default options `mergeRows()` recomputes the full key matrix inside its per-column loop. The advisory reports a single 6.5 KB pattern blocking the event loop for about 3.8 s on 11.0.23, and the pattern is too heavy to cache, so every repeat pays again. CWE-407. Published 2026-12-30. Affected: >= 11.0.0, < 11.0.25. | 11.0.25 | [GHSA-p9q2-3w37-w9wr](https://github.com/advisories/GHSA-p9q2-3w37-w9wr) |
| GHSA-3924-r96c-gp9w / CVE-2026-141514 | Low — CVSS 3.1 3.7 | A `__proto__` key in the `options` object poisons the module-global matcher cache: `optionsKey()` weights it like no options, while `copyOptions()` re-parents the copy onto the attacker's prototype. One caller can flip case-sensitivity of the cached matcher for every later caller using the same pattern. CWE-1321. Published 2026-12-04. Affected: >= 11.0.6, < 11.0.10. | 11.0.10 | [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w) |
| GHSA-cf2h-pxjq-68xw / CVE-2026-140008 | High (CVSS 4.0 vector only) | Regression in 11.0.0 `mergeRows()`: compile time is quadratic in the number of wildcard-only path parts, so one uncached long pattern (up to the 64 KB limit) can block the event loop for seconds. CWE-407. Published 2026-12-01. Affected: >= 11.0.0, < 11.0.7. | 11.0.7 | [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw) |
| GHSA-hqmv-qgp3-jx75 / CVE-2026-140007 | Moderate — CVSS 3.1 5.9 | The 256-entry module-level cache added in 11.0.3 is bounded by entry count only, and each compiled object can retain up to 100,000 expanded rows; a few small unique untrusted patterns passed to `minimatch()` can exhaust memory. CWE-400. Published 2026-12-01. Affected: >= 11.0.3, < 11.0.8. | 11.0.8 | [GHSA-hqmv-qgp3-jx75](https://github.com/advisories/GHSA-hqmv-qgp3-jx75) |
| GHSA-c859-jr93-m5j4 / CVE-2026-140006 | Moderate — CVSS 3.1 5.4 | `minimatch.escape()` output can match more or less than the literal input: for example a leading `!` or `#` is left unescaped, so `escape('!secret.txt')` becomes a negated pattern matching every other path. Callers that escape untrusted names before matching (allowlists, ignore lists) get the wrong result. CWE-116. Published 2026-12-01. Affected: >= 7.4.0, < 11.0.8. | 11.0.8 (GHSA lists no fix on the 7.x to 10.x lines) | [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) |
| GHSA-g3hv-75wg-m249 / CVE-2026-118764 | Moderate (CVSS 4.0 vector only) | Attacker-controlled pattern amplification in `firstPhasePreProcess()` when `optimizationLevel >= 2`: the `**/../` rewrite clones globparts entries inside a fixpoint loop, and the second phase then compares them pairwise (quadratic). DoS. Published 2026-10-30. Affected: >= 7.0.0, < 11.0.1. | 11.0.1 (GHSA lists no fix on the 7.x to 10.x lines) | [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) |

### Earlier advisories

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-hxm2-r34f-qmc5 / CVE-2016-10540 | High | Older releases were vulnerable to Regular Expression Denial of Service (ReDoS) via crafted glob-pattern handling. | 3.0.2 | [GitHub Advisory Database](https://github.com/advisories/GHSA-hxm2-r34f-qmc5), [OSV](https://osv.dev/vulnerability/GHSA-hxm2-r34f-qmc5) |
| GHSA-f8q6-p94x-37v3 / CVE-2022-3517 | High | Another ReDoS flaw was later disclosed for crafted minimatch patterns, showing the earlier regex hardening was not the end of the story. | 3.0.5 | [GitHub Advisory Database](https://github.com/advisories/GHSA-f8q6-p94x-37v3), [OSV](https://osv.dev/vulnerability/GHSA-f8q6-p94x-37v3) |
| GHSA-3ppc-4f35-3m26 / CVE-2026-26996 | High | Repeated wildcards combined with a non-matching literal could trigger catastrophic backtracking in generated matching logic. Public records show coordinated fixes across many maintained major lines. | 3.1.3; 4.2.4; 5.1.7; 6.2.1; 7.4.7; 8.0.5; 9.0.6; 10.2.1 | [GitHub repository advisory](https://github.com/isaacs/minimatch/security/advisories/GHSA-3ppc-4f35-3m26), [OSV](https://osv.dev/vulnerability/GHSA-3ppc-4f35-3m26) |
| GHSA-7r86-cg39-jmmj / CVE-2026-27903 | High | Multiple non-adjacent `GLOBSTAR` segments in `matchOne()` could lead to combinatorial backtracking and ReDoS. | 3.1.3; 4.2.5; 5.1.8; 6.2.2; 7.4.8; 8.0.6; 9.0.7; 10.2.3 | [GitHub repository advisory](https://github.com/isaacs/minimatch/security/advisories/GHSA-7r86-cg39-jmmj), [OSV](https://osv.dev/vulnerability/GHSA-7r86-cg39-jmmj) |
| GHSA-23c5-xmqv-rm74 / CVE-2026-27904 | High | Nested `*()` extglobs could still generate catastrophically backtracking regular expressions, extending the 2026 ReDoS fix train one patch release further on several major lines. | 3.1.4; 4.2.5; 5.1.8; 6.2.2; 7.4.8; 8.0.6; 9.0.7; 10.2.3 | [GitHub repository advisory](https://github.com/isaacs/minimatch/security/advisories/GHSA-23c5-xmqv-rm74), [OSV](https://osv.dev/vulnerability/GHSA-23c5-xmqv-rm74) |

## Security Posture Notes

- **Late-December 2026 batch:** five more records published 2026-12-30 / 12-31, all affecting 11.x only. Four are follow-ups to earlier 11.x fixes (the `mergeRows` fix, the `__proto__` cache fix, and the cache-weight limit) or to the bundled `@isaacs/nonrecursive-glob-match` engine. One, the DFA cache eviction bypass (CVE-2026-162208), is reachable with fixed, trusted patterns and only untrusted strings to match, which widens exposure beyond callers that accept untrusted patterns. 11.0.33 was `latest` on 2027-01-01, after more than twenty patch releases in December.
- **October to December 2026 (11.x line):** minimatch 11.0.0 shipped on 2026-10-27 and reached 11.0.11 by 2026-12-07. Five advisories followed. Three are regressions introduced in 11.x itself (quadratic `mergeRows`, the new matcher cache's memory growth, and `__proto__` cache-key poisoning), so the rewrite that shipped 11.0.0 added new attack surface while closing old ReDoS paths. The other two (globparts amplification, `escape()` contract break) reach back to 7.x, and the GHSA records list fixes only on 11.x.
- The history is no longer purely ReDoS: alongside algorithmic-complexity DoS, the 2026-12 records add an output-correctness flaw in `escape()` (CWE-116) and a prototype-pollution-style cache poisoning (CWE-1321).
- Before 2026-10, the public advisory history was unusually consistent: every published record was a ReDoS finding.
- The attack surface is pattern processing itself — public advisories repeatedly point to glob, extglob, and `GLOBSTAR` matching logic as the source of catastrophic or combinatorial backtracking.
- The upstream changelog's 3.x note "Added basic redos protection" is helpful context, but later public records show that the package still required more rounds of hardening after that initial mitigation.
- The 2026 advisory cluster required coordinated patch releases across many major lines, which suggests two things from public evidence alone: minimatch has a fragmented downstream version footprint, and maintainers considered the fixes important enough to backport broadly.
- The 2026 sequence also looks like an incomplete-fix chain from public records: `CVE-2026-26996` landed first, `CVE-2026-27903` followed with broader `GLOBSTAR` backtracking coverage, and `CVE-2026-27904` extended the fix train again for nested `*()` extglobs.
- This package's ecosystem blast radius is large because it is a foundational transitive dependency rather than a niche application library; the npm downloads snapshot gathered in this pass was about 108M per week.
- Public repository advisories and fix references are available for the newer issues, which is better disclosure posture than many small ecosystem utilities.
- npm registry metadata in this review showed `latest=10.2.5`, which is newer than the 10.x patched versions listed in the 2026 advisories and therefore clears the currently mapped public record for that major line.

## Recommendations for Developers

1. **Move to minimatch 11.0.25 or later** (11.0.33 was `latest` on 2027-01-01). That is the only line with fixes for all fifteen mapped advisories; 11.0.10 to 11.0.24 are affected by between one and five of the late-December records. If you consume 7.x to 10.x (directly or through glob), GHSA lists no in-line fix for CVE-2026-118764 or CVE-2026-140006.
2. **If you cannot leave an older line**, take at least `3.1.4`, `4.2.5`, `5.1.8`, `6.2.2`, `7.4.8`, `8.0.6`, `9.0.7` or `10.2.3` for the February 2026 ReDoS fixes. The 3.x to 6.x lines fall outside the affected ranges of the October to December 2026 records.
3. **Do not rely on `minimatch.escape()` below 11.0.8** to make untrusted file names safe to use as patterns.
4. **Avoid feeding untrusted user input into glob-pattern APIs**. The public record here is entirely about crafted-pattern complexity, so treat the pattern itself as a sensitive input surface.
5. **Prefer the newest maintained major line when possible**, not just the oldest patched point release, because the advisory history shows repeated follow-on hardening rather than a one-and-done fix.
6. **Audit transitive consumers**, not only direct dependencies, since minimatch often enters applications indirectly through build tools, packaging tools, and file-matching utilities.
7. **Keep dependency scanning enabled** for this package family because repeated ReDoS disclosures are a clear public trend rather than an isolated historical event.

## Dependencies of Note

- `minimatch` is often consumed transitively by build, packaging, and file-walking tooling, which raises its practical blast radius well above what a small utility library might suggest.
- Public evidence in this pass points to regex generation and match evaluation as the core sensitive surface, not to network-facing behavior or parser deserialization.

## Open Questions

- Has upstream published any broader guidance on safe use of complex or user-influenced glob patterns beyond the advisory text and fix commits?
- Which high-download downstream packages still pin pre-2026 patch lines in practice?
- Which other packages depend on `@isaacs/nonrecursive-glob-match` directly and need its 1.1.11 fix for CVE-2026-162208, separately from minimatch?
- Will upstream backport the CVE-2026-118764 and CVE-2026-140006 fixes to the `legacy-v7` / `legacy-v9` lines or to 10.x? glob 10.5.0 depends on `minimatch ^9.0.4` and glob 13.0.7 on `^10.2.2` (npm registry metadata, 2026-12-08), so those glob lines inherit the unfixed ranges.
- Would future public research show additional distinct pattern families beyond repeated wildcards, multiple `GLOBSTAR` segments, and nested `*()` extglobs?

## Related Pages

- [[npm/micromatch]]
- [[npm/glob-parent]]
- [[npm/braces]]
- [[npm/path-to-regexp]]
- [[npm/index]]

---
*Last updated: 2027-01-01 | Sources: 21 (5 GHSA records added 2027-01-01: GHSA-69rp-mmxg-f33g, GHSA-x3pc-7mcg-p4r2, GHSA-2mvf-44v5-7m6v, GHSA-49wm-jrhm-7jr8, GHSA-p9q2-3w37-w9wr; npm registry metadata 2027-01-01; 5 GHSA records added 2026-12-08: GHSA-3924-r96c-gp9w, GHSA-cf2h-pxjq-68xw, GHSA-hqmv-qgp3-jx75, GHSA-c859-jr93-m5j4, GHSA-g3hv-75wg-m249; npm registry metadata 2026-12-08; OSV.dev package query for npm/minimatch, 5 public GitHub Advisory Database / repository advisory records for the published GHSA/CVE set, upstream changelog, GitHub releases API, npm registry metadata, npm downloads API)*
