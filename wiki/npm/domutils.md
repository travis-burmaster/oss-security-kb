# domutils (npm)

**Registry:** npm
**Weekly Downloads:** unknown (as of 2026-12-25; api.npmjs.org is blocked from the review environment)
**Repository:** https://github.com/fb55/domutils
**Security Contact:** none listed (advisories are published as GitHub repository advisories on fb55/domutils)
**Disclosure Policy:** none listed
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-25 | Claude Code nightly advisory review | package advisory mapping | public-source curation (GitHub Advisory Database sparse clone, CISA KEV, npm registry metadata) | Mapped six GitHub-reviewed records published 2026-12-22, all fixed in 4.1.0. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

*No public proactive audits on record.*

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-145165 / GHSA-42h4-gpjh-8xhf | High | `removeSubsets()` ran in time quadratic in the number of nodes times their depth. css-select calls it whenever a query gets an array of roots (for example cheerio's `.find()`); GHSA reports 15 seconds for a 50 KB document on 4.0.2. Affects 1.3.0 through 4.0.2. CWE-407. | 4.1.0 | [GHSA](https://github.com/fb55/domutils/security/advisories/GHSA-42h4-gpjh-8xhf) (published 2026-12-22) |
| CVE-2026-145164 / GHSA-67qx-9g9r-35qr | High | `getFeed()` (also reached through htmlparser2's `parseFeed()`) collected nested `item` / `entry` elements and their media at every level, so N nested items around M media elements produce N × M media objects; a 74 KB feed yields 4,000,000 objects on 4.0.2. Affects 2.8.0 through 4.0.2. CWE-770. | 4.1.0 | [GHSA](https://github.com/fb55/domutils/security/advisories/GHSA-67qx-9g9r-35qr) (published 2026-12-22) |
| CVE-2026-145166 / GHSA-5pwf-qwq7-cwxj | Moderate | `findOne()`, `existsOne()` and `getElementById()` recursed once per nesting level, so about 20,000 nested tags (60 KB) overflow the call stack and throw `RangeError`. Affects 1.0.0 through 4.0.2. CWE-674. | 4.1.0 | [GHSA](https://github.com/fb55/domutils/security/advisories/GHSA-5pwf-qwq7-cwxj) (published 2026-12-22) |
| CVE-2026-145167 / GHSA-f3vc-4w2g-4762 | Moderate | `getText()`, `textContent()` and `innerText()` recursed once per nesting level, so about 10,000 nested tags (30 KB) overflow the call stack. Affects 1.1.0 through 4.0.2. CWE-674. | 4.1.0 | [GHSA](https://github.com/fb55/domutils/security/advisories/GHSA-f3vc-4w2g-4762) (published 2026-12-22) |
| CVE-2026-145158 / GHSA-pvqx-4ghw-x6gp | Moderate | `compareDocumentPosition()` built ancestor chains with `unshift()`, so comparing deeply nested nodes is quadratic in depth; `uniqueSort()` pays this on every comparison. Affects 1.5.0 through 4.0.2. CWE-407. | 4.1.0 | [GHSA](https://github.com/fb55/domutils/security/advisories/GHSA-pvqx-4ghw-x6gp) (published 2026-12-22) |
| CVE-2026-145168 / GHSA-qx47-vpjg-465w | Moderate | `find()` / `findAll()` and helpers built on them (`filter()`, `getElements()`, `getElementsByTagName()`, `getElementsByClassName()`, `getElementsByTagType()`) used `unshift()` / `shift()` on their work stack, so search time is quadratic in depth (about 2 seconds for 300 KB of nested tags). Affects 3.1.0 through 4.0.2. CWE-407. | 4.1.0 | [GHSA](https://github.com/fb55/domutils/security/advisories/GHSA-qx47-vpjg-465w) (published 2026-12-22) |

## Security Posture Notes

- domutils is fb55's DOM traversal library for the domhandler tree that htmlparser2 produces. It sits under htmlparser2, css-select and cheerio, so its exposure is mostly transitive.
- All six records are availability issues reachable with small untrusted HTML, XML or feed documents: two High (CVSS 3.1 7.5, `A:H`) and four Moderate (CVSS 3.1 5.3, `A:L`). There is no confidentiality or integrity impact in any of them.
- **Fixed only on the 4.x line.** Each record lists 4.1.0 (2026-12-03) as the fix and 4.0.2 as last affected; GitHub lists no patched 3.x release, and npm shows no 3.x publish after 3.2.2 (2025-01-06). Projects that pull in domutils 3.x through older htmlparser2, css-select or cheerio releases stay affected until those parents move to 4.1.0 or later.
- GitHub first published six unlinked duplicate records on 2026-12-04 (GHSA-2882-6qf8-39v6, GHSA-2ww3-39g3-hf3x, GHSA-446c-3835-9qww, GHSA-7qxh-jj2g-65rc, GHSA-fxr6-p9fv-8hh3, GHSA-gvm7-35px-v4r9) and later withdrew them. They are excluded here.
- None of the six CVEs is on CISA KEV (catalog 2026.12.23).
- npm `latest` on 2026-12-25 is 4.1.2 (2026-12-04); it depends on domhandler ^6, dom-serializer ^3.2 and domelementtype ^3.

## Dependencies of Note

- Upstream of htmlparser2 (`parseFeed()` reaches `getFeed()`), css-select (calls `removeSubsets()` for array-of-roots queries) and cheerio. Check which domutils major those parents resolve to.

## Open Questions

- Which htmlparser2, css-select and cheerio releases depend on domutils ^4.1.0, and do any 3.x-based parents plan a backport?
- Current weekly downloads (blocked this pass).

## Related Pages

- [[npm/sanitize-html]] (also built on htmlparser2)
- [[npm/xmldom]]
- [[npm/index]]

---
*Last updated: 2026-12-25 | Sources: 4 (GitHub Advisory Database sparse clone 2026-12-25, fb55/domutils repository advisories linked from those records, CISA KEV catalog 2026.12.23, npm registry metadata for domutils)*
