# Nu Html Checker / vnu (Maven, also npm `vnu-jar`)

**Registry:** Maven Central (`nu.validator:validator`); also npm (`vnu-jar`), GitHub release `vnu.jar` / `vnu.war`, and a Docker image
**Weekly Downloads:** unknown (as of 2026-12-30; Maven Central does not publish per-artifact counts and api.npmjs.org is blocked from this environment)
**Repository:** https://github.com/validator/validator
**Security Contact:** GitHub Security Advisories on https://github.com/validator/validator (no SECURITY.md found in the default branch on 2026-12-30)
**Disclosure Policy:** https://github.com/validator/validator/security/advisories
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-30 | OSS Security KB (nightly pass) | public advisory database mapping | sparse clone of github/advisory-database (current to 2026-12-30 03:36 UTC), `gh api` code search, CVEProject/cvelistV5 records, CISA KEV catalog 2026.12.29, npm registry and Maven Central metadata, upstream README | 2 GitHub-reviewed records (1 Critical, **CISA KEV 2026-12-29**; 1 Moderate SSRF); 26.12.22 fixes the KEV entry, the SSRF record lists no fix | [GitHub Advisory Database](https://github.com/advisories?query=vnu-jar) |
| 2026-01-16 | Fluid Attacks | checker web service URL fetching | researcher disclosure (CVE CNA) | SSRF restriction bypass (CVE-2025-15104) | [CVE-2025-15104](https://nvd.nist.gov/vuln/detail/CVE-2025-15104) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-161211 / GHSA-h42g-x9f9-rgvr | Critical (CVSS 3.1 9.8) | **CISA KEV, added 2026-12-29 (due 2027-01-01); CISA SSVC Exploitation: active.** When the checker runs as a web service (`nu.validator.servlet.Main`, `vnu.war` or the Docker image), the `schema` and `preset` request parameters accepted arbitrary schema URLs, `data:` URLs included. A request-supplied Schematron schema is compiled to XSLT and run by the bundled Saxon 9.1, whose reflexive Java extension functions let an unauthenticated request call `java.lang.Runtime.exec()`; `unparsed-text()` also reads local files. With the Maven artifact and its declared Saxon-HE, the Java calls are refused but local file reads still work. The CLI is affected only if a service passes untrusted schema URLs to it or to `SimpleDocumentValidator`. The fix accepts only preloaded schemas, drops Schematron support from the bundled jing, and stops bundling Saxon. Published 2026-12-28. | 26.12.22 (npm `vnu-jar`, GitHub release, Maven Central `nu.validator:validator`) | [GHSA-h42g-x9f9-rgvr](https://github.com/advisories/GHSA-h42g-x9f9-rgvr), [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-161211), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-161211) |
| CVE-2025-15104 / GHSA-fccg-7w3p-w66f | Moderate (CVSS 4.0 6.9) | SSRF: the checker's hostname-based blocks on `localhost` / `127.0.0.1` can be bypassed with DNS rebinding or domains that resolve to loopback, so a remote user can make the service request internal HTTP(S) resources. Reported by Fluid Attacks against commit 23f090a; CISA SSVC Exploitation: poc. Published 2026-01-16. | none listed (GHSA marks `last_affected` 26.1.11 for both `vnu-jar` and `nu.validator:validator`; no fixed version named) | [GHSA-fccg-7w3p-w66f](https://github.com/advisories/GHSA-fccg-7w3p-w66f), [CVE-2025-15104](https://nvd.nist.gov/vuln/detail/CVE-2025-15104) |

## Security Posture Notes

- The Nu Html Checker is the HTML / CSS / SVG conformance checker behind validator.w3.org/nu. It ships as `vnu.jar` (CLI and standalone server), `vnu.war`, a Docker image, the `vnu-jar` npm package (which bundles the jar) and the `nu.validator:validator` Maven artifact. The project uses date-based versions (`YY.M.D`) and tells users that only the release named "latest" is production-ready.
- **KEV exposure is the self-hosted web service.** CVE-2026-161211 needs the checker to accept HTTP requests from an attacker. Teams that run their own checker instance (for CI, docs tooling or an internal validation service) should upgrade to 26.12.22 or later, or block any `schema` / `preset` value not in the presets file at a reverse proxy, covering `multipart/form-data` POST bodies as well as query strings. The upstream advisory says to treat a service that was reachable this way as possibly compromised and to rotate every credential the checker's user could read.
- **Range metadata differs by source.** The GitHub record lists npm `vnu-jar` fixed in 26.12.22 but lists Maven `nu.validator:validator` only as `last_affected` 26.12.12, because the advisory text said the fix was not yet on Maven Central. The GitHub CNA's CVE record lists all three products as affected below 26.12.22, and Maven Central metadata checked 2026-12-30 shows 26.12.22 as the latest release (lastUpdated 2026-12-22 11:28 UTC). Treat 26.12.22 as the fixed version on both registries.
- **Saxon removed.** From 26.12.22 Saxon is neither bundled nor declared as a Maven dependency, and the CLI's `--schema` option no longer takes Schematron schemas. Projects that relied on Schematron validation through vnu need another route.
- **SSRF by design.** The checker fetches arbitrary URLs to check documents. CVE-2025-15104 has no listed fix, and the KEV advisory says a checker "shouldn't be able to reach internal services at all", so network egress controls are the practical mitigation for self-hosted instances.
- npm `latest` is 26.12.22 (published 2026-12-22 09:44 UTC). The npm `next` dist-tag still points to 21.7.12.

## Dependencies of Note

- Saxon 9.1 (bundled in releases before 26.12.22), whose reflexive Java extension functions made the CVE-2026-161211 RCE possible; removed in 26.12.22.
- jing (bundled RELAX NG / Schematron validator); Schematron support removed in 26.12.22.

## Open Questions

- Which public or vendor-hosted checker instances were exposed before 26.12.22, and does CISA's exploitation evidence name a campaign? (KEV lists ransomware use as Unknown.)
- Will GitHub update the Maven range in GHSA-h42g-x9f9-rgvr to `fixed: 26.12.22` now that the release is on Maven Central?
- Does any release fix CVE-2025-15104, or is the SSRF left to deployment controls?
- npm weekly downloads for `vnu-jar` (api.npmjs.org blocked here).

## Related Pages

- [[maven/index]]
- [[npm/index]]

---
*Last updated: 2026-12-30 | Sources: 9 (GHSA-h42g-x9f9-rgvr, GHSA-fccg-7w3p-w66f, cvelistV5 CVE-2026-161211 and CVE-2025-15104 records with CISA ADP, CISA KEV catalog 2026.12.29, npm registry metadata for `vnu-jar`, Maven Central `maven-metadata.xml`, upstream README, `git ls-remote` tags)*
