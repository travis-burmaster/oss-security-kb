# semver (npm)

**Registry:** npm
**Weekly Downloads:** ~631,089,471 (last week, fetched 2026-05-12; not refreshed 2026-12-16, api.npmjs.org blocked)
**Repository:** https://github.com/npm/node-semver
**Security Contact:** opensource-security@github.com / HackerOne GitHub program
**Disclosure Policy:** https://github.com/npm/node-semver/security/policy
**Current Status:** audit-ingested

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-16 | Claude Code nightly advisory review | package advisory refresh | public-source curation (GitHub Advisory Database record, npm registry metadata, CISA KEV catalog 2026.12.11) | Added GHSA-rfgr-cjwv-66j6 / CVE-2026-137201 (Moderate range-parsing ReDoS, published 2026-12-15, fixed 7.8.6 / 6.3.2 / 5.7.3). | [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6) |
| 2026-05-12 | OpenClaw agent-audit MVP | current `v7.8.0` parser / range-processing source review | hybrid metadata + source inspection + upstream tests + targeted pathological-input timing probes | No new escalation candidate found; confirmed current code uses normalized whitespace, bounded internal regexes, `MAX_LENGTH` / `MAX_SAFE_*` limits, regression coverage for the 2022 whitespace ReDoS class, and a passing upstream test/lint suite. | local source review of `npm/node-semver@efa4be6` |
| 2026-04-14 | OpenClaw recurring review | package advisory refresh | public-source curation (GitHub Advisory Database, OSV.dev, public CVE records, npm registry metadata, upstream release metadata) | Refreshed published advisory coverage, current package metadata, and public release/backport breadcrumbs for the 2022 ReDoS fixes across the 5.x / 6.x / 7.x lines. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

## Agent Audit MVP Source Review (2026-05-12)

**Disposition:** KB-only coverage / no maintainer escalation.

Reviewed upstream `npm/node-semver` at `v7.8.0` / commit `efa4be6096c1f9b77d9d27d6132f6220c43b4e31`, focusing on the parser-complexity and ReDoS history represented by `GHSA-c2qf-rxjj-qqgw` and `GHSA-x6fg-f45m-jf5q`.

Evidence from this pass:

- `SECURITY.md` now points vulnerability reports to `opensource-security@github.com` or the GitHub HackerOne program, and explicitly asks researchers not to use public issues / PRs for security reports.
- `classes/range.js` normalizes range whitespace up front with `range.trim().replace(/\s+/g, ' ')` before applying the historical range-normalization regexes.
- `classes/semver.js` rejects version strings longer than `MAX_LENGTH` (`256`) before matching version regexes.
- `internal/re.js` builds both exported regexes and safer internal regexes; internal consumers use `safeRe`, and `makeSafeRegex()` bounds formerly greedy `\s`, `\d`, and identifier-character repetitions.
- `test/integration/whitespace.js` includes a 500,000-character whitespace regression case for range parsing and a large-zero invalid-input case for the 2022-style ReDoS surface.
- `npm test` completed successfully on the cloned upstream repo, including test coverage and lint/template checks.
- A small local timing probe over long whitespace, long numeric, many-`||`, and caret-spacing cases did not surface an obvious incomplete-fix candidate; the slowest intentionally invalid 500k-zero comparator case threw after roughly 755ms locally, while the whitespace regression path completed in a few milliseconds.
- `npm audit --omit=dev` reported zero production dependency vulnerabilities for the package install used in this review.
- Independent comparison review reached the same disposition and noted one compatibility caveat: semver still exports legacy raw `re` / `src` regexes for userland compatibility, while internal parser paths use `safeRe`. That exported surface is not evidence that `new Range()` remains vulnerable, but downstream users should avoid applying raw exported regexes to untrusted large strings without their own input caps.

No upstream issue, PR, or private disclosure was opened because this pass did not produce a minimal failing repro or maintainer-verifiable security defect.

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-rfgr-cjwv-66j6 / CVE-2026-137201 | Moderate (CVSS 3.1 vector AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H; CWE-400, CWE-770) | ReDoS in range parsing: a crafted range with a long run of `v` or `=` characters takes quadratic time in comparator whitespace normalization. Affects `new Range()`, `validRange()`, `satisfies()`, `maxSatisfying()` and `minSatisfying()` on untrusted ranges; single-version parse / compare APIs are not affected. The advisory reports ~1.3 s at 32,000 characters and ~5 s at 64,000. Published 2026-12-15; fixed releases shipped 2026-11-02. | 7.8.6 / 6.3.2 / 5.7.3 | https://github.com/advisories/GHSA-rfgr-cjwv-66j6 |
| GHSA-c2qf-rxjj-qqgw / CVE-2022-25883 | High | Regular expression denial of service (ReDoS) in semver range processing; GitHub Advisory data maps the affected modern release lines to `>= 7.0.0, < 7.5.2`, `>= 6.0.0, < 6.3.1`, and `>= 2.0.0-alpha, < 5.7.2`. | 7.5.2 / 6.3.1 / 5.7.2 | https://github.com/advisories/GHSA-c2qf-rxjj-qqgw |
| GHSA-x6fg-f45m-jf5q / CVE-2015-8855 | High | Earlier ReDoS issue in semver's regex handling; public GHSA records mark versions `>= 1.0.4, < 4.3.2` as affected. | 4.3.2 | https://github.com/advisories/GHSA-x6fg-f45m-jf5q |

## Security Posture Notes

- Critical infrastructure package for dependency resolution and version gating across the JavaScript ecosystem.
- Current upstream disclosure posture is clearer than the earlier KB metadata suggested: GitHub-managed `SECURITY.md` directs vulnerability reports to `opensource-security@github.com` or the GitHub HackerOne program and discourages public security issues / PRs.
- The current `v7.8.0` source review found the ReDoS hardening concentrated in three places: early version-length rejection, whitespace normalization before range regex processing, and internally bounded `safeRe` regexes.
- Downstream compatibility caveat: semver still exports legacy raw regexes (`re` / `src`) for userland consumption; applications should prefer package APIs or apply explicit input caps before using those exported regexes on untrusted large strings.
- Public advisory history spans **at least two distinct parser-complexity failure modes** rather than one repeated bug: CVE-2015-8855 affected older releases before 4.3.2, while CVE-2022-25883 affected modern range parsing across the 5.x / 6.x / 7.x lines.
- The public remediation trail for the 2022 issue is unusually traceable: the GitHub Advisory references upstream PR `#564` and its fix commit, while GitHub release metadata for `v7.5.2`, `v6.3.1`, and `v5.7.2` all publicly note the same "better handling of whitespace" bug-fix theme tied to the backport set.
- That release trail matters operationally because it shows maintainers shipped the ReDoS hardening across three active lines rather than only on the newest major branch.
- Current npm metadata shows `semver` remains one of the highest-leverage parser dependencies in the ecosystem (`~632,658,124` downloads in the last week of this review pass; latest release `7.7.4`), so even parser-only denial-of-service issues have unusually broad downstream relevance.
- **2026-12-16:** a third parser-complexity advisory, CVE-2026-137201 (GHSA-rfgr-cjwv-66j6, Moderate), was published on 2026-12-15. Range strings themselves have no length cap (the 256-character `MAX_LENGTH` applies to individual versions), so a long run of `v` / `=` characters in a range drove quadratic regex work in comparator whitespace normalization. The fixes (PRs #918, #925, #927) replace that regex step with a scanner; exported regexes are unchanged. It was not on CISA KEV as of catalog 2026.12.11.
- This answers the 2026-05-12 open question: an incomplete-fix candidate did exist in range parsing, though the targeted whitespace / numeric / `||` probes in that pass did not hit it.
- npm dist-tags on 2026-12-16: `latest` 7.8.6, `latest-6` 6.3.2, `legacy` 5.7.3 (all published 2026-11-02). The 5.x and 6.x lines are still patched, which matters because many older tools bundle `semver@5` / `semver@6`.
- Upstream advises rejecting untrusted range strings above an application-appropriate length (256 characters is given as one option) and not truncating ranges.

## Dependencies of Note

- Commonly embedded in package managers, build tooling, and release automation.

## Open Questions

- Are there additional pathological range expressions not covered by the published 5.7.2 / 6.3.1 / 7.5.2 fixes? **Answered 2026-12-16:** yes, CVE-2026-137201 (`v` / `=` runs) fixed in 7.8.6 / 6.3.2 / 5.7.3. Broader fuzzing of the remaining range-normalization regexes remains useful.
- Can the targeted timing probe be promoted into a reusable parser-complexity harness for semver-like packages?
- Which package managers or build tools still bundle pre-fix semver versions across the 4.x, 5.x, 6.x, or early 7.x lines?
- Can we systematically catalog the highest-risk user-controlled semver parsing entry points across popular tooling?

## Related Pages

- [[npm/index]]
- [[npm/lodash]]
- [[npm/minimist]]

---
*Last updated: 2026-12-16 | Sources: 15 (GHSA-rfgr-cjwv-66j6 GitHub Advisory Database record, CISA KEV catalog 2026.12.11, GitHub Advisory Database / GHSA, OSV.dev, public CVE records, npm registry metadata, npm downloads API, upstream PR / fix-commit history, GitHub release metadata for v5.7.2 / v6.3.1 / v7.5.2, upstream `SECURITY.md`, current `v7.8.0` source at `efa4be6`, upstream test suite, local pathological-input timing probe, and `npm audit --omit=dev`)*
