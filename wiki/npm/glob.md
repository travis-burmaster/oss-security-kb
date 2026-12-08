# glob (npm)

**Registry:** npm
**Weekly Downloads:** ~355,376,006 (2026-05-06 to 2026-05-12; not refreshed 2026-12-08 because api.npmjs.org is blocked from the review environment)
**Current Version:** 15.0.2 (`latest`, published 2026-12-06); maintained dist-tags `v14-legacy` 14.0.8, `v13-legacy` 13.0.7, `legacy-v10` 10.5.0 (npm registry, 2026-12-08)
**Repository:** https://github.com/isaacs/node-glob
**Security Contact:** https://github.com/isaacs/node-glob/security
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-08 | OSS Security KB | advisory update | GHSA database lookup (sparse clone of github/advisory-database, 2025-2026 reviewed records) + npm registry metadata | 3 new library advisories mapped (2026-10-30 to 2026-12-04): AbortSignal cancellation bypass, ignore-pattern brace-expansion limit gap, and absolute `ignore` bypass when the root path contains braces. GHSA lists no 13.x fix for the two December records. | [github/advisory-database](https://github.com/github/advisory-database), [npm registry](https://registry.npmjs.org/glob) |
| 2026-05-13 | OpenClaw recurring review | public advisory review | OSV / GHSA / CVE / upstream security advisory and fix commits / npm registry and downloads metadata | 1 public package-scoped advisory for CLI command injection through `-c` / `--cmd` filename handling | https://osv.dev/list?ecosystem=npm&q=glob |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-144291 / GHSA-c6wh-w8c3-cv3g | Moderate (CVSS 4.0 vector only) | Absolute `ignore` patterns are silently bypassed when the resolved `root` / `cwd` path contains braces: the path is pasted into a glob string and escaped with minimatch `escape()`, which leaves `{` `}` unescaped unless `magicalBraces` is set, so the root is brace-expanded on re-parse and the excluded file is returned. CWE-20 / CWE-693. Published 2026-12-04. Affected: all versions < 14.0.6. | 14.0.6 (GHSA lists no 13.x or earlier fix) | [GHSA-c6wh-w8c3-cv3g](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g) |
| CVE-2026-137196 / GHSA-qxr8-q827-836c | Moderate (CVSS 4.0 vector only) | `ignore` patterns are compiled without the `braceExpandMax: 10_000` limit glob applies to `pattern`, falling back to minimatch's 100,000 default with `optimizationLevel: 2`; the minimatch globparts amplification (CVE-2026-118764) payload that is rejected as a pattern burns far more CPU as an ignore pattern. CWE-400 / CWE-405 / CWE-770. Published 2026-12-01. Affected: >= 13.0.5, < 14.0.6. | 14.0.6 (GHSA lists no 13.x fix) | [GHSA-qxr8-q827-836c](https://github.com/advisories/GHSA-qxr8-q827-836c) |
| CVE-2026-118773 / GHSA-3g3m-2fjr-6pw4 | Moderate (CVSS 4.0 vector only) | AbortSignal cancellation bypass: abort branches in `src/walker.ts` call `cb()` without returning, so an aborted async walk rejects but keeps reading directories in the background; callers using `signal` / `AbortSignal.timeout()` to bound traversal cost still pay for it. Published 2026-10-30. Affected: >= 9.0.0, < 13.0.7 and >= 14.0.0, < 14.0.2. | 13.0.7, 14.0.2 | [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) |
| CVE-2025-64756 / GHSA-5j98-mcp5-4vw2 | High | The `glob` CLI `-c` / `--cmd` option executed a supplied command with `shell: true` and passed matched filenames as arguments, allowing shell metacharacters in malicious filenames to trigger command injection under the invoking user or CI account. | 10.5.0 / 11.1.0 | https://osv.dev/vulnerability/GHSA-5j98-mcp5-4vw2 |

## Security Posture Notes

- Until October 2026 the only public record was scoped to the CLI command-execution feature. The three October to December 2026 advisories affect the library API itself: traversal that ignores cancellation, and two ways an `ignore` list fails (DoS through unbounded brace expansion, and a silent bypass when the root path contains braces).
- The `ignore` bypass (CVE-2026-144291) traces back to minimatch `escape()` not escaping braces by default, which is closely related to the minimatch `escape()` contract flaw CVE-2026-140006. Code that uses glob `ignore` as a security boundary (for example to keep secrets out of a published bundle or upload) should not rely on it below 14.0.6.
- glob's minimatch dependency matters for exposure: 10.5.0 depends on `minimatch ^9.0.4`, 13.0.7 on `^10.2.2`, 14.0.8 on `^11.0.8`, and 15.0.2 on `^11.0.10` (npm registry metadata). Only 15.x forces a minimatch with every mapped fix; with 14.x, check the lockfile resolves minimatch 11.0.10 or later.
- The risk is most relevant in automation or developer tooling that runs `glob -c` over attacker-controlled worktrees, archives, or generated filenames.
- `glob` has a very high npm transitive footprint, but this page avoids treating dependency presence alone as evidence of exploitability for the CLI-specific advisory.

## Recommendations for Developers

1. Upgrade to glob 15.0.2 (`latest`) or 14.0.8 (`v14-legacy`). 14.0.6 is the first release fixing all mapped library advisories; GHSA lists no fix on 13.x or earlier for CVE-2026-144291 and CVE-2026-137196.
2. If you stay on 10.x for the CLI fix (10.5.0), note that the AbortSignal bypass and the absolute-`ignore` bypass both still apply.
3. Do not pass untrusted input as `ignore` patterns, and do not treat `ignore` as a security control when the working root can contain `{` or `}`.

## Dependencies of Note

- Shell invocation semantics and filename trust are the key boundary for the published advisory.
- Related globbing packages such as `minimatch`, `glob-parent`, and `brace-expansion` have separate pages because their public advisory histories are package-scoped to those libraries.

## Open Questions

- Will upstream backport CVE-2026-144291 / CVE-2026-137196 fixes to `v13-legacy` (13.0.7, published 2026-11-06, before the 14.0.6 fix on 2026-11-12)?
- Should future KB guidance distinguish packages whose advisories apply only to optional CLI surfaces from packages whose library API is directly affected?

## Related Pages

- [[npm/minimatch]]
- [[npm/glob-parent]]
- [[npm/brace-expansion]]
- [[npm/index]]

---
*Last updated: 2026-12-08 | Sources: 10 (3 GHSA records added 2026-12-08: GHSA-c6wh-w8c3-cv3g, GHSA-qxr8-q827-836c, GHSA-3g3m-2fjr-6pw4; npm registry metadata 2026-12-08; OSV package query + OSV vulnerability record; GitHub Advisory Database / upstream GitHub security advisory; public CVE/NVD record; upstream fix commits; npm registry metadata; npm downloads API; local proxy synthesis used only as drafting aid)*
