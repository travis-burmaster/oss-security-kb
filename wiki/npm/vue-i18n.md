# vue-i18n (npm)

**Registry:** npm
**Weekly Downloads:** unknown (api.npmjs.org blocked on 2026-12-09)
**Repository:** https://github.com/intlify/vue-i18n
**Security Contact:** https://github.com/intlify/vue-i18n/security/advisories/new (fallback: contact@frapwings.jp, per SECURITY.md)
**Disclosure Policy:** https://github.com/intlify/vue-i18n/blob/master/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-09 | nightly advisory review | all GitHub-reviewed advisories naming npm `vue-i18n` (and the shared `@intlify/*` packages where the same record covers them) | public-source curation (GitHub Advisory Database clone current to 2026-12-09 00:56 UTC, npm registry metadata, upstream SECURITY.md, CISA KEV 2026.12.08) | 10 advisories mapped (5 High, 4 Moderate, 1 Low), including 4 published 2026-12-04 | [GHSA records](https://github.com/advisories?query=ecosystem%3Anpm+vue-i18n) |

*No independent audits on record.*

## Known Vulnerabilities

Fixed versions are those the GHSA records give for `vue-i18n`; the same records cover `@intlify/core-base`, `@intlify/core`, `@intlify/vue-i18n-core` and (for some) `petite-vue-i18n` at matching versions.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-144407 / GHSA-7356-3q55-jvxm | High | With `escapeParameter` (Legacy API `escapeParameterHtml`) on, `sanitizeTranslatedHtml()` finds attributes with regular expressions; an unquoted attribute value containing a quote (`x=y"z="q`) hides a following `href` / `src="javascript:..."` from the check, giving DOM XSS. Another bypass of the CVE-2025-53892 fix. Published 2026-12-04. | 11.4.19 / 12.0.0-alpha.10 (GHSA also lists 9.14.5 and 10.0.8 as affected, with no fix on those lines) | [GHSA](https://github.com/advisories/GHSA-7356-3q55-jvxm) |
| CVE-2026-144408 / GHSA-9qc3-h48f-7h96 | High | An attribute value that a translation opens and never closes keeps its `javascript:` URL, because both sanitizer passes require a well-formed attribute; in SSR the browser closes the attribute later in the page, producing XSS. Published 2026-12-04. | 11.4.19 / 12.0.0-alpha.10 (9.14.5 and 10.0.8 listed affected, no fix) | [GHSA](https://github.com/advisories/GHSA-9qc3-h48f-7h96) |
| CVE-2026-144406 / GHSA-786j-gfwp-vhm5 | Moderate | The sanitizer does not track element nesting, so a translation can leave elements such as `<template>` or `<select>` open (or close outer elements) and change how the rest of an SSR page is parsed. Published 2026-12-04. | 11.4.22 / 12.0.0-alpha.13 (9.14.5 and 10.0.8 listed affected, no fix) | [GHSA](https://github.com/advisories/GHSA-786j-gfwp-vhm5) |
| CVE-2026-144409 / GHSA-mp7h-j8pr-w35w | High | `mergeLocaleMessage()`, `mergeDateTimeFormat()` and `mergeNumberFormat()` look up `container[locale]`, so a `locale` of `__proto__`, `constructor` or another `Object.prototype` member writes into `Object.prototype` or the global `Object` (prototype pollution). Published 2026-12-04. | 11.4.14 / 12.0.0-alpha.5 (GHSA lists 7.0.0 and later as affected with no 7.x or 8.x fix; `vue-i18n-bridge` up to 10.0.0-alpha.1 also affected) | [GHSA](https://github.com/advisories/GHSA-mp7h-j8pr-w35w) |
| CVE-2026-118257 / GHSA-83rm-6c8r-g728 | High | The sanitizer does not handle `<iframe srcdoc>`; the browser decodes character references inside `srcdoc`, undoing the sanitizer's escaping, so script runs in a same-origin nested document. Bypass of the CVE-2025-53892 fix. Published 2026-10-28. | 11.4.14 / 12.0.0-alpha.5 (9.14.5 and 10.0.8 listed affected, no fix) | [GHSA](https://github.com/advisories/GHSA-83rm-6c8r-g728) |
| CVE-2026-118256 / GHSA-8rc2-428q-7ww3 | Low | `escapeParams()` escapes either list or named parameters, not both, so named values pass unescaped when one call supplies both. Published 2026-10-28. | 11.4.14 / 12.0.0-alpha.5 (affects 9.0.0-beta.5 and later; no 9.x or 10.x fix) | [GHSA](https://github.com/advisories/GHSA-8rc2-428q-7ww3) |
| CVE-2025-53892 / GHSA-x8qp-wqqm-57ph | Moderate | `escapeParameterHtml: true` did not stop tag-based payloads such as `<img src=x onerror=...>` when the translation contains HTML and is rendered with `v-html` (DOM XSS). The fix introduced `sanitizeTranslatedHtml()`, which the 2026 records above bypass. | 9.14.5 / 10.0.8 / 11.1.10 | [GHSA](https://github.com/advisories/GHSA-x8qp-wqqm-57ph) |
| CVE-2025-27597 / GHSA-p2ph-7g93-hw3m | High | Prototype pollution through `handleFlatJson` in `@intlify/message-resolver` (9.1) and `@intlify/vue-i18n-core` (9.2+). | 9.14.3 / 10.0.6 / 11.1.2 | [GHSA](https://github.com/advisories/GHSA-p2ph-7g93-hw3m) |
| CVE-2024-52809 / GHSA-9r9m-ffp6-9x4v | Moderate | Precompiled AST locale messages combined with a prototype pollution elsewhere in the application can lead to XSS. | 9.14.2 / 10.0.5 | [GHSA](https://github.com/advisories/GHSA-9r9m-ffp6-9x4v) |
| CVE-2024-52810 / GHSA-hjwq-mjwj-4x6c | Moderate | Prototype pollution through `deepCopy` in `@intlify/shared`, reachable from `vue-i18n` 9.7.0+. | 9.14.2 / 10.0.5 | [GHSA](https://github.com/advisories/GHSA-hjwq-mjwj-4x6c) |

*Full advisory list: https://github.com/advisories?query=ecosystem%3Anpm+vue-i18n*

## Security Posture Notes

- `vue-i18n` is the standard internationalization plugin for Vue 3 (and, through the 8.x line, Vue 2). Its risk centers on the opt-in HTML escaping of translation parameters and on locale-merge APIs that take keys from callers.
- **Repeated sanitizer bypasses.** The fix for CVE-2025-53892 (9.14.5 / 10.0.8 / 11.1.10, 2025-07-16) added a regex-based `sanitizeTranslatedHtml()`. Since then four GHSA records (CVE-2026-118257, -144406, -144407, -144408) describe bypasses of it, and CVE-2026-144407 cites a fifth, GHSA-473g-cvf6-mfxj (SVG links), that was not in the GitHub Advisory Database on 2026-12-09. Treat `escapeParameter` as defense in depth, not as a safe way to render untrusted parameters through `v-html`.
- **Only 11.x and 12.x get fixes.** Every 2026 record is fixed only in 11.4.x and the 12.0 alphas. The GHSA records list the final 9.x and 10.x releases (9.14.5, `legacy9` tag; 10.0.8, `legacy10` tag; both 2025-07-16) as affected with no fixed version, and CVE-2026-144409 lists 7.0.0 onward, so Vue 2 users on 8.x (`legacy` tag 8.28.2) also have no fix. The `stable` dist-tag still points at 11.1.10, which is affected by all six 2026 records; `latest` is 11.4.27 (2026-12-08).
- Fix releases are frequent: 11.4.14 (2026-10-10), 11.4.19 (2026-11-12), 11.4.22 (2026-11-17), then five more 11.4.x releases through 11.4.27.
- No vue-i18n CVE is in CISA KEV (catalog 2026.12.08).

## Dependencies of Note

- `@intlify/core-base` and `@intlify/shared` (pinned to the same version as `vue-i18n`) hold the sanitizer and merge code; the GHSA records list them separately, so scanners may report several findings per issue.
- `petite-vue-i18n` and `vue-i18n-bridge` share code paths and appear in some of the same records; they are not mapped on separate pages.
- `@intlify/unplugin-vue-i18n` precompiles locale messages to AST, the path involved in CVE-2024-52809.

## Open Questions

- Will GHSA-473g-cvf6-mfxj (SVG link sanitizer bypass, cited by CVE-2026-144407) be published to the GitHub Advisory Database, and with what fixed version?
- Will intlify publish fixes for the 9.x and 10.x legacy lines, or state that they are end of life? SECURITY.md does not list supported versions.
- When will the `stable` dist-tag move off 11.1.10?

## Related Pages

- [[npm/vue]]
- [[npm/next-intl]]
- [[npm/index]]

---
*Last updated: 2026-12-09 | Sources: 4 (GitHub Advisory Database records via github/advisory-database clone, npm registry metadata, upstream SECURITY.md, CISA KEV catalog 2026.12.08)*
*Auditor contact: [@travis-burmaster](https://github.com/travis-burmaster)*
