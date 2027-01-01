# js-yaml (npm)

**Registry:** npm
**Weekly Downloads:** ~130,000,000 (as of 2026-04-12; not refreshed 2027-01-01 because api.npmjs.org is blocked from the review environment)
**Current Version:** 5.6.2 (`latest`, published 2026-12-28); maintained dist-tags `v4-legacy` 4.3.3 and `v3-legacy` 3.15.3 (both published 2026-12-06) (npm registry, 2027-01-01)
**Repository:** https://github.com/nodeca/js-yaml
**Security Contact:** GitHub Security Advisory (private reporting enabled)
**Current Status:** advisory-mapped + audit-ingested (finding disputed)

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-12 | [@travis-burmaster](https://github.com/travis-burmaster) | full-source (loader, dumper, all types, schema) | hybrid (manual review + PoC) | 6 findings reviewed; highest-severity alias-expansion DoS claim disputed by maintainer as downstream serialization behavior rather than package vulnerability | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| 2027-01-01 | OSS Security KB | advisory update | GHSA database lookup (sparse clone of github/advisory-database, 2026 reviewed records) + npm registry metadata | 9 GitHub-reviewed records published 2026-06-15 to 2026-12-30 mapped, all CPU or memory DoS (5 High, 4 Moderate). Three issues were filed twice, once for the 3.x / 4.x lines and once for 5.x. Fix floor is now 3.15.3 / 4.3.3 / 5.4.1. | [github/advisory-database](https://github.com/github/advisory-database), [npm registry](https://registry.npmjs.org/js-yaml) |
| 2026-04-20 | OpenClaw recurring review | published advisory reconciliation | public-source curation (OSV.dev, public CVE records, upstream changelog / fix references, GitHub Security Advisories) | Reconciled the page against the published advisory set and added three previously missing public records (`3.13.0`, `3.13.1`, `3.14.2` / `4.1.1`) while preserving the clearly disputed internal audit note separately from package-level advisories. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

**Audit scope:** js-yaml 4.1.1, 3867 lines across 24 files. Loader (1733 lines), dumper (965 lines), all 13 type handlers, schema system. Commit `f8e56bd` (nodeca/js-yaml main branch, 2026-04-12).

## Findings

### Disputed Finding

#### D1: Alias Expansion / Serialization Amplification (maintainer-disputed as package vulnerability)

**Severity:** Under review / disputed
**Status:** Maintainer response says this is downstream `JSON.stringify` behavior, not a js-yaml parser vulnerability

A 308-byte YAML payload was observed to produce 269 million characters when the resulting structure was serialized (`JSON.stringify`), approximately 873,513x amplification. The maintainer response on issue #742 argues the parser is returning the requested structure and that the blow-up is being attributed to downstream serialization rather than a package security defect.

**PoC:**
```yaml
a: &a ['lol','lol','lol','lol','lol','lol','lol','lol','lol']
b: &b [*a,*a,*a,*a,*a,*a,*a,*a,*a]
c: &c [*b,*b,*b,*b,*b,*b,*b,*b,*b]
d: &d [*c,*c,*c,*c,*c,*c,*c,*c,*c]
e: &e [*d,*d,*d,*d,*d,*d,*d,*d,*d]
f: &f [*e,*e,*e,*e,*e,*e,*e,*e,*e]
g: &g [*f,*f,*f,*f,*f,*f,*f,*f,*f]
h: &h [*g,*g,*g,*g,*g,*g,*g,*g,*g]
```

**Verified:** 308 bytes input, 4ms parse, 269MB on stringify, 873,513x amplification.

Missing protections: no maxAliasCount, no nesting depth limit, no expanded size limit, no input length limit. Code acknowledges risk at loader.js:330 but only mitigates for mapping keys.

**Impact:** At minimum, this is an operational safety / dangerous-defaults concern for applications that parse attacker-controlled YAML and then serialize or traverse the expanded structure. Whether it should be classified as a package vulnerability is currently disputed by the maintainer.

---

### Medium Severity

#### M1: Implicit Type Coercion on Untrusted Input

Scalars like `yes`, `no`, `on`, `off`, `true`, `false`, `null`, `~` silently coerce to native JS types under the default schema. Applications must use `FAILSAFE_SCHEMA` to prevent this.

**Code:** loader.js:1498-1508

#### M2: Binary Type OOM -- No Size Limit

`constructYamlBinary` (type/binary.js:35) decodes base64 with no size limit. Intermediate JS array uses 8+ bytes per byte. A 1GB base64 input could consume several GB of heap.

**Code:** type/binary.js:35

#### M3: json:true Disables Duplicate Key Detection

When `json: true`, the duplicate key check (loader.js:368) is skipped. An attacker can craft YAML with a benign first value and a malicious duplicate that silently overwrites it.

**Code:** loader.js:368-375

---

### Low Severity

#### L1: Anchor Name Collision Silently Overwrites

Two nodes with the same anchor name: second silently replaces first. Subsequent aliases resolve to the last-defined anchor.

**Code:** loader.js:1472

#### L2: Key Coercion Collapses Distinct Types

`null`/`~` both become string `"null"`, `0x7B`/`123` both become `"123"`. Different YAML keys can collide after coercion.

**Code:** loader.js:353

---

### Confirmed Safe

| Area | Status |
|------|--------|
| `__proto__` prototype pollution | Mitigated via defineProperty (loader.js:127) |
| `constructor.prototype` global pollution | Not exploitable (clobbers own property only) |
| Merge key (`<<`) bypass | Not vulnerable (setProperty guard applies) |
| All regex patterns (6 tested) | No catastrophic backtracking (ReDoS-safe) |
| Dangerous YAML tags (`!!js/function`, `!!js/regexp`) | Removed in v4 default schema |
| Cross-document contamination | Not possible (anchorMap reset per document) |
| Tag injection via string values | Not possible (tags parsed by dedicated syntax) |
| toString-based code execution in keys | Blocked (loader.js:348) |

## Known Vulnerabilities

### 2026 advisories (newest first)

Severity and CVSS 3.1 score are from each GitHub Advisory Database record; affected ranges, given at the end of each description, are as listed in the record. Each record cites an upstream nodeca/js-yaml repository advisory at `https://github.com/nodeca/js-yaml/security/advisories/<GHSA id>`.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-2xrw-5p2q-h55j / CVE-2026-162278 | High — CVSS 3.1 7.5 | Quadratic CPU and memory amplification from alias fan-out inside a flat sequence mapping key (`? [*s, *s, ...]`): the key is stringified by joining the sequence, and the existing guard rejects only nested arrays. The advisory reports a 972 KB document retaining a 3.4 GB heap under `load()` on 4.3.2, and an uncatchable V8 out-of-memory crash. Default configuration (`safeLoad` on 3.x, `load` on 4.x). CWE-400 / CWE-407. Published 2026-12-30. Affected: >= 3.0.0, < 3.15.3 and >= 4.0.0, < 4.3.3. | 3.15.3, 4.3.3 (GHSA lists no 5.x range) | [GHSA-2xrw-5p2q-h55j](https://github.com/advisories/GHSA-2xrw-5p2q-h55j) |
| GHSA-r3ph-w7gj-g6xm (no CVE) | Moderate — CVSS 3.1 5.3 | 5.x filing of the empty-merge-source issue below: `maxTotalMergeKeys` does not count empty mappings, so merging a long sequence of `{}` many times costs O(N × K) CPU without reaching the limit. Lower severity because merge keys are off by default in 5.x. CWE-400 / CWE-407. Published 2026-09-29. Affected: >= 5.0.0, < 5.4.1. | 5.4.1 | [GHSA-r3ph-w7gj-g6xm](https://github.com/advisories/GHSA-r3ph-w7gj-g6xm) |
| GHSA-2883-xcg3-v3hh / CVE-2026-84375 | High — CVSS 3.1 7.5 | 3.x / 4.x filing of the same empty-merge-source CPU exhaustion; merge keys are on by default in these lines, so plain `load()` of untrusted YAML is exposed. The advisory measured about 13 s for a ~500 KB document. CWE-400 / CWE-407. Published 2026-09-08. Affected: >= 3.0.0, < 3.15.2 and >= 4.0.0, < 4.3.2. | 3.15.2, 4.3.2 | [GHSA-2883-xcg3-v3hh](https://github.com/advisories/GHSA-2883-xcg3-v3hh) |
| GHSA-5p4m-2wfm-xmqj (no CVE) | High — CVSS 3.1 7.5 | Quadratic CPU in `!!omap` resolution on the 3.x and 4.x lines: `resolveYamlOmap()` checks key uniqueness with `indexOf` inside the per-entry loop. `!!omap` is in the default schema, so plain `yaml.load()` is affected. The advisory describes it as the 5.x fix for CVE-2026-59870 not backported. CWE-407. Published 2026-08-06. Affected: >= 3.0.0, < 3.15.1 and >= 4.0.0, < 4.3.1. | 3.15.1, 4.3.1 | [GHSA-5p4m-2wfm-xmqj](https://github.com/advisories/GHSA-5p4m-2wfm-xmqj) |
| GHSA-pm4m-ph32-ghv5 / CVE-2026-73643 | High — CVSS 3.1 7.5 | Exponential parse time in nested flow collections: when a flow-sequence entry turns out to be a `key: value` pair the parser rewinds and parses it again, so each nesting level doubles the work. A payload under 200 bytes (about 30 levels) takes minutes with default options; the default `maxDepth` of 100 does not help. CWE-407. Published 2026-07-24. Affected: >= 5.0.0, < 5.2.2. | 5.2.2 | [GHSA-pm4m-ph32-ghv5](https://github.com/advisories/GHSA-pm4m-ph32-ghv5) |
| GHSA-52cp-r559-cp3m / CVE-2026-59869 | High — CVSS 3.1 7.5 | Merge-key chains force quadratic CPU: a chain of mappings where each merges the previous one (`a1: &a1 { <<: *a0, k1: 1 }` ...) makes the loader re-enumerate inherited keys at every step. About 4,000 links (under 100 KB) take over 1 s. CWE-400 / CWE-407. Published 2026-07-20. Affected: >= 3.0.0, < 3.15.0 and >= 4.0.0, < 4.3.0. | 3.15.0, 4.3.0 | [GHSA-52cp-r559-cp3m](https://github.com/advisories/GHSA-52cp-r559-cp3m) |
| GHSA-g796-fgmg-93mv / CVE-2026-59868 | Moderate — CVSS 3.1 5.3 | 5.x filing of the merge-key chain issue above; lower severity because merge keys are off by default in 5.x. CWE-400 / CWE-407 / CWE-770. Published 2026-07-20. Affected: >= 5.0.0, < 5.2.0. | 5.2.0 | [GHSA-g796-fgmg-93mv](https://github.com/advisories/GHSA-g796-fgmg-93mv) |
| GHSA-724g-mxrg-4qvm / CVE-2026-59870 | Moderate — CVSS 3.1 5.3 | Quadratic CPU via the `!!omap` tag in 5.x `YAML11_SCHEMA`: `omapTag.addItem()` scans existing entries on every insertion (about 1 s at 20,000 entries). CWE-407 / CWE-770. Published 2026-07-20. Affected: >= 5.0.0, < 5.2.1. | 5.2.1 | [GHSA-724g-mxrg-4qvm](https://github.com/advisories/GHSA-724g-mxrg-4qvm) |
| GHSA-h67p-54hq-rp68 / CVE-2026-53550 | Moderate — CVSS 3.1 5.3 | Quadratic CPU in merge-key handling when the same alias is repeated many times in a merge sequence (`<<: [*a, *a, ...]`): every repeat re-processes all keys of the anchored mapping. Tens of KB can block the event loop for seconds. CWE-407. Published 2026-06-15. Affected: < 3.15.0 and >= 4.0.0, < 4.2.0. | 3.15.0, 4.2.0 | [GHSA-h67p-54hq-rp68](https://github.com/advisories/GHSA-h67p-54hq-rp68) |

### Earlier advisories and audit notes

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-xxvw-45rp-3mj2 / CVE-2013-4660 | Critical | Deserialization code execution through the legacy `!!js/function` constructor in older releases. | 2.0.5 | [GitHub Advisory Database](https://github.com/advisories/GHSA-xxvw-45rp-3mj2) |
| GHSA-2pr6-76vf-7546 | Moderate | `safeLoad()` could hang on crafted input that used arrays with nested references as mapping keys; upstream `3.13.0` changed that path to throw instead. | 3.13.0 | [OSV.dev](https://osv.dev/vulnerability/GHSA-2pr6-76vf-7546) |
| GHSA-8j8c-7jfh-h6hx | High | Possible code execution in the already-unsafe `.load()` path until the `3.13.1` security fix. | 3.13.1 | [OSV.dev](https://osv.dev/vulnerability/GHSA-8j8c-7jfh-h6hx) |
| GHSA-mh29-5h37-fv8m / CVE-2025-64718 | Moderate | Prototype pollution in YAML merge (`<<`) handling; upstream fixed the main line in `4.1.1` and backported the fix to `3.14.2`. | 3.14.2 / 4.1.1 | [GitHub Advisory Database](https://github.com/advisories/GHSA-mh29-5h37-fv8m) |
| **REPORTED / DISPUTED: Alias expansion amplification** | Under review | Alias expansion can lead to extreme downstream serialization amplification; maintainer disputes that this is a package vulnerability | disputed | This audit + upstream issue #742 |

## Recommendations for Developers

1. **Upgrade to 5.4.1 or later (5.6.2 is `latest`), 4.3.3 (`v4-legacy`) or 3.15.3 (`v3-legacy`).** Those are the first releases on each line that clear every mapped advisory. Anything at or below 4.3.2 / 3.15.2 is exposed to CVE-2026-162278, a default-configuration heap exhaustion that crashes the process.
2. **Never parse untrusted YAML without size limits** -- validate input length before calling `yaml.load()`. All nine 2026 records are CPU or memory exhaustion from documents between a few hundred bytes and about 1 MB.
3. **Use `FAILSAFE_SCHEMA`** for untrusted input to prevent implicit type coercion; on 3.x / 4.x, where merge keys (`<<`) and `!!omap` are in the default schema, a restricted schema also removes the merge-key and `!!omap` DoS paths
4. **Be cautious serializing or recursively traversing expanded alias structures**
5. **Monitor memory usage** in services that parse YAML from external sources
6. **Treat the alias-expansion issue as disputed** until upstream accepts it as a package vulnerability or a stronger parser-level exhaustion case is demonstrated. Note that upstream did accept a narrower alias fan-out case, inside sequence mapping keys, as CVE-2026-162278 (fixed 3.15.3 / 4.3.3).

## Security Posture Notes

- **2026 DoS cluster.** Between 2026-06 and 2026-12 GitHub reviewed nine js-yaml records, all algorithmic-complexity or memory exhaustion in the loader: merge-key handling (three distinct issues), `!!omap` duplicate checks, exponential flow-collection re-parsing, and alias fan-out in sequence keys. No 2026 record is code execution or prototype pollution.
- **Three maintained lines.** js-yaml 5.0.0 shipped 2026-06-20. Upstream kept patching 3.x and 4.x (`v3-legacy`, `v4-legacy` dist-tags) and filed separate GHSA records per line when severity differed: merge keys are on by default in 3.x / 4.x and off by default in 5.x, so the same merge-key flaw rates High on the older lines and Moderate on 5.x.
- **Incomplete backports.** GHSA-5p4m-2wfm-xmqj exists because the 5.2.1 `!!omap` fix was not carried to 3.x / 4.x for a month, and the `maxTotalMergeKeys` limit added to bound merge work did not count empty mappings (CVE-2026-84375 / GHSA-r3ph-w7gj-g6xm). Check every line you ship, not just `latest`.
- No js-yaml CVE is on the CISA KEV catalog (checked 2027-01-01).

## Related Pages

- [[npm/index]]
- [[npm/express]]

---
*Last updated: 2027-01-01 | Sources: 19 (9 GHSA records added 2027-01-01: GHSA-2xrw-5p2q-h55j, GHSA-r3ph-w7gj-g6xm, GHSA-2883-xcg3-v3hh, GHSA-5p4m-2wfm-xmqj, GHSA-pm4m-ph32-ghv5, GHSA-52cp-r559-cp3m, GHSA-g796-fgmg-93mv, GHSA-724g-mxrg-4qvm, GHSA-h67p-54hq-rp68; npm registry metadata 2027-01-01; upstream repository, OSV.dev package query and vulnerability records, GitHub Security Advisories / GitHub Advisory Database, public CVE / NVD records, upstream changelog and fix references, npm registry, source code audit of js-yaml 4.1.1, PoC verification, upstream issue #742 maintainer response)*
*Auditor contact: [@travis-burmaster](https://github.com/travis-burmaster)*
