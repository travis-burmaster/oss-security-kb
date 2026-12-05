# react-router (npm)

**Registry:** npm
**Weekly Downloads:** ~53,827,272 (last week, fetched 2026-04-23; not refreshed 2026-12-05 because api.npmjs.org was blocked)
**Repository:** https://github.com/remix-run/react-router
**Security Contact:** GitHub Security Advisory "Report a Vulnerability" flow; hosting-provider contact also noted at hello@remix.run
**Disclosure Policy:** https://github.com/remix-run/react-router/blob/main/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-23 | OpenClaw recurring review | package advisory normalization | public-source curation (GitHub Advisory Database / public GHSA pages, OSV.dev records, public CVE records, upstream SECURITY.md, upstream release notes / changelog, npm registry metadata, npm downloads API) | Added a dedicated package page covering seven published package advisories across the 6.x and 7.x lines, with mode scoping preserved so Framework/Data/Declarative differences are not flattened into misleading package-wide claims. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| 2026-12-05 | oss-security-kb advisory-review pass | package advisory update | public-source curation (GitHub Advisory Database records via a sparse clone of github/advisory-database, npm registry metadata, upstream CHANGELOG.md on `main` and `v6`) | Added 19 advisories published 2026-06-03 to 2026-12-01 (9 High, 9 Moderate, 1 Low), including the six published 2026-12-01; page now maps 26. | [GHSA list](https://github.com/advisories?query=react-router) |
| *No public proactive full-source audit on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2025-43864 / GHSA-f46r-rw29-r322 | High | Framework Mode cache-poisoning / availability issue: attacker-controlled `X-React-Router-SPA-Mode` header could force SPA handling on SSR routes that use loaders, producing an error response that can become a cached DoS outcome. | 7.5.2 | https://github.com/advisories/GHSA-f46r-rw29-r322 |
| CVE-2025-43865 / GHSA-cpj6-fhp6-mr6j | High | Framework Mode prerender-data spoofing / cache-poisoning issue: attacker-controlled `X-React-Router-Prerender-Data` could overwrite prerendered loader data and potentially enable poisoned content or downstream stored-XSS-style outcomes if cached. | 7.5.2 | https://github.com/advisories/GHSA-cpj6-fhp6-mr6j |
| CVE-2025-59057 / GHSA-3cgp-3xvw-98x8 | High | SSR XSS in `meta()` / `<Meta>` when generating `script:ld+json` tags from untrusted content in Framework Mode; the advisory explicitly says Declarative and Data Mode are not affected. | 7.9.0 | https://github.com/advisories/GHSA-3cgp-3xvw-98x8 |
| CVE-2025-68470 / GHSA-9jcx-v3wj-wh4m | Moderate | Unexpected external redirect via untrusted paths passed to `navigate()`, `<Link>`, or `redirect()`; this one spans both supported major lines rather than only 7.x framework-only surfaces. | 6.30.2 / 7.9.6 | https://github.com/advisories/GHSA-9jcx-v3wj-wh4m |
| CVE-2026-21884 / GHSA-8v8x-cx79-35w7 | High | SSR XSS in `<ScrollRestoration>` when `getKey` / `storageKey` values are generated from untrusted content in Framework Mode SSR. | 7.12.0 | https://github.com/advisories/GHSA-8v8x-cx79-35w7 |
| CVE-2026-22029 / GHSA-2w69-qvjg-hvjx | High | Unsafe SPA open-navigation redirects from loaders/actions can produce unsafe URLs and client-side JavaScript execution; advisory scope includes Framework Mode, Data Mode, and unstable RSC modes, but not Declarative Mode. | 7.12.0 | https://github.com/advisories/GHSA-2w69-qvjg-hvjx |
| CVE-2026-22030 / GHSA-h5cw-625j-3rxh | Moderate | CSRF on document POST requests to UI routes when using server-side `action` handlers in Framework Mode or unstable RSC modes; advisory explicitly excludes Declarative and Data Mode. | 7.12.0 | https://github.com/advisories/GHSA-h5cw-625j-3rxh |
| CVE-2026-40181 / GHSA-2j2x-hqr9-3h42 | Moderate (CVSS 4.0 VI:H) | Open redirect: a same-origin `redirect()` path starting with `//` is reinterpreted as a protocol-relative URL to an external domain. Not Declarative Mode. Also affects `@remix-run/router` 1.3.0 to 1.23.2 (fixed 1.23.3). Published 2026-06-03. | 6.30.4 / 7.14.1 | https://github.com/advisories/GHSA-2j2x-hqr9-3h42 |
| CVE-2026-42211 / GHSA-49rj-9fvp-4h2h | High (CVSS 3.1 AV:N/AC:H, C:H/I:H/A:H) | Vendored turbo-stream v2 allows arbitrary constructor invocation through TYPE_ERROR deserialization. Framework Mode only; the advisory says unauthenticated RCE is possible as the second step of a chain that first needs an existing prototype-pollution bug in application code. Published 2026-06-03. | 7.14.2 | https://github.com/advisories/GHSA-49rj-9fvp-4h2h |
| CVE-2026-33245 / GHSA-8646-j5j9-6r62 | High (CVSS 3.1 S:C, C:H/I:H) | Client-side XSS in the unstable RSC redirect handling when `javascript:` redirect targets come from untrusted sources. Unstable RSC APIs only; affected from 7.7.0. Published 2026-06-03. | 7.13.2 | https://github.com/advisories/GHSA-8646-j5j9-6r62 |
| CVE-2026-42342 / GHSA-8x6r-g9mw-2r78 | High (CVSS 3.1 AV:N/AC:L/PR:N, A:H) | Unauthenticated DoS through unbounded path expansion in the `__manifest` endpoint. Framework Mode and Remix 2.10.0 to 2.17.4 (`@remix-run/server-runtime`, fixed 2.17.5). Published 2026-06-03. | 7.15.0 | https://github.com/advisories/GHSA-8x6r-g9mw-2r78 |
| CVE-2026-33244 / GHSA-f22v-gfqf-p8f3 | Moderate (CVSS 3.1 PR:L/UI:R/S:C) | Stored XSS in statically generated HTML: an unescaped `Location` header value in prerendered redirect pages, when the redirect location comes from an untrusted source. Framework Mode with pre-rendering; affected from 7.5.1. Published 2026-06-03. | 7.13.2 | https://github.com/advisories/GHSA-f22v-gfqf-p8f3 |
| CVE-2026-34077 / GHSA-rxv8-25v2-qmq8 | High (CVSS 3.1 AV:N/AC:L/PR:N, A:H) | DoS through reflected user input in single-fetch: the turbo-stream serialization algorithm becomes a bottleneck encoding certain data. Framework Mode and Remix 2.9.0+ with Single Fetch; the record also lists `turbo-stream` below 3.0.0. Published 2026-06-04. | 7.14.0 | https://github.com/advisories/GHSA-rxv8-25v2-qmq8 |
| CVE-2026-53663 / GHSA-84g9-w2xq-vcv6 | Low (CVSS 3.1 AC:H/UI:R, I:L) | CSRF checks added for CVE-2026-22030 ran on POST but were bypassed on PUT / PATCH / DELETE document requests. Framework Mode; affected from 7.12.0, and `@remix-run/server-runtime` 2.17.3 to 2.17.4 (fixed 2.17.5). The advisory notes CORS preflight and SameSite cookies already block most vectors. Published 2026-06-15. | 7.15.1 | https://github.com/advisories/GHSA-84g9-w2xq-vcv6 |
| CVE-2026-53666 / GHSA-337j-9hxr-rhxg | Moderate (CVSS 3.1 UI:R/S:C, C:L/I:L) | Arbitrary constructor injection through `deserializeErrors()` during SSR hydration if application code lets attacker input overwrite parts of errors caught by SSR; triggers outbound network traffic from the client. Framework Mode and Data Mode with manual SSR / hydration. GHSA range starts at 6.4.0 and lists no 6.x fix. Published 2026-07-23. | 7.18.0 (no 6.x fix listed) | https://github.com/advisories/GHSA-337j-9hxr-rhxg |
| CVE-2026-55685 / GHSA-chx6-hx7r-mcp5 | High (CVSS 4.0 VA:H) | Unauthenticated DoS through inefficient route matching on the manifest endpoint; follow-up to CVE-2026-42342 covering more request patterns. Framework Mode only. Published 2026-07-24. | 7.18.0 | https://github.com/advisories/GHSA-chx6-hx7r-mcp5 |
| CVE-2026-53667 / GHSA-h8fp-f39c-q6mh | Moderate (CVSS 3.1 AC:H/UI:R/S:C) | XSS in the unstable RSC error handler, which lacked protocol validation for attacker-supplied redirect targets; follow-up to CVE-2026-33245. Unstable RSC APIs only; affected from 7.11.0. Published 2026-07-23. | 7.18.0 | https://github.com/advisories/GHSA-h8fp-f39c-q6mh |
| CVE-2026-53668 / GHSA-jjmj-jmhj-qwj2 | Moderate (CVSS 3.1 AC:H/UI:R/S:C) | Applications with open redirects could let attacker-crafted links redirect to external locations or XSS vectors. Affects `react-router` 7.9.6 to 7.12.0 and `react-router-dom` 6.30.2 to 6.30.5. Published 2026-07-23. | 7.13.0; react-router-dom 6.30.6 | https://github.com/advisories/GHSA-jjmj-jmhj-qwj2 |
| CVE-2026-53669 / GHSA-wrjc-x8rr-h8h6 | Moderate (CVSS 4.0 UI:A, VI:L) | Open redirect through a backslash in `<Link>` and `useNavigate`; bypass of the CVE-2025-68470 fix. GHSA range covers 6.0.0 up to 7.18.0 and lists no 6.x fix. Published 2026-07-23. | 7.18.0 (no 6.x fix listed) | https://github.com/advisories/GHSA-wrjc-x8rr-h8h6 |
| GHSA-qwww-vcr4-c8h2 (no CVE) | High (CVSS 4.0 UI:P, VI:H) | CSRF bypass in unstable RSC mode: the action executes before the 400 response is returned; follow-up to CVE-2026-22030. Unstable RSC APIs only; affected from 7.12.0 and in 8.0.0 to 8.2.x. Published 2026-07-24. | 7.18.2 / 8.3.0 | https://github.com/advisories/GHSA-qwww-vcr4-c8h2 |
| CVE-2026-139995 / GHSA-2rq8-3rm6-2w8f | High (CVSS 3.1 AV:N/AC:L/PR:N, A:H) | Unauthenticated DoS through unbounded route-manifest path expansion during SSR document rendering. Framework Mode (SSR with lazy route discovery) and the unstable RSC Data / RSC Framework modes. Published 2026-12-01. | 7.18.5 / 8.5.1 | https://github.com/advisories/GHSA-2rq8-3rm6-2w8f |
| CVE-2026-139996 / GHSA-qhgm-jj2j-75wj | High (CVSS 3.1 AC:H, C:H/I:H) | Prototype pollution in the vendored turbo-stream deserializer when an attacker can influence serialized data. Framework Mode. Published 2026-12-01. | 7.18.5 / 8.5.1 | https://github.com/advisories/GHSA-qhgm-jj2j-75wj |
| CVE-2026-139997 / GHSA-7m2v-44vx-v55w | Moderate (CVSS 4.0 UI:P, VI:L) | Open redirect through a tab character in `redirect()` paths; bypass of the CVE-2026-53669 / CVE-2026-40181 normalization. Data, Framework and unstable RSC modes, when the app uses attacker-controlled redirect destinations. GHSA range starts at 6.4.0 and lists no 6.x fix. Published 2026-12-01. | 7.18.3 / 8.3.1 (no 6.x fix listed) | https://github.com/advisories/GHSA-7m2v-44vx-v55w |
| CVE-2026-139998 / GHSA-x8j4-g9rr-8j87 | High (CVSS 4.0 VA:H) | Polynomial-time ReDoS in `matchPath` and `matchRoutes` trailing-slash handling; CPU exhaustion in the browser or on the server. All modes, including Declarative. GHSA range starts at 6.0.0 and lists no 6.x fix. Published 2026-12-01. | 7.18.3 / 8.3.1 (no 6.x fix listed) | https://github.com/advisories/GHSA-x8j4-g9rr-8j87 |
| CVE-2026-139999 / GHSA-8wpx-2pj4-ggvx | Moderate (CVSS 4.0 AC:H/AT:P/UI:P, VI:H) | Cross-scheme CSRF bypass in server-side Origin validation; exploitability depends on deployment, cookie configuration and use of server actions. Framework and unstable RSC modes; affected from 7.12.0. Published 2026-12-01. | 7.18.3 / 8.3.1 | https://github.com/advisories/GHSA-8wpx-2pj4-ggvx |
| CVE-2026-139994 / GHSA-mjj8-rxh9-q8f5 | Moderate (CVSS 3.1 UI:R/S:C, I:L) | XSS because `escapeHtml` was used for meta refresh HTML attributes when rendering redirects containing untrusted input. Unstable RSC Data / RSC Framework modes only; affected from 7.11.0. Published 2026-12-01. | 7.18.4 / 8.4.0 | https://github.com/advisories/GHSA-mjj8-rxh9-q8f5 |

## Security Posture Notes

- **2026-12-05 update.** The page maps 26 advisories. Since 2026-06, GitHub has published 19 more, most in Framework Mode server surfaces (manifest / route-discovery DoS, single-fetch and turbo-stream deserialization, CSRF on document requests) and in the unstable RSC APIs (redirect XSS, CSRF). Several are explicit follow-ups to incomplete fixes: CVE-2026-55685 and CVE-2026-139995 extend the CVE-2026-42342 manifest DoS; CVE-2026-53669 and CVE-2026-139997 bypass the CVE-2025-68470 and CVE-2026-40181 redirect normalization; CVE-2026-53663, GHSA-qwww-vcr4-c8h2 and CVE-2026-139999 extend the CVE-2026-22030 CSRF fix; CVE-2026-139996 is a second turbo-stream deserializer bug after CVE-2026-42211.
- **Fixes shipped before disclosure.** The six advisories published 2026-12-01 name fixed versions released 2026-08-28 to 2026-10-27 (7.18.3 to 7.18.5, 8.3.1 to 8.5.1). The current releases on npm (latest 8.5.3 and version-7 tag 7.18.7, both 2026-11-24) are at or past every fixed version on this page.
- **6.x gap.** The upstream `SECURITY.md` lists 6.x as supported, but four advisories (CVE-2026-53666, CVE-2026-53669, CVE-2026-139997, CVE-2026-139998) have GHSA ranges that start in 6.x and name only 7.x / 8.x fixes. The latest 6.x release is 6.30.6 (2026-08-18); its 6.30.5 changelog entry fixes double-slash normalization for `useNavigate`, but the GHSA records do not list it as a fix, so scanners will flag all 6.x installs for those four. CVE-2026-139998 (route-matching ReDoS) affects Declarative Mode too, so plain `<BrowserRouter>` apps on 6.x are in scope.
- **Mode sensitivity still matters.** Most records say Declarative Mode is not affected; many need Framework Mode, pre-rendering, SSR with lazy route discovery, or the unstable RSC APIs. Read each row's mode note before triaging.
- The upstream project publishes a security policy in `SECURITY.md` and routes reports through GitHub Security Advisories. Release notes give a public fix trail (`v7.5.2`, `v7.9.0`, `v7.9.6` / `v6.30.2`, `v7.12.0` for the earlier set).
- No CISA KEV entry for any react-router CVE (catalog 2026.12.04).
- No public proactive full-source audit was identified; evidence is advisory- and release-driven.

## Dependencies of Note

- `@remix-run/router` appears directly in at least one published advisory chain (`GHSA-2w69-qvjg-hvjx`) as a separately affected package, so downstream triage should not assume the entire risk picture is isolated to the top-level `react-router` package name.
- Several advisories specifically concern Framework Mode server-runtime behavior, so deployments using broader Remix / server-runtime packages may need coordinated upgrades rather than a narrow client-package bump. `@remix-run/server-runtime` is co-listed on CVE-2026-42342 and CVE-2026-53663 (fixed 2.17.5).
- Sibling packages with their own advisories, not mapped as rows here: `@react-router/node` CVE-2025-61686 / GHSA-9583-h5hc-x8cw (Critical, path traversal in `createFileSessionStorage()` with unsigned cookies, fixed 7.9.4; also `@remix-run/node` / `@remix-run/deno` 2.17.2) and `@react-router/express` CVE-2025-31137 / GHSA-4q56-crqp-v477 (High, URL spoofing through `Host` / `X-Forwarded-Host`, fixed 7.4.1; `@remix-run/express` 2.16.3).
- `turbo-stream` below 3.0.0 is co-listed on CVE-2026-34077.

## Open Questions

- Has anyone published a dedicated full-source security review of the React Router 7 server/runtime surfaces beyond the individual advisory disclosures?
- Which widely deployed Framework Mode patterns still leave applications exposed even after upgrading, especially around untrusted redirect targets and SSR metadata generation?
- Should related packages such as `@remix-run/router`, `@react-router/node` and `@react-router/express` receive separate KB pages to avoid flattening package-boundary details into this page?
- Does 6.30.5 or 6.30.6 actually fix CVE-2026-53669 or CVE-2026-139997 for 6.x users? The GHSA ranges list no 6.x fix; confirm with upstream and watch for range updates.
- Current weekly downloads (api.npmjs.org blocked on 2026-12-05).

## Related Pages

- [[npm/index]]
- [[npm/next-intl]]
- [[npm/express]]

---
*Last updated: 2026-12-05 | Sources: 37 (26 GHSA records plus 2 sibling-package GHSA records from github/advisory-database, npm registry metadata, upstream CHANGELOG.md on `main` and `v6`, upstream SECURITY.md, earlier 2026-04-23 sources: OSV.dev records, CVE records, release notes, npm downloads API)*
