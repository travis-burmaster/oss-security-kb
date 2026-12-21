# dompurify (npm)

**Registry:** npm
**Weekly Downloads:** ~38,291,307 (2026-04-16 to 2026-04-22; not refreshed 2026-12-21, api.npmjs.org blocked)
**Repository:** https://github.com/cure53/DOMPurify
**Security Contact:** https://github.com/cure53/DOMPurify/security/policy
**Disclosure Policy:** https://github.com/cure53/DOMPurify/security/policy
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-23 | OpenClaw recurring review | package advisory mapping | public-source curation (OSV.dev package query, OSV vulnerability records, GitHub Advisory Database / public GitHub security advisories, public CVE records, upstream release notes, npm registry metadata, npm downloads API, local Claude-compatible proxy used only as a drafting aid) | Added a new advisory-mapped page for `dompurify` after public evidence showed a dense package-level history centered on mutation-XSS / sanitization-bypass fixes, newer prototype-pollution and configuration-bypass issues, and a recent `3.3.2` → `3.4.0` hardening train. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| 2026-12-21 | Claude Code nightly advisory review | GitHub-reviewed advisories for npm `dompurify` not on the page | public-source curation from github/advisory-database records (sparse clone), upstream cure53/DOMPurify repository advisories, npm registry metadata, CISA KEV catalog 2026.12.18 | Added 20 GHSA records: 18 published 2026-06-01 to 2026-12-03 (2 High, 7 Moderate, 9 Low) and 2 older 2023 records. 3.5.0 is the first release that clears the 36 mapped advisories with a listed fix; no 2.x release fixes any 2026-06+ record. | https://github.com/cure53/DOMPurify/security/advisories |
| *No public proactive audits on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-8hgg-xxm5-3873 / CVE-2019-25155 | See source | Older demo / hook material allowed reverse tabnabbing because links opened with `_blank` lacked `rel="noopener noreferrer"`; public records map the fix to `1.0.11`. | 1.0.11 | https://github.com/advisories/GHSA-8hgg-xxm5-3873 |
| GHSA-chqj-j4fh-rw7m / CVE-2019-16728 | See source | Mutation-XSS bypass in releases before `2.0.3` using crafted `<svg>` / `<math>` content and parser recontextualization. | 2.0.3 | https://github.com/advisories/GHSA-chqj-j4fh-rw7m |
| GHSA-mjjq-c88q-qhr6 | See source | Follow-on mutation-XSS bypass in releases before `2.0.7`; public advisory history treats this as a separate sanitization-bypass fix from the earlier `2.0.3` issue. | 2.0.7 | https://github.com/advisories/GHSA-mjjq-c88q-qhr6 |
| GHSA-63q7-h895-m982 / CVE-2020-26870 | See source | Mutation-XSS issue in releases before `2.0.17`; public records describe namespace-changing / serialize-parse roundtrip behavior that could turn sanitized markup into executable content. | 2.0.17 | https://github.com/advisories/GHSA-63q7-h895-m982 |
| GHSA-gx9m-whjm-85jf / CVE-2024-47875 | See source | Nesting-based mutation-XSS affecting both `2.x` and `3.x` lines; OSV maps fixes to `2.5.0` and `3.1.3`. | 2.5.0 / 3.1.3 | https://github.com/advisories/GHSA-gx9m-whjm-85jf |
| GHSA-mmhx-hmjr-r674 / CVE-2024-45801 | See source | Public advisory describes bypassing recent depth checks via special nesting and prototype-pollution-assisted weakening, with fixes in `2.5.4` and `3.1.3`. | 2.5.4 / 3.1.3 | https://github.com/advisories/GHSA-mmhx-hmjr-r674 |
| GHSA-p3vf-v8qc-cwcr / CVE-2024-48910 | See source | Prototype-pollution issue in the `2.x` line; public records map the fix to `2.4.2`. | 2.4.2 | https://github.com/advisories/GHSA-p3vf-v8qc-cwcr |
| GHSA-vhxf-7vqr-mrjg / CVE-2025-26791 | See source | `SAFE_FOR_TEMPLATES` regex flaw leading to conditional mutation-XSS before `3.2.4`. | 3.2.4 | https://github.com/advisories/GHSA-vhxf-7vqr-mrjg |
| GHSA-v8jm-5vwx-cfxm / CVE-2025-15599 | See source | Attribute-sanitization bypass tied to missing `textarea` raw-text handling; public records map the fix to `3.2.7`. | 3.2.7 | https://github.com/advisories/GHSA-v8jm-5vwx-cfxm |
| GHSA-v2wj-7wpq-c8vv / CVE-2026-0540 | See source | Cross-site-scripting bypass due to missing raw-text element validation, affecting both `2.5.3`–`2.5.8` and `3.1.3`–`3.3.1`; fixed in `2.5.9` and `3.3.2`. | 2.5.9 / 3.3.2 | https://github.com/advisories/GHSA-v2wj-7wpq-c8vv |
| GHSA-cj63-jhhr-wcxv | See source | `USE_PROFILES` handling rebuilt `ALLOWED_ATTR` in a way that made prototype-polluted array properties security-relevant; fixed in `3.3.2`. | 3.3.2 | https://github.com/advisories/GHSA-cj63-jhhr-wcxv |
| GHSA-cjmm-f4jc-qw8r | See source | Function-based `ADD_ATTR` / `attributeCheck` path could skip URI-safe validation and re-allow dangerous values; fixed in `3.3.2`. | 3.3.2 | https://github.com/advisories/GHSA-cjmm-f4jc-qw8r |
| GHSA-h8r8-wccr-v5f2 | See source | Public advisory describes mutation-XSS via re-contextualization when sanitized HTML is reinserted into a new parsing context with raw-text wrappers; fixed in `3.3.2`. | 3.3.2 | https://github.com/advisories/GHSA-h8r8-wccr-v5f2 |
| GHSA-39q2-94rc-95cp | See source | `ADD_TAGS` function-form behavior could short-circuit `FORBID_TAGS`, letting custom tag checks bypass explicit forbid rules before `3.4.0`. | 3.4.0 | https://github.com/advisories/GHSA-39q2-94rc-95cp |
| GHSA-crv5-9vww-q3g8 / CVE-2026-41239 | See source | `SAFE_FOR_TEMPLATES` bypass in `RETURN_DOM` mode; public advisory maps the fix to `3.4.0`. | 3.4.0 | https://github.com/advisories/GHSA-crv5-9vww-q3g8 |
| GHSA-h7mw-gpvr-xq4m / CVE-2026-41240 | See source | Another `FORBID_TAGS` / function-based `ADD_TAGS` asymmetry let custom allow logic override explicit forbids before `3.4.0`. | 3.4.0 | https://github.com/advisories/GHSA-h7mw-gpvr-xq4m |
| GHSA-v9jr-rg53-9pgp / CVE-2026-41238 | See source | Prototype-pollution-assisted XSS bypass through `CUSTOM_ELEMENT_HANDLING` fallback behavior in `3.0.1` through `3.3.3`; fixed in `3.4.0`. | 3.4.0 | https://github.com/advisories/GHSA-v9jr-rg53-9pgp |
| GHSA-pgjv-jrg2-gq3v (no CVE) | Moderate | XSS when converting from the SVG namespace in releases before 2.2.2 (upstream issue #482). GitHub-reviewed record published 2023-01-11; not mapped in the 2026-04-23 pass. | 2.2.2 | https://github.com/advisories/GHSA-pgjv-jrg2-gq3v ; https://github.com/cure53/DOMPurify/issues/482 |
| GHSA-h6p3-p4vx-wr8q (no CVE) | Moderate | XSS caused by nested headlines in releases before 2.2.3. GitHub-reviewed record published 2023-01-11; not mapped in the 2026-04-23 pass. | 2.2.3 | https://github.com/advisories/GHSA-h6p3-p4vx-wr8q ; https://github.com/cure53/DOMPurify/releases/tag/2.2.3 |
| CVE-2026-47423 / GHSA-87xg-pxx2-7hvx | High (CVSS 3.1 8.2) | 3.4.4 allowed `<selectedcontent>` by default; the browser re-clones the selected `<option>` after DOMPurify sanitizes the earlier clone, so an XSS payload survives. Affects 3.4.4 only. | 3.4.5 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-87xg-pxx2-7hvx ; https://github.com/advisories/GHSA-87xg-pxx2-7hvx |
| CVE-2026-49458 / GHSA-hpcv-96wg-7vj8 | Moderate (CVSS 3.1 6.1) | `IN_PLACE` sanitization of nodes from another realm (for example an iframe document) fails open because realm-bound `instanceof` checks do not recognize them, leaving executable markup. | 3.4.6 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-hpcv-96wg-7vj8 ; https://github.com/advisories/GHSA-hpcv-96wg-7vj8 |
| CVE-2026-49459 / GHSA-r47g-fvhr-h676 | Moderate (CVSS 3.1 6.1) | `IN_PLACE` mode on a clobbered `<form>` root kept the root's own event-handler attributes, because removing a parent-less node was a silent no-op. | 3.4.6 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-r47g-fvhr-h676 ; https://github.com/advisories/GHSA-r47g-fvhr-h676 |
| CVE-2026-65901 / GHSA-x4vx-rjvf-j5p4 | Low | `IN_PLACE` mode trusted an attacker-controlled `nodeName` on live non-form nodes, so a real `<script>` could be classified as an allowed element and run once inserted. GitHub lists no patched version, last affected 3.4.6. | not listed (last affected 3.4.6) | https://github.com/cure53/DOMPurify/security/advisories/GHSA-x4vx-rjvf-j5p4 ; https://github.com/advisories/GHSA-x4vx-rjvf-j5p4 |
| CVE-2026-65902 / GHSA-76mc-f452-cxcm | Moderate (CVSS 3.1 6.1) | A hook that mutated `data.allowedTags` / `data.allowedAttributes` permanently widened `DEFAULT_ALLOWED_TAGS` / `DEFAULT_ALLOWED_ATTR` for every later `sanitize()` call. | 3.4.7 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-76mc-f452-cxcm ; https://github.com/advisories/GHSA-76mc-f452-cxcm |
| CVE-2026-49978 / GHSA-rp9w-3fw7-7cwq | Moderate | `IN_PLACE` sanitization skipped the shadow root attached to an element inside `<template>.content`, so scripts and event handlers there survived until the template was cloned into the page. | 3.4.7 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-rp9w-3fw7-7cwq ; https://github.com/advisories/GHSA-rp9w-3fw7-7cwq |
| CVE-2026-65900 / GHSA-gvmj-g25r-r7wr | Low | `SAFE_FOR_TEMPLATES` with `RETURN_DOM` or `IN_PLACE` left `${}`, `{{}}` and `<% %>` expressions inside `<template>` content (3.0.0 onward). | 3.4.8 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-gvmj-g25r-r7wr ; https://github.com/advisories/GHSA-gvmj-g25r-r7wr |
| CVE-2026-65899 / GHSA-vxr8-fq34-vvx9 | Low | A `TRUSTED_TYPES_POLICY` survived `clearConfig()`, so a later `RETURN_TRUSTED_TYPE` call on a reused instance got `TrustedHTML` built by the old, possibly unsafe policy. | 3.4.9 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-vxr8-fq34-vvx9 ; https://github.com/advisories/GHSA-vxr8-fq34-vvx9 |
| CVE-2026-65898 / GHSA-cmwh-pvxp-8882 | Moderate | Incomplete fix of CVE-2026-65902: the 3.4.7 clone guard was bypassed when the application used `DOMPurify.setConfig()`, so hook changes to `ALLOWED_ATTR` persisted. | 3.4.11 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-cmwh-pvxp-8882 ; https://github.com/advisories/GHSA-cmwh-pvxp-8882 |
| CVE-2026-66010 / GHSA-c2j3-45gr-mqc4 | Low | Custom elements allowed through `CUSTOM_ELEMENT_HANDLING.tagNameCheck` skipped `afterSanitizeElements`, so applications using that hook as a policy layer missed them. GHSA-jxrp-r7gx-q4j8, withdrawn as its duplicate, is excluded. | 3.4.12 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-c2j3-45gr-mqc4 ; https://github.com/advisories/GHSA-c2j3-45gr-mqc4 |
| GHSA-55q2-fjhq-7xh7 (no CVE) | Moderate | In `IN_PLACE` mode, a hook that removes an element left its detached descendants' event handlers (for example `<img onload>`) armed after `sanitize()` returned. | 3.4.13 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-55q2-fjhq-7xh7 ; https://github.com/advisories/GHSA-55q2-fjhq-7xh7 |
| GHSA-p98j-92pf-mc4p (no CVE) | Low | Incomplete 3.4.13 fix: removal by an `afterSanitizeElements` or `afterSanitizeAttributes` hook was not neutralized, so detached-subtree handlers still fired (3.4.13 onward). | 3.4.16 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-p98j-92pf-mc4p ; https://github.com/advisories/GHSA-p98j-92pf-mc4p |
| GHSA-6688-9rhm-gjv2 (no CVE) | Low | `IN_PLACE` returned a force-removed raw-text root whose text still carried attacker markup, which executes if the result is reparsed as HTML (reported against 3.4.15). | 3.4.16 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-6688-9rhm-gjv2 ; https://github.com/advisories/GHSA-6688-9rhm-gjv2 |
| GHSA-mrv2-3pqr-j5jr (no CVE) | Low | Incomplete fix of GHSA-p98j-92pf-mc4p: an `IN_PLACE` hook that removes a parent or unvisited sibling left that subtree unwalked with its event handlers armed. | 3.4.17 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-mrv2-3pqr-j5jr ; https://github.com/advisories/GHSA-mrv2-3pqr-j5jr |
| GHSA-cg2g-xh64-v4q7 (no CVE) | Low | `SAFE_FOR_TEMPLATES` with a DOM-returning mode left template expressions in the text of an attached shadow root (3.4.4 onward). | 3.4.17 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-cg2g-xh64-v4q7 ; https://github.com/advisories/GHSA-cg2g-xh64-v4q7 |
| GHSA-c6gr-qvv4-5v3f (no CVE) | Low | With `PARSER_MEDIA_TYPE: application/xhtml+xml`, the guard that drops SVG `<animate>` / `<set>` `attributeName=href` compared against a lowercased name that XHTML mode never produced, so it did nothing. | 3.4.17 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-c6gr-qvv4-5v3f ; https://github.com/advisories/GHSA-c6gr-qvv4-5v3f |
| CVE-2026-140391 / GHSA-qm7q-q8h9-jg8q | Moderate (CVSS 3.1 6.1) | `SAFE_FOR_TEMPLATES` bypass: nested `<form>` elements or orphaned end tags split template braces so they reassemble into live expressions when the sanitized string is reparsed through `innerHTML`. GHSA-94h2-9755-qfgp, withdrawn as its duplicate, is excluded. | 3.4.18 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-qm7q-q8h9-jg8q ; https://github.com/advisories/GHSA-qm7q-q8h9-jg8q |
| CVE-2026-144292 / GHSA-hrxw-jjj6-2g2j | High | Bypass of the 3.4.18 fix: a nested `<form>` still makes a `{{...}}` expression reassemble on reparse, giving JavaScript execution in Vue 3 in-DOM templates and AngularJS 1.8.3 (verified by the reporter). Fixed only on the 3.5 line. | 3.5.0 | https://github.com/cure53/DOMPurify/security/advisories/GHSA-hrxw-jjj6-2g2j ; https://github.com/advisories/GHSA-hrxw-jjj6-2g2j |

## Security Posture Notes

- **2026-12-21 update:** the page now maps 37 GitHub-reviewed records. The 2026-06 to 2026-12 batch is dominated by `IN_PLACE` mode (8 records), `SAFE_FOR_TEMPLATES` with DOM output or reparsing (4), and hook / config state leaking across calls (4). Several are fixes of earlier fixes (CVE-2026-65898, GHSA-p98j-92pf-mc4p, GHSA-mrv2-3pqr-j5jr, CVE-2026-144292). **3.5.0 (2026-11-22) is the minimum release that clears every mapped advisory with a listed fix** (GHSA-x4vx-rjvf-j5p4 lists none; last affected 3.4.6); npm `latest` is 3.5.2 (2026-12-20). The newest 2.x release is still 2.5.9 (2026-03-05), and records with `introduced: 0` and only a 3.x fix leave 2.x with no fixed release. No DOMPurify CVE is on CISA KEV (catalog 2026.12.18). The bullets below are from the 2026-04-23 pass.

- `dompurify` is a **security-critical sanitizer**, so even "just XSS" advisories deserve more attention than they would in an ordinary utility package.
- The public package history collected in this pass is both real and dense: **17 published OSV / GHSA records** were returned by the package query, with the clearest recurring theme being **mutation-XSS / sanitization-bypass** behavior rather than memory corruption.
- The most important upgrade landmarks in the current public record are:
  - `2.0.3` → `2.0.17` for the older mutation-XSS cluster,
  - `2.4.2` / `2.5.0` / `2.5.4` / `2.5.9` for the later `2.x` hardening train,
  - `3.1.3`, `3.2.4`, `3.2.7`, `3.3.2`, and `3.4.0` for the modern `3.x` fix cadence.
- `3.3.2` and `3.4.0` stand out as especially important maintenance releases in the public record: upstream release notes explicitly call out multiple security-relevant fixes in each.
- The newer public issues are not all the same bug class. In addition to classic mXSS, the package record now includes **prototype-pollution-sensitive configuration paths**, **URI-validation bypasses**, and **custom-element / forbid-list interaction flaws**.
- Current npm metadata in this pass showed **`latest=3.4.1`**, which is newer than the current public advisory fix point (`3.4.0`) and therefore clears the published package advisory set gathered here.
- Public npm download data still shows a very large operational footprint (**~38.3M weekly downloads**), so small sanitizer regressions can have a wide downstream blast radius.
- Upstream has a real security-policy page, which is a stronger disclosure signal than many comparable packages expose publicly.

## Recommendations for Developers

1. **Upgrade to `3.5.0` or newer** (latest `3.5.2` as of 2026-12-21); `3.5.0` is the first release that clears the 36 mapped advisories with a listed fix. Move off `2.x`, which has received no fix since `2.5.9`.
2. **Regression-test custom sanitizer options**, especially `SAFE_FOR_TEMPLATES`, `RETURN_DOM`, `ADD_ATTR`, `ADD_TAGS`, `USE_PROFILES`, and custom-element handling. Recent public advisories repeatedly hit option interaction surfaces rather than only default behavior.
3. **Treat DOMPurify as one layer of defense-in-depth**, not a sole application security control; pair it with contextual output encoding, framework-safe rendering patterns, and CSP where appropriate.
4. **Watch both major lines if you carry legacy `2.x`**. The public record includes repeated dual-line fixes where `2.x` and `3.x` each received separate remediation points.

## Dependencies of Note

- Commonly embedded in rich-text editors, Markdown / HTML rendering pipelines, CMS systems, comment systems, WYSIWYG editors, browser-side preview surfaces, and any application that accepts user-authored HTML.
- Security relevance increases when applications enable advanced configuration options or reinsert sanitized HTML into new parsing contexts.

## Open Questions

- Which popular downstream frameworks or editor bundles still pin vulnerable `2.x` or pre-`3.5.0` DOMPurify releases?
- GHSA-x4vx-rjvf-j5p4 (CVE-2026-65901) lists no patched version; which release actually fixed it?
- Should the KB eventually add a comparison note across `dompurify`, `sanitize-html`, and framework-native sanitization paths, since their public records show recurring option-interaction failures rather than one-off bugs?
- Are there public maintainer or researcher writeups worth adding later to better cluster the repeated raw-text / namespace / re-contextualization bypass family?

## Related Pages

- [[npm/sanitize-html]]
- [[npm/marked]]
- [[npm/markdown-it]]
- [[npm/handlebars]]
- [[npm/index]]

---
*Last updated: 2026-12-21 | Sources (2026-12-21 pass): github/advisory-database records for the 20 GHSA IDs added and the 2 withdrawn duplicates; cure53/DOMPurify repository advisories; npm registry metadata; CISA KEV catalog 2026.12.18. Sources (2026-04-23 pass): 12 (OSV.dev package query for npm/dompurify, OSV vulnerability records for the 17 published package entries surfaced in this pass, GitHub Advisory Database / public GitHub security advisories for the same records, public CVE / NVD records, upstream release notes for 3.3.2 / 3.4.0 / 3.4.1, upstream SECURITY.md / security policy, upstream README, npm registry metadata, npm downloads API, and public repository metadata)*