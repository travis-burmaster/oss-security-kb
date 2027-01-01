# glob (npm)

**Registry:** npm
**Weekly Downloads:** ~355,376,006 (2026-05-06 to 2026-05-12; not refreshed 2027-01-01 because api.npmjs.org is blocked from the review environment)
**Current Version:** 15.0.21 (`latest`, published 2027-01-01); maintained dist-tags `v14-legacy` 14.0.9, `v13-legacy` 13.0.7, `legacy-v10` 10.5.0 (npm registry, 2027-01-01)
**Repository:** https://github.com/isaacs/node-glob
**Security Contact:** https://github.com/isaacs/node-glob/security
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2027-01-01 | OSS Security KB | advisory update | GHSA database lookup (sparse clone of github/advisory-database, current to 2027-01-01 03:40 UTC) + npm registry metadata | 4 new library advisories mapped (published 2026-12-30 / 12-31): an incomplete fix for the brace-root `ignore` bypass, a backslash-root `ignore` bypass on POSIX, an `includeChildMatches: false` ignore-pattern injection, and a `childrenIgnored()` bypass for literal path prefixes. Two have no fix on 14.x; 15.0.14 is now the first release clearing all mapped advisories. | [github/advisory-database](https://github.com/github/advisory-database), [npm registry](https://registry.npmjs.org/glob) |
| 2026-12-08 | OSS Security KB | advisory update | GHSA database lookup (sparse clone of github/advisory-database, 2025-2026 reviewed records) + npm registry metadata | 3 new library advisories mapped (2026-10-30 to 2026-12-04): AbortSignal cancellation bypass, ignore-pattern brace-expansion limit gap, and absolute `ignore` bypass when the root path contains braces. GHSA lists no 13.x fix for the two December records. | [github/advisory-database](https://github.com/github/advisory-database), [npm registry](https://registry.npmjs.org/glob) |
| 2026-05-13 | OpenClaw recurring review | public advisory review | OSV / GHSA / CVE / upstream security advisory and fix commits / npm registry and downloads metadata | 1 public package-scoped advisory for CLI command injection through `-c` / `--cmd` filename handling | https://osv.dev/list?ecosystem=npm&q=glob |

## Known Vulnerabilities

Severity is the GitHub Advisory Database label; a CVSS 3.1 score is shown where the record carries a 3.1 vector. Affected ranges are as listed in each GHSA record, and each 2026 library record cites an upstream isaacs/node-glob repository advisory.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-162268 / GHSA-w4g8-mp59-hhc3 | Low — CVSS 3.1 3.7 | `childrenIgnored()` bypass: `GlobWalker.#step()` checks it only on each step's input directory, never on literal path segments, `root`-anchored starts, `**/..` parents or `Processor.processPatterns()` subwalk targets. A custom `IgnoreLike` that excludes a subtree through `childrenIgnored()` is skipped by patterns such as `secret/*` or `/secret/*`, returning files inside the ignored directory; built-in string `ignore: 'secret/**'` still reads the ignored directories. CWE-863. Published 2026-12-31. Affected: >= 9.2.0, < 15.0.14. | 15.0.14 (GHSA lists no 14.x or earlier fix) | [GHSA-w4g8-mp59-hhc3](https://github.com/advisories/GHSA-w4g8-mp59-hhc3) |
| CVE-2026-162270 / GHSA-ph72-6qx5-m2gq | Moderate (CVSS 4.0 vector only) | With `includeChildMatches: false`, the internal ignore pattern is built from the matched directory name without escaping glob magic, so a directory named `a[b]` or `x{y,z}` leaks its children and hides siblings such as `ab` / `xy`, and `!(y)` hides almost all siblings. Matters when directory names are attacker-influenced (extracted archives, uploads). CWE-707. Published 2026-12-30. Affected: >= 10.4.0, < 15.0.5. | 15.0.5 (GHSA lists no 14.x or earlier fix) | [GHSA-ph72-6qx5-m2gq](https://github.com/advisories/GHSA-ph72-6qx5-m2gq) |
| CVE-2026-162274 / GHSA-c2rc-mfgr-7g6v | Moderate (CVSS 4.0 vector only) | Absolute `ignore` patterns are silently dropped on POSIX when the resolved `root` path contains a literal backslash: `src/ignore.ts` rewrites every `\` to `/` on all platforms before compiling the matcher, so it never matches the real path and excluded files are returned. CWE-20 / CWE-693. Published 2026-12-30. Affected: >= 14.0.0, < 14.0.9 and >= 15.0.0, < 15.0.3. | 14.0.9, 15.0.3 | [GHSA-c2rc-mfgr-7g6v](https://github.com/advisories/GHSA-c2rc-mfgr-7g6v) |
| CVE-2026-162277 / GHSA-hp5p-9wvv-f553 | Moderate (CVSS 4.0 vector only) | Incomplete fix for CVE-2026-144291: with `windowsPathsNoEscape` (or `allowWindowsEscape: false`) set, the escaped root writes braces as `[{]` / `[}]`, which the minimatch 11.0.5 bundled into glob's default entry point still brace-expands, so an absolute `ignore` is dropped when the root contains braces. CWE-20 / CWE-693. Published 2026-12-30. Affected: >= 14.0.6, < 14.0.8 and >= 15.0.0, < 15.0.1. | 14.0.8, 15.0.1 | [GHSA-hp5p-9wvv-f553](https://github.com/advisories/GHSA-hp5p-9wvv-f553) |
| CVE-2026-144291 / GHSA-c6wh-w8c3-cv3g | Moderate (CVSS 4.0 vector only) | Absolute `ignore` patterns are silently bypassed when the resolved `root` / `cwd` path contains braces: the path is pasted into a glob string and escaped with minimatch `escape()`, which leaves `{` `}` unescaped unless `magicalBraces` is set, so the root is brace-expanded on re-parse and the excluded file is returned. CWE-20 / CWE-693. Published 2026-12-04. Affected: all versions < 14.0.6. | 14.0.6 (GHSA lists no 13.x or earlier fix) | [GHSA-c6wh-w8c3-cv3g](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g) |
| CVE-2026-137196 / GHSA-qxr8-q827-836c | Moderate (CVSS 4.0 vector only) | `ignore` patterns are compiled without the `braceExpandMax: 10_000` limit glob applies to `pattern`, falling back to minimatch's 100,000 default with `optimizationLevel: 2`; the minimatch globparts amplification (CVE-2026-118764) payload that is rejected as a pattern burns far more CPU as an ignore pattern. CWE-400 / CWE-405 / CWE-770. Published 2026-12-01. Affected: >= 13.0.5, < 14.0.6. | 14.0.6 (GHSA lists no 13.x fix) | [GHSA-qxr8-q827-836c](https://github.com/advisories/GHSA-qxr8-q827-836c) |
| CVE-2026-118773 / GHSA-3g3m-2fjr-6pw4 | Moderate (CVSS 4.0 vector only) | AbortSignal cancellation bypass: abort branches in `src/walker.ts` call `cb()` without returning, so an aborted async walk rejects but keeps reading directories in the background; callers using `signal` / `AbortSignal.timeout()` to bound traversal cost still pay for it. Published 2026-10-30. Affected: >= 9.0.0, < 13.0.7 and >= 14.0.0, < 14.0.2. | 13.0.7, 14.0.2 | [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) |
| CVE-2025-64756 / GHSA-5j98-mcp5-4vw2 | High | The `glob` CLI `-c` / `--cmd` option executed a supplied command with `shell: true` and passed matched filenames as arguments, allowing shell metacharacters in malicious filenames to trigger command injection under the invoking user or CI account. | 10.5.0 / 11.1.0 | https://osv.dev/vulnerability/GHSA-5j98-mcp5-4vw2 |

## Security Posture Notes

- **Late-December 2026 batch:** four more library records (2026-12-30 / 12-31), three of them further ways an `ignore` list fails to exclude files (backslash roots on POSIX, an incomplete fix of the brace-root bypass, and custom `childrenIgnored()` checks skipped for literal prefixes) and one an ignore-pattern injection through directory names under `includeChildMatches: false`. Two reach back to 9.2.0 / 10.4.0 and are fixed only on 15.x, so `v14-legacy` 14.0.9, `v13-legacy` 13.0.7 and `legacy-v10` 10.5.0 all remain affected.
- The hp5p record also shows a build-pinning risk: glob's default entry point bundles the minimatch version in glob's own lockfile, so a minimatch fix does not reach `import 'glob'` until glob republishes.
- Until October 2026 the only public record was scoped to the CLI command-execution feature. The three October to December 2026 advisories affect the library API itself: traversal that ignores cancellation, and two ways an `ignore` list fails (DoS through unbounded brace expansion, and a silent bypass when the root path contains braces).
- The `ignore` bypass (CVE-2026-144291) traces back to minimatch `escape()` not escaping braces by default, which is closely related to the minimatch `escape()` contract flaw CVE-2026-140006. Code that uses glob `ignore` as a security boundary (for example to keep secrets out of a published bundle or upload) should not rely on it below 14.0.6.
- glob's minimatch dependency matters for exposure: 10.5.0 depends on `minimatch ^9.0.4`, 13.0.7 on `^10.2.2`, 14.0.9 on `^11.0.8`, 15.0.14 on `^11.0.26` and 15.0.21 on `^11.0.33` (npm registry metadata, 2027-01-01). 15.0.14 and later force a minimatch above the 11.0.25 floor that clears every minimatch advisory; with 14.x, check the lockfile resolves minimatch 11.0.25 or later.
- The risk is most relevant in automation or developer tooling that runs `glob -c` over attacker-controlled worktrees, archives, or generated filenames.
- `glob` has a very high npm transitive footprint, but this page avoids treating dependency presence alone as evidence of exploitability for the CLI-specific advisory.

## Recommendations for Developers

1. Upgrade to glob 15.0.14 or later (15.0.21 is `latest`). It is the first release fixing all eight mapped advisories. `v14-legacy` 14.0.9 still carries CVE-2026-162268 and CVE-2026-162270; GHSA lists no fix on 13.x or earlier for CVE-2026-144291, CVE-2026-137196 (13.0.5+), CVE-2026-162268 or CVE-2026-162270.
2. If you stay on 10.x for the CLI fix (10.5.0), note that four library advisories still apply: the AbortSignal bypass, the absolute-`ignore` bypass, the `childrenIgnored()` bypass and the `includeChildMatches` ignore injection.
3. Do not pass untrusted input as `ignore` patterns, and do not treat `ignore` (string or custom `IgnoreLike`) as a security control below 15.0.14, especially when the working root can contain `{`, `}` or `\`.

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
*Last updated: 2027-01-01 | Sources: 15 (4 GHSA records added 2027-01-01: GHSA-w4g8-mp59-hhc3, GHSA-ph72-6qx5-m2gq, GHSA-c2rc-mfgr-7g6v, GHSA-hp5p-9wvv-f553; npm registry metadata 2027-01-01; 3 GHSA records added 2026-12-08: GHSA-c6wh-w8c3-cv3g, GHSA-qxr8-q827-836c, GHSA-3g3m-2fjr-6pw4; npm registry metadata 2026-12-08; OSV package query + OSV vulnerability record; GitHub Advisory Database / upstream GitHub security advisory; public CVE/NVD record; upstream fix commits; npm registry metadata; npm downloads API; local proxy synthesis used only as drafting aid)*
