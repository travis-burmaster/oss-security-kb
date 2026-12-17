# github.com/grafana/grafana (Go)

**Registry:** pkg.go.dev
**Weekly Downloads:** unknown (as of 2026-12-17); Grafana ships mainly as binary releases and container images, so Go module import counts understate deployment
**Repository:** https://github.com/grafana/grafana
**Security Contact:** none confirmed in this pass (grafana.com was unreachable; the repository has no SECURITY.md at `main` or `.github/`)
**Disclosure Policy:** none confirmed in this pass; Grafana publishes per-CVE advisories under grafana.com/security/security-advisories/ (cited by CISA KEV, not fetched)
**Current Status:** advisory-mapped (partial: CISA KEV entries, the May 2025 security release, and the 2026 GitHub-reviewed records; see Open Questions)

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|

*No audits on record.*

## Known Vulnerabilities

### CISA KEV entries and the May 2025 security release

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2025-4123 / GHSA-q53q-gxq9-mgrj | High (CNA CVSS 3.1 7.6) | Cross-site scripting from a client path traversal plus open redirect: a victim is sent to an attacker-hosted frontend plugin that runs arbitrary JavaScript. No editor permission is needed, and anonymous access makes it unauthenticated. With the Image Renderer plugin installed, the open redirect gives full-read SSRF. The default CSP `connect-src` blocks the XSS. **CISA KEV (added 2026-12-16, due 2026-12-30); CISA SSVC Exploitation: active** | 10.4.18+security-01, 11.2.9+security-01, 11.3.6+security-01, 11.4.4+security-01, 11.5.4+security-01, 11.6.1+security-01, 12.0.0+security-01; also 10.4.19, 11.2.10, 11.3.7, 11.4.5, 11.5.5, 11.6.2, 12.0.1 | [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/4xxx/CVE-2025-4123.json) · [GHSA-q53q-gxq9-mgrj](https://github.com/advisories/GHSA-q53q-gxq9-mgrj) · Grafana CHANGELOG.md |
| CVE-2025-3580 | Medium (CNA CVSS 3.1 5.5) | Access control: an Organization administrator can permanently delete the Server administrator account through `DELETE /api/org/users/`; deleting the only Server admin leaves the instance unmanageable. Same release as CVE-2025-4123 | 10.4.19, 11.2.10, 11.3.7, 11.4.5, 11.5.5, 11.6.2, 12.0.1 | [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/3xxx/CVE-2025-3580.json) · Grafana CHANGELOG.md |
| CVE-2021-43798 / GHSA-8pjx-jj86-j47p | High (CNA CVSS 3.1 7.5) | Directory traversal through `/public/plugins/<plugin-id>/` reads local files without authentication; 8.0.0-beta1 through 8.3.0. Grafana Cloud was never affected. **CISA KEV (added 2025-10-09, due 2025-10-30)** | 8.0.7, 8.1.8, 8.2.7, 8.3.1 | [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2021/43xxx/CVE-2021-43798.json) · repository advisory GHSA-8pjx-jj86-j47p (cited by the CVE record) |
| CVE-2021-39226 / GHSA-69j6-29vr-p3j9 | Critical (CNA CVSS 3.1 9.8); GHSA High | Snapshot authentication bypass: literal paths `/dashboard/snapshot/:key` and `/api/snapshots/:key` return the snapshot with the lowest database key; with `public_mode` on, unauthenticated users can also delete it. **CISA KEV (added 2022-08-25)** | 7.5.11, 8.1.6 | [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2021/39xxx/CVE-2021-39226.json) · [GHSA-69j6-29vr-p3j9](https://github.com/advisories/GHSA-69j6-29vr-p3j9) |

### GitHub-reviewed advisories published in 2026

Severity is GitHub's. Most of these records give the fix only as a Go pseudo-version, so "Fixed in" names a Grafana release only where Grafana's own `CHANGELOG.md` (on `main`, fetched 2026-12-17) or the GHSA range names one. "Release not confirmed" means neither source names one.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-42127 / GHSA-3w66-95m3-8jxg | High (CVSS 3.1 7.5) | Pre-authentication denial of service in the public dashboard query handler | Release not confirmed (GHSA pseudo-version 2026-06-16) | [GHSA-3w66-95m3-8jxg](https://github.com/advisories/GHSA-3w66-95m3-8jxg) |
| CVE-2026-42129 / GHSA-f74p-cwhp-x2wx | High (CVSS 3.1 7.7) | Path traversal in the Loki data source plugin's `callResource` handler | Release not confirmed (GHSA pseudo-version 2026-06-16) | [GHSA-f74p-cwhp-x2wx](https://github.com/advisories/GHSA-f74p-cwhp-x2wx) |
| CVE-2026-9029 / GHSA-9g84-39mm-q4p3 | High (CVSS 3.1 7.3) | Geomap panel XYZ tile layer applies sanitization before interpolation (ordering bug) | Release not confirmed (GHSA pseudo-version 2026-06-16) | [GHSA-9g84-39mm-q4p3](https://github.com/advisories/GHSA-9g84-39mm-q4p3) |
| CVE-2026-10601 / GHSA-9493-h4f5-633x | Moderate | Path traversal in the Tempo and Loki data source plugins | Release not confirmed (GHSA pseudo-version 2026-06-16) | [GHSA-9493-h4f5-633x](https://github.com/advisories/GHSA-9493-h4f5-633x) |
| CVE-2026-33380 / GHSA-gxcp-jjxh-rwp4 | Moderate | SQL Expressions can read files from disk | 11.6.14+security-04, 12.2.8+security-04, 12.3.6+security-04, 12.4.3+security-02, 13.0.1+security-01 | [GHSA-gxcp-jjxh-rwp4](https://github.com/advisories/GHSA-gxcp-jjxh-rwp4) · Grafana CHANGELOG.md |
| CVE-2026-33381 / GHSA-wfhv-mj62-f5xh | Moderate | Users can still generate service account tokens after their permissions are removed | 11.6.14+security-04, 12.2.8+security-04, 12.3.6+security-04, 12.4.3+security-02, 13.0.1+security-01 | [GHSA-wfhv-mj62-f5xh](https://github.com/advisories/GHSA-wfhv-mj62-f5xh) · Grafana CHANGELOG.md |
| CVE-2026-27877 / GHSA-3q27-7qjq-p9c5 | Moderate | Public dashboards disclose all direct-mode data sources | 11.6.14, 12.1.10, 12.2.8, 12.3.6, 12.4.2, 13.0.0 | [GHSA-3q27-7qjq-p9c5](https://github.com/advisories/GHSA-3q27-7qjq-p9c5) · Grafana CHANGELOG.md |
| CVE-2026-21724 / GHSA-7g92-g4vh-hp84 | Moderate | Authorization bypass lets Editor-role users change protected webhook URLs | Release not confirmed (GHSA pseudo-version 2026-03-23) | [GHSA-7g92-g4vh-hp84](https://github.com/advisories/GHSA-7g92-g4vh-hp84) |
| CVE-2025-41117 / GHSA-cqp7-wf4c-3xgc | Moderate | Cross-site scripting (published by GitHub 2026-02-12) | 12.2.5, 12.3.3 (GHSA); CHANGELOG also names 12.2.4+security-01, 12.3.2+security-01 | [GHSA-cqp7-wf4c-3xgc](https://github.com/advisories/GHSA-cqp7-wf4c-3xgc) · Grafana CHANGELOG.md |
| CVE-2026-21727 / GHSA-p5x9-j974-rpfp | Low | Legacy correlations allow cross-tenant disclosure and deletion | Release not confirmed (GHSA pseudo-version 2026-01-27) | [GHSA-p5x9-j974-rpfp](https://github.com/advisories/GHSA-p5x9-j974-rpfp) |

## Security Posture Notes

- **2026-12-17 (new page):** CISA added CVE-2025-4123 to the KEV catalog on 2026-12-16 (due 2026-12-30), and CISA's ADP container on the CVE record sets SSVC "Exploitation: active". It is Grafana's third KEV entry, after CVE-2021-39226 (snapshot auth bypass, 2022) and CVE-2021-43798 (plugin path traversal, added 2025-10-09). All three are unauthenticated or near-unauthenticated web-facing bugs. Internet-exposed Grafana instances with anonymous access enabled are the highest-risk population for CVE-2025-4123.
- Grafana ships fixes two ways: `+security-NN` builds on existing releases (for example `12.0.0+security-01`, confirmed as git tags in grafana/grafana) and the next patch release (for example 12.0.1). Version scanners that ignore build metadata can report `+security` builds as still vulnerable.
- Grafana's `CHANGELOG.md` names 56 distinct CVE-2026 IDs, mostly as one-line "Security: Fix CVE-…" entries across the 11.6 to 13.4 lines. Only a handful have GitHub-reviewed advisory records, so the GitHub Advisory Database is not a complete source for Grafana. The current release is 13.4.0 (2026-12-08), which fixes CVE-2026-88965 (also fixed in 12.4.17, 13.0.15, 13.1.12, 13.2.8 and 13.3.3).
- GitHub's 2026 Grafana records mostly encode the fix as a Go pseudo-version on the module. Use the CHANGELOG or Grafana's advisory pages to map those to a release line.
- CVE-2026-11769 (GHSA-fcw4-wwqm-m8cf) affects the separate `github.com/grafana/grafana-operator` module (namespace admin to cluster admin), fixed in operator v5.24.0. It is not a Grafana server issue and is not a row here.

## Dependencies of Note

- Grafana Image Renderer plugin: turns the CVE-2025-4123 open redirect into full-read SSRF when installed.
- Data source plugins (Loki, Tempo) appear repeatedly in 2026 path-traversal records (CVE-2026-42129, CVE-2026-10601).

## Open Questions

- Map the CVE-2026 IDs that Grafana's CHANGELOG names but that have no GitHub-reviewed record (for example CVE-2026-88965, CVE-2026-111006, CVE-2026-107561, CVE-2026-17183), using cvelistV5 CNA records for severity and affected ranges.
- Confirm release-line fixed versions for the 2026 GHSA records marked "release not confirmed" (for example from Grafana's per-CVE advisory pages, if reachable).
- Confirm Grafana's security contact and disclosure policy from a primary source; grafana.com was blocked in this environment.
- Check whether any 2026 Grafana CVE is added to CISA KEV.

## Related Pages

- [[kubernetes/prometheus]]
- [[kubernetes/argo-cd]]
- [[go/index]]

---
*Last updated: 2026-12-17 | Sources: 18 (CVEProject/cvelistV5 records for CVE-2025-4123, CVE-2025-3580, CVE-2021-43798, CVE-2021-39226; 12 GHSA records from github/advisory-database; grafana/grafana CHANGELOG.md and release tags; CISA KEV catalog 2026.12.16)*
