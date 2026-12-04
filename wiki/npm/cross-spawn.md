# cross-spawn (npm)

**Registry:** npm
**Weekly Downloads:** ~173,814,017 (last week, fetched 2026-04-18; not refreshed 2026-12-04, npm downloads API returned no data)
**Repository:** https://github.com/moxystudio/node-cross-spawn
**Security Contact:** none listed
**Disclosure Policy:** GitHub Security Advisories / repository issues and PRs
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-04 | nightly advisory review | GitHub-reviewed advisories published 2026-12-01 to 2026-12-04 | public-source curation (GitHub Advisory Database clone, npm registry metadata, upstream CHANGELOG.md) | Added 2 Windows-only advisories (1 Critical command injection, 1 High argument injection), both fixed in 7.1.0 / 6.0.7 (2026-11-28). Page now maps 3 advisories. | [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) |
| 2026-04-17 | OpenClaw recurring review | package advisory curation | public-source curation (GitHub Advisory Database, OSV.dev, public CVE aliases, upstream changelog / fix commits, npm registry metadata, npm downloads API) | 1 published package advisory mapped; fix lineage shows an initial regex-backtracking hardening release followed immediately by a corrective patch release | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2024-21538 / GHSA-3xgq-45jj-v275 | High | Improper input sanitization in the package's escaping / regular-expression handling allowed crafted very large strings to trigger catastrophic backtracking, driving CPU usage high enough to hang or crash the process. | 6.0.6 / 7.0.5 | [GitHub Advisory Database](https://github.com/advisories/GHSA-3xgq-45jj-v275), [OSV](https://osv.dev/vulnerability/GHSA-3xgq-45jj-v275) |
| CVE-2026-137199 / GHSA-ghv9-86vm-4v8m | Critical (CVSS 4.0, AV:N/AC:H/AT:P) | Windows only. cross-spawn runs batch files (`.bat`, `.cmd`) through `cmd.exe` but only accounted for the batch file re-parsing its arguments when it was an npm cmd-shim in `node_modules/.bin`. For any other batch file (for example `npm.cmd`, global package shims, user scripts) a crafted argument could break out of its quotes and run arbitrary commands. Batch-file detection could also be bypassed with trailing dots or spaces in the command name. | 7.1.0 / 6.0.7 | [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), [6.0.7 release](https://github.com/moxystudio/node-cross-spawn/releases/tag/v6.0.7) |
| CVE-2026-137198 / GHSA-m6qr-m48x-3xhh | High (CVSS 4.0, AV:N/AC:H/AT:P) | Windows only. The regex change that fixed CVE-2024-21538 stopped doubling backslash runs before a double quote correctly (7.0.4 not at all; 7.0.5, 7.0.6 and 6.0.6 by one), so an argument with two or more backslashes before a quote or at its end could split into extra arguments or swallow the next ones (argument injection). | 7.1.0 / 6.0.7 (affects 7.0.4 to 7.0.6 and 6.0.6) | [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) |

## Security Posture Notes

- `cross-spawn` is a very high-fan-in transitive dependency because it underpins process-spawning behavior across a large amount of build tooling and CLI infrastructure.
- Public advisory data now shows **three package-level records**: the 2024 ReDoS (`CVE-2024-21538`) and two Windows `cmd.exe` escaping flaws published 2026-12-01 and 2026-12-04 (`CVE-2026-137199` Critical, `CVE-2026-137198` High). Both 2026 issues affect only Windows hosts, and the second is a regression introduced by the 2024 ReDoS fix in 7.0.4 / 7.0.5 / 6.0.6.
- Per GHSA-ghv9-86vm-4v8m, the 7.1.0 / 6.0.7 fix quotes batch-file arguments the way Rust does after BatBadBut (CVE-2024-24576), neutralizes `%`, runs `cmd.exe` with `/e:on /v:off`, strips trailing dots and spaces before detecting batch files, and handles line breaks, which `cmd.exe` cannot escape.
- Upstream released 8.0.0 on 2026-11-29: an ES-module rewrite that requires Node.js 22.13 or later and throws a `TypeError` on Windows for commands that cannot be run safely through `cmd.exe`. The CHANGELOG says Node.js 8 to 22.12 can keep using cross-spawn 7. npm dist-tags on 2026-12-04: `latest` 8.0.0, `7x` 7.1.2, `6x` 6.0.10. No cross-spawn CVE is in CISA KEV (catalog 2026.11.30).
- The public fix trail is unusually readable: upstream changelog and commit metadata show `7.0.4` first **disabled regexp backtracking**, then `7.0.5` **fixed an escaping bug introduced by that backtracking change**, which is why `7.0.5` is the first safe 7.x version reflected in OSV / GHSA metadata.
- OSV maps two safe branches: older releases are fixed in `6.0.6`, while the 7.x line is fixed in `7.0.5`; current npm metadata shows the latest version is `7.0.6`.
- Because the package is usually transitive, real-world remediation often requires lockfile refreshes rather than only top-level `package.json` changes.

## Recommendations for Developers

1. **Run at least `7.1.0`** on the 7.x line or **`6.0.7`** on the 6.x line (earlier releases are affected by the 2026 Windows advisories), or move to 8.x on Node.js 22.13+.
2. **Refresh lockfiles and CI caches**, not just top-level dependency constraints, because `cross-spawn` is often pulled in indirectly.
3. **Treat build / CLI dependencies as production-relevant** when they process attacker-influenced input in hosted CI, developer portals, or multi-tenant automation systems.

## Dependencies of Note

- Commonly appears transitively in CLI and build-tool chains rather than as a consciously chosen direct dependency.
- The package's security relevance is amplified by ecosystem reach rather than by a long public vulnerability list.

## Open Questions

- Are there public downstream advisories or major release notes from popular dependents that explicitly called out the `cross-spawn` fix during lockfile refreshes?
- How many Windows-hosted tools pass untrusted arguments to batch files (for example `npm.cmd`) through cross-spawn, which is the precondition for CVE-2026-137199?
- Did upstream publish any deeper maintainer writeup beyond the advisory references and changelog breadcrumbs that would better explain exploit preconditions?

## Related Pages

- [[npm/minimist]]
- [[npm/semver]]
- [[npm/debug]]
- [[npm/index]]

---
*Last updated: 2026-12-04 | Sources: 8 (GitHub Advisory Database records via github/advisory-database clone for GHSA-ghv9-86vm-4v8m and GHSA-m6qr-m48x-3xhh, upstream CHANGELOG.md 8.0.0, GitHub Advisory Database JSON / GHSA page, OSV.dev package query, public CVE alias, upstream CHANGELOG.md, upstream fix commit metadata, npm registry metadata, npm downloads API)*
