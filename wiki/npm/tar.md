# tar (npm)

**Registry:** npm
**Weekly Downloads:** ~65,379,500 (as of 2026-04-13; not refreshed 2026-12-04, npm downloads API returned no data)
**Repository:** https://github.com/isaacs/node-tar
**Security Contact:** none listed
**Disclosure Policy:** none listed
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-09 | nightly advisory review | GitHub-reviewed advisories published 2026-12-05 to 2026-12-08 | public-source curation (GitHub Advisory Database clone, npm registry metadata) | Added 3 High DoS advisories (CVE-2026-140229, CVE-2026-140118, CVE-2026-140119), all fixed only in 8.0.0. Page now maps 44 advisories. | [GHSA records](https://github.com/advisories?query=ecosystem%3Anpm+tar) |
| 2026-12-04 | nightly advisory review | GitHub-reviewed advisories published 2026-06 to 2026-12-04 | public-source curation (GitHub Advisory Database clone, npm registry metadata, upstream CHANGELOG.md) | Added 26 advisories (1 Critical, 21 High, 4 Moderate): 6 fixed in 7.5.16 to 7.5.21 and the 20-advisory batch of 2026-12-01 / 02, of which 18 are fixed only in 8.0.0 / 8.0.2. Page now maps 41 advisories. | [GHSA records](https://github.com/advisories?query=ecosystem%3Anpm+tar) |
| 2026-04-13 | OpenClaw recurring review | package advisory history | manual | Curated 15 published advisories spanning 2015-2026 using OSV, GitHub advisory pages, CVE aliases, npm registry metadata, public fix references, and repo-policy checks; tar was the clearest substantive gap from this pass compared with `ws` and `handlebars`. | https://osv.dev/list?ecosystem=npm&q=tar |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2015-8860 / GHSA-gfjr-3jmm-4g9v | High | Early `tar` releases allowed symlink-based arbitrary file overwrite during extraction, establishing the package's long-running archive-path trust-boundary risk. | 2.0.0 | https://github.com/advisories/GHSA-gfjr-3jmm-4g9v |
| CVE-2018-20834 / GHSA-j44m-qm6p-hp7m | High | Another arbitrary file overwrite issue showed that extraction-path protections were still incomplete across supported lines. | 2.2.2 / 4.4.2 | https://github.com/advisories/GHSA-j44m-qm6p-hp7m |
| CVE-2021-32804 / GHSA-3jfq-g458-7qm9 | High | Absolute-path sanitization bypass allowed crafted archives to create or overwrite files outside the intended destination. | 3.2.2 / 4.4.14 / 5.0.6 / 6.1.1 | https://github.com/advisories/GHSA-3jfq-g458-7qm9 |
| CVE-2021-32803 / GHSA-r628-mhmh-qjhw, CVE-2021-37701 / GHSA-9r2w-394v-53qc, CVE-2021-37712 / GHSA-qq89-hq3f-393p, CVE-2021-37713 / GHSA-5955-9wpr-37jh | High | The 2021 advisory cluster documented repeated symlink-protection, directory-cache-poisoning, and Windows path-sanitization bypasses, with multiple follow-on fixes across 3.x-6.x branches. | 3.2.3 / 4.4.15-4.4.18 / 5.0.7-5.0.10 / 6.1.2-6.1.9 | https://github.com/advisories/GHSA-r628-mhmh-qjhw |
| CVE-2024-28863 / GHSA-f5x3-32g6-xq36 | Moderate | Denial of service while parsing a crafted tar file because folder-count validation was missing. | 6.2.1 | https://github.com/advisories/GHSA-f5x3-32g6-xq36 |
| CVE-2025-64118 / GHSA-29xp-372q-xqph | Moderate | A race condition could expose uninitialized memory during archive handling in the 7.x line. | 7.5.2 | https://github.com/advisories/GHSA-29xp-372q-xqph |
| CVE-2026-23745 / GHSA-8qq5-rm4j-mr97, CVE-2026-23950 / GHSA-r6q2-hw4h-h46w, CVE-2026-24842 / GHSA-34x7-hfp2-rc4v, CVE-2026-26960 / GHSA-83g3-92jg-28cx, CVE-2026-29786 / GHSA-qffp-2rhf-9h96, CVE-2026-31802 / GHSA-9ppj-qmqm-q256 | High | The 2026 `7.5.x` chain added more bypasses around symlink / hardlink traversal, symlink poisoning, drive-relative linkpaths, symlink-chain escapes, and macOS APFS Unicode-collision edge cases, showing another fix-then-bypass cycle in extraction safety logic. | 7.5.3 / 7.5.4 / 7.5.7 / 7.5.8 / 7.5.10 / 7.5.11 | https://github.com/advisories/GHSA-8qq5-rm4j-mr97 |
| CVE-2026-53655 / GHSA-vmf3-w455-68vh | Moderate | PAX `size` override was applied to intermediary GNU long-name / long-link headers, so node-tar read a different set of entries than other tar implementations (file smuggling). | 7.5.16 | [GHSA](https://github.com/advisories/GHSA-vmf3-w455-68vh) |
| CVE-2026-59873 / GHSA-23hp-3jrh-7fpw | Critical | Decompression and parsing had no input limit, so a small compressed archive could exhaust memory (CVSS 3.1 7.5, A:H; GitHub rates it Critical). | 7.5.19 | [GHSA](https://github.com/advisories/GHSA-23hp-3jrh-7fpw) |
| CVE-2026-59874 / GHSA-8x88-c5mf-7j5w | High | A negative entry size caused an infinite loop in archive `replace`. | 7.5.18 | [GHSA](https://github.com/advisories/GHSA-8x88-c5mf-7j5w) |
| CVE-2026-59875 / GHSA-gvwx-54wh-qm9j | Moderate | A NUL byte in PAX `path` / `linkpath` records raised an uncaught exception that crashed the process. | 7.5.17 | [GHSA](https://github.com/advisories/GHSA-gvwx-54wh-qm9j) |
| CVE-2026-59871 / GHSA-w8wr-v893-vjvp | Moderate | A numeric PAX `path` value caused a type confusion that crashed the process. | 7.5.18 | [GHSA](https://github.com/advisories/GHSA-w8wr-v893-vjvp) |
| CVE-2026-73566 / GHSA-r292-9mhp-454m | High | Unbounded recursion in `mapHas` / `filesFilter` let a crafted long-path entry overflow the stack when `tar.t()` or `tar.x()` was called with a member-selection list; the `RangeError` cannot be caught on async consumers. | 7.5.21 | [GHSA](https://github.com/advisories/GHSA-r292-9mhp-454m) |
| CVE-2026-140250 / GHSA-3wwj-8j6r-q339 | High | Chained in-archive symlinks let `tar.x()` create links that resolve outside the extraction directory (regression since 7.5.5). | 8.0.0 (affects 7.5.5 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-3wwj-8j6r-q339) |
| CVE-2026-140249 / GHSA-4pf9-5fpx-xmr6 | High | A symlink target escapes the extraction directory through an in-archive symlink chain. | 8.0.0 (affects 7.5.5 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-4pf9-5fpx-xmr6) |
| CVE-2026-140248 / GHSA-6wwr-g865-f46r | High | A nested symlink target can escape the extraction root. | 8.0.0 (affects 7.5.22 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-6wwr-g865-f46r) |
| CVE-2026-140247 / GHSA-gvrf-jx37-rjv5 | High | The symlink `linkpath` escape check is lexical, so `..` after an in-archive symlink creates symlinks outside the extraction directory. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-gvrf-jx37-rjv5) |
| CVE-2026-140246 / GHSA-hqgx-p3r3-2cfg | High | On non-Windows hosts, a backslash separator differential lets SymbolicLink extraction escape the extraction directory. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-hqgx-p3r3-2cfg) |
| CVE-2026-140245 / GHSA-jmj2-9c5q-vw73 | High | Symlink `linkpath` containment is bypassed by entry paths ending in `/.`. | 8.0.0 (affects 7.5.5 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-jmj2-9c5q-vw73) |
| CVE-2026-140244 / GHSA-mhqm-9wj8-w7r4 | High | Nested symlink plus `..` bypasses the lexical `linkpath` containment check. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-mhqm-9wj8-w7r4) |
| CVE-2026-140238 / GHSA-mpg7-vg3p-wc3m | High | Newline injection in PAX extended-header records forges entry attributes; the advisory describes a path overwrite leading to npm `postinstall` code execution on Windows. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-mpg7-vg3p-wc3m) |
| CVE-2026-140239 / GHSA-ffhw-4r4q-5cwv | High | A global PAX extended header injects an attacker-controlled `linkpath` into `tar.Parser` entries, bypassing strict-mode validation. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-ffhw-4r4q-5cwv) |
| CVE-2026-140235 / GHSA-rgjp-p5j7-w36x | High | PAX extended headers are split on newlines instead of by record length, which drops records and allows forged fields. | 8.0.0 (affects 7.5.0 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-rgjp-p5j7-w36x) |
| CVE-2026-140236 / GHSA-qv2w-fc3h-pm27 | High | PAX `size` is still applied to GNU / PAX meta entries through `ReadEntry`, a framing differential from other tar readers. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-qv2w-fc3h-pm27) |
| CVE-2026-140237 / GHSA-p96f-8xj2-g85p | Moderate | `ReadEntry` re-applies a pending PAX size, allowing metadata-body file smuggling. | 8.0.0 (affects 7.0.0 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-p96f-8xj2-g85p) |
| CVE-2026-140234 / GHSA-wpwg-r92p-fjjh | High | Incomplete NUL-byte truncation in ustar, GNU and PAX names causes name differentials and crashes async consumers. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-wpwg-r92p-fjjh) |
| CVE-2026-140242 / GHSA-ph3c-p786-j4rp | High | A non-finite PAX size (`Infinity`) bypasses validation, dropping entries on extraction and throwing an uncaught exception when re-packing. | 7.5.24 (affects 7.0.0 to 7.5.23) | [GHSA](https://github.com/advisories/GHSA-ph3c-p786-j4rp) |
| CVE-2026-140230 / GHSA-xm6h-2993-3ch9 | High | `PathReservations.getDirs()` amplifies memory quadratically with symlink `linkpath` depth, ending in an out-of-memory process kill. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-xm6h-2993-3ch9) |
| CVE-2026-140240 / GHSA-7c32-79xj-j3jp | High | A small archive exhausts memory or CPU through path-reservation bookkeeping. | 8.0.2 | [GHSA](https://github.com/advisories/GHSA-7c32-79xj-j3jp) |
| CVE-2026-140231 / GHSA-9hmx-4f52-v64x | High | Decompressed data within the ratio limit is buffered without backpressure, and zero-size entries queue without bound (memory exhaustion). | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-9hmx-4f52-v64x) |
| CVE-2026-140251 / GHSA-98v3-7xjr-fg83 | High | Async extraction deadlocks permanently when an entry's `linkpath` is a hierarchical relative of its own path. | 8.0.0 (affects 7.5.22 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-98v3-7xjr-fg83) |
| CVE-2026-140252 / GHSA-25mm-r35j-6hgm | High | `UnpackSync` never finishes sync-stream extraction after any failing entry (PEND / UNPEND imbalance). | 8.0.0 (affects 7.5.22 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-25mm-r35j-6hgm) |
| CVE-2026-140241 / GHSA-72fp-85cc-g945 | High | A 4-byte zstd magic header crashes the process with an uncaught exception when the Node.js runtime lacks native zstd. | 8.0.0 (affects 7.5.22 to 7.5.24) | [GHSA](https://github.com/advisories/GHSA-72fp-85cc-g945) |
| CVE-2026-140229 / GHSA-9239-v992-p74f | High | The `maxDecompressionRatio` guard added for CVE-2026-59873 runs only after node zlib has already inflated each written chunk, so a 65,608-byte archive passed to `tar.t()` / `tar.x()` exhausts memory at default settings (CVSS 4.0, VA:H). Published 2026-12-05. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-9239-v992-p74f) |
| CVE-2026-140118 / GHSA-343g-5v7x-x325 | High | Async extraction runs the quadratic `PathReservations.getDirs()` over an uncapped `linkpath` delivered in a GNU long-linkpath (`K`) entry; the advisory reports a ~42 KB archive triggering an uncatchable heap out-of-memory abort. Published 2026-12-07. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-343g-5v7x-x325) |
| CVE-2026-140119 / GHSA-5qxq-cgm8-6j7r | High | The `maxDepth` cap from the CVE-2024-28863 fix applies to `entry.path` but not to a symlink or hardlink `linkpath`, so a deep link target reaches the same quadratic `getDirs` heap exhaustion in the default async extractor. Published 2026-12-07. | 8.0.0 | [GHSA](https://github.com/advisories/GHSA-5qxq-cgm8-6j7r) |

*Full CVE history: https://osv.dev/list?ecosystem=npm&q=tar*

## Security Posture Notes

- Public advisory history for `tar` is dominated by **archive extraction trust-boundary bugs**: symlink following, hardlink traversal, directory cache poisoning, absolute-path handling, Windows drive-relative behavior, and newer filesystem edge cases such as APFS Unicode normalization.
- The package shows a clear **fix-then-bypass pattern** in two major eras: the dense 2021 chain across older branches and the 2025-2026 `7.5.x` chain. That makes intermediate patch levels materially risky, not just obviously ancient versions.
- `tar` remains a very high-blast-radius dependency at roughly **65.4 million weekly npm downloads** in this review pass, so even locally triggered extraction bugs can cascade widely through developer tooling and CI pipelines.
- Public metadata in this pass did **not** show a repository-root `SECURITY.md`, so the package looks less explicit about disclosure process than some modern peers even though fixes are clearly being shipped.
- **2026-12 batch (no 7.x fix for most):** GitHub published 20 node-tar advisories on 2026-12-01 and 2026-12-02 (19 High, 1 Moderate). Their GHSA records give 8.0.0 (released 2026-11-28) as the first fixed version for 18 of them and 8.0.2 for one; only CVE-2026-140242 is fixed on the 7.x line (7.5.24, 2026-11-26). The latest 7.x release, 7.5.24, therefore remains affected by 19 of the 20. Most are extraction containment bypasses (symlink chains, lexical `..` checks, backslash separators, entry paths ending in `/.`), PAX / GNU header parsing differentials that allow entry smuggling or attribute forgery, and memory / CPU exhaustion or crash bugs.
- **8.0 is a breaking release.** node-tar's CHANGELOG says 8.0 is "a new API": it drops Node.js below 22, removes callbacks and Node.js streams, removes the `sync` option, and changes `Parser`, `Pack` and `Unpack`. Consumers on 7.x (including tools that pull tar transitively) cannot pick up these fixes with a lockfile refresh; the dependent package has to migrate. The latest npm version on 2026-12-04 is 8.1.2; `v3-legacy`, `v4-legacy` and `v5-legacy` dist-tags still exist.
- **2026-12-05 / 12-07 follow-ups:** three more High advisories, all memory-exhaustion DoS and all fixed only in 8.0.0, extend the 7.x gap to 22 unfixed advisories in 7.5.24 (still the latest 7.x release on 2026-12-09). CVE-2026-140229 shows the decompression-ratio guard from CVE-2026-59873 was incomplete; CVE-2026-140118 and CVE-2026-140119 are two reports of the same `getDirs` / `linkpath` depth gap and overlap with CVE-2026-140230. The latest npm version on 2026-12-09 is 8.1.5 (2026-12-07).
- **Mid-2026 fixes:** six advisories published 2026-06-15 to 2026-07-24 (one rated Critical, CVE-2026-59873 unbounded decompression input) were fixed in 7.5.16 to 7.5.21. None of the tar advisories is in CISA KEV (catalog 2026.12.08).
- Compared with other candidates reviewed in the same pass (`ws`, `handlebars`), `tar` was the cleanest page-addition target because the public package-level advisory trail is dense, well-linked, and strongly versioned through OSV / GHSA data.

## Dependencies of Note

- `tar` often lands transitively through Node.js packaging and build tooling, so SBOM and lockfile checks matter more than direct dependency declarations alone.
- Archive extraction paths interacting with symlinks, hardlinks, platform-specific path rules, or untrusted CI artifacts deserve extra scrutiny in downstream consumers.
- Windows and macOS-specific filesystem semantics are part of the real attack surface here, not just Unix path normalization.

## Open Questions

- Is there a public maintainer writeup that explains the supported-branch security backport policy for the newer `7.x` series as clearly as the advisory pages explain individual fixes?
- Do the GHSA records for CVE-2026-140118, CVE-2026-140119 and CVE-2026-140230 describe one root cause fixed by one commit? The records do not cross-reference each other.
- Will node-tar backport the 2026-12 fixes to 7.x, or is 7.5.24 the last 7.x release? No statement found in the CHANGELOG or GHSA records.
- Which high-volume dependents (for example npm CLI and build tooling) have moved to tar 8.x, given the breaking API change?
- Are there public independent audits of `tar`'s extraction model, or is the current record still mostly advisory-by-advisory hardening?

## Related Pages

- [[npm/index]]
- [[npm/path-to-regexp]]
- [[npm/express]]

---
*Last updated: 2026-12-09 | Sources: 8 (GitHub Advisory Database records via github/advisory-database clone, npm registry metadata, upstream CHANGELOG.md, OSV package query, GitHub Security Advisories, CVE / NVD aliases surfaced through OSV, npm registry metadata, npm downloads API, public fix references / repo security-policy check)*
*Auditor contact: [@travis-burmaster](https://github.com/travis-burmaster)*
