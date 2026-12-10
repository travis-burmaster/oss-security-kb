# django-cms (Python)

**Registry:** PyPI
**Weekly Downloads:** unknown (pypistats.org is blocked in this environment; not fetched 2026-12-10)
**Repository:** https://github.com/django-cms/django-cms
**Security Contact:** security@django-cms.org
**Disclosure Policy:** https://github.com/django-cms/django-cms/blob/main/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-10 | nightly advisory review | All GitHub-reviewed advisories for PyPI `django-cms` (2015 to 2026-12-09) | public-source curation (GitHub Advisory Database clone, PyPI JSON metadata, upstream SECURITY.md) | 21 advisories mapped (4 High, 16 Moderate, 1 Low); 11 published 2026-12-08 / 12-09 | [GitHub Advisory Database](https://github.com/advisories?query=django-cms) |

*No independent source audits on record.*

## Known Vulnerabilities

Severities are GitHub's ratings. Most 2026 records need an authenticated staff account, and many apply only when delegated page permissions are on (`CMS_PERMISSION = True`). Ten of the eleven December 2026 records have no CVE ID yet. Latest releases at time of writing: 5.1.3 (2026-09-23) and 5.0.13 (2026-09-24), per PyPI.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2015-5081 / GHSA-2pqc-gv8q-pvqv | High (CVSS 3.0, UI:R) | Cross-site request forgery lets a remote attacker make privileged users perform actions. | 3.0.14, 3.1.1 | [GHSA-2pqc-gv8q-pvqv](https://github.com/advisories/GHSA-2pqc-gv8q-pvqv) |
| CVE-2021-44649 / GHSA-hx7c-qpfq-xcrp | Moderate (CVSS 3.1, PR:L/UI:R) | XSS through an unvalidated `plugin_type` parameter in the invalid-plugin error message. | 3.4.7, 3.5.4, 3.6.1, 3.7.4 | [GHSA-hx7c-qpfq-xcrp](https://github.com/advisories/GHSA-hx7c-qpfq-xcrp) |
| CVE-2024-11319 / GHSA-gv5h-5655-h4mv | Moderate (CVSS 3.1, PR:H) | Cross-site scripting in 3.11.7, 3.11.8, 4.1.2 and 4.1.3. Published 2024-11-18. | 3.11.9, 4.1.4 | [GHSA-gv5h-5655-h4mv](https://github.com/advisories/GHSA-gv5h-5655-h4mv) |
| CVE-2026-54622 / GHSA-4xfr-4p46-gc6p | Moderate (CVSS 3.1, PR:L, C:H) | Clipboard copy paths of `copy_plugins` skip source-side authorization, so a staff user can copy and read plugins from placeholders they have no permission on. Published 2026-08-20. | 5.0.8 | [GHSA-4xfr-4p46-gc6p](https://github.com/advisories/GHSA-4xfr-4p46-gc6p) |
| CVE-2026-54624 / GHSA-vgxm-h9gx-h9w7 | Moderate (CVSS 3.1, PR:L, C:H) | Structure-board endpoint renders a page's plugin structure without checking page-view permission. Published 2026-08-20. | 5.0.8 | [GHSA-vgxm-h9gx-h9w7](https://github.com/advisories/GHSA-vgxm-h9gx-h9w7) |
| CVE-2026-54623 / GHSA-8jj7-4v57-frf5 | High (CVSS 3.1, PR:L, A:H) | `move_plugin` allows reparenting a plugin under its own descendant; the resulting cycle makes recursive tree queries loop and stalls workers (DoS). Published 2026-08-24. | 5.0.8 | [GHSA-8jj7-4v57-frf5](https://github.com/advisories/GHSA-8jj7-4v57-frf5) |
| CVE-2026-54625 / GHSA-fwjf-m4qw-9f2x | Moderate (CVSS 3.1, PR:N/AC:H) | Page cache key ignores plugin-declared `Vary` headers, so one visitor's variant is served to others (disclosure and cache poisoning). Published 2026-08-24. | 5.0.8 | [GHSA-fwjf-m4qw-9f2x](https://github.com/advisories/GHSA-fwjf-m4qw-9f2x) |
| CVE-2026-63003 / GHSA-6x92-6vx4-5fwr | Moderate (CVSS 3.1, PR:L, C:H) | Page *Duplicate* checks only add permission, not access to the source page, so a staff user can read any page's content, including on other sites. Published 2026-08-20. | 5.0.9 | [GHSA-6x92-6vx4-5fwr](https://github.com/advisories/GHSA-6x92-6vx4-5fwr) |
| CVE-2026-61663 / GHSA-8qj2-c6q4-f399 | Moderate (CVSS 3.1, PR:L, C:L) | Structure endpoint has no object-level authorization for non-`PageContent` frontend-editable objects. Published 2026-08-20. | 5.0.9 | [GHSA-8qj2-c6q4-f399](https://github.com/advisories/GHSA-8qj2-c6q4-f399) |
| CVE-2026-75526 / GHSA-hvq6-2r72-p2x7 | Moderate (CVSS 3.1, PR:L/UI:R) | Stored XSS in the edit-mode plugin rendering-exception block. Affects 5.0.8 only. Published 2026-08-20. | 5.0.9 | [GHSA-hvq6-2r72-p2x7](https://github.com/advisories/GHSA-hvq6-2r72-p2x7) |
| GHSA-vwcw-r26r-22cc (no CVE) | High (CVSS 3.1 PR:H, C:H/I:H/A:H) | With `CMS_PERMISSION = True`, a delegated administrator with user-management rights can change a superuser's password through the "Users (page)" admin and log in as that superuser. Affects 3.0 onward. Published 2026-12-09. | 5.0.10, 5.1.1 | [GHSA-vwcw-r26r-22cc](https://github.com/advisories/GHSA-vwcw-r26r-22cc) |
| CVE-2026-137007 / GHSA-x6qc-fv74-f8r2 | Moderate (CVSS 3.1, PR:L, C:H) | `move_plugin` paste (`move_a_copy`) copies any plugin into a placeholder the requester controls without checking the source placeholder; a second instance of the GHSA-4xfr-4p46-gc6p class. Published 2026-12-08. | 5.0.10, 5.1.1 | [GHSA-x6qc-fv74-f8r2](https://github.com/advisories/GHSA-x6qc-fv74-f8r2) |
| GHSA-8rrx-5c4m-whxc (no CVE) | Moderate (CVSS 3.1, PR:L, C:H) | `render_object_preview` / `render_object_edit` have no object-level authorization for non-`PageContent` objects, so any active staff user, even one with no permissions, can read their plugin content by enumerating integer IDs. Affects 4.0.0 onward. Published 2026-12-09. | 5.0.11, 5.1.2 | [GHSA-8rrx-5c4m-whxc](https://github.com/advisories/GHSA-8rrx-5c4m-whxc) |
| GHSA-79vf-xh44-8cpm (no CVE) | High (CVSS 3.1, PR:L, C:H/I:L) | `move-plugin` paste and cut paths resolve the client-supplied `plugin_parent` without scoping it to the target placeholder, so a staff user who can edit one placeholder can read any plugin's rendered content and corrupt the plugin tree. Affects 5.0.0a1 onward. Published 2026-12-09. | 5.0.12, 5.1.3 | [GHSA-79vf-xh44-8cpm](https://github.com/advisories/GHSA-79vf-xh44-8cpm) |
| GHSA-cx9c-3cc5-gg94 (no CVE) | Moderate (CVSS 3.1, PR:H, I:H) | With `CMS_PERMISSION = True`, a delegate holding only `can_change_permissions` can use *Page global permissions* to grant themselves or others site-wide rights they do not hold (publish, delete, move, advanced settings). Published 2026-12-09. | 5.0.12, 5.1.3 | [GHSA-cx9c-3cc5-gg94](https://github.com/advisories/GHSA-cx9c-3cc5-gg94) |
| GHSA-g52p-phr3-hvx9 (no CVE) | Moderate (CVSS 3.1, PR:L, I:L) | Add-page checks permission against the `parent_page` query-string value but creates the page under the POST-body parent, so a staff user confined to one branch can add pages anywhere, including the root. Published 2026-12-09. | 5.0.12, 5.1.3 | [GHSA-g52p-phr3-hvx9](https://github.com/advisories/GHSA-g52p-phr3-hvx9) |
| GHSA-976q-w6ch-6w82 (no CVE) | Moderate (CVSS 3.1, PR:L, C:H) | With `CMS_PERMISSION = True`, page-tree copy, duplicate and move drop view restrictions and authorize only the subtree root, so view-restricted pages can become readable by anonymous visitors. Published 2026-12-08. | 5.0.12, 5.1.3 | [GHSA-976q-w6ch-6w82](https://github.com/advisories/GHSA-976q-w6ch-6w82) |
| GHSA-ppqv-h89f-6q9p (no CVE) | Moderate (CVSS 3.1, PR:L, I:L) | Page-creation wizard accepts an origin page from another Django site and attaches the new page to a parent there, crossing the site permission boundary. Published 2026-12-08. | 5.0.12, 5.1.3 | [GHSA-ppqv-h89f-6q9p](https://github.com/advisories/GHSA-ppqv-h89f-6q9p) |
| GHSA-7fqg-chmv-c89g (no CVE) | Low (CVSS 3.1, AC:H/PR:L, C:L) | Add-page *Page type* field accepts any page type on any site, copying restricted content into a new unrestricted page; the add-page counterpart of GHSA-6x92-6vx4-5fwr. Published 2026-12-08. | 5.0.12, 5.1.3 | [GHSA-7fqg-chmv-c89g](https://github.com/advisories/GHSA-7fqg-chmv-c89g) |
| GHSA-mgv8-5r6j-2gjq (no CVE) | Moderate (CVSS 3.1, PR:L/UI:R, S:C) | Stored XSS: a page editor's *Overwrite URL* value renders unescaped on the page delete confirmation screen, letting an editor escalate to administrator. Present in every 5.0.x and 5.1.x release before the fix. Published 2026-12-09. | 5.0.13, 5.1.3 | [GHSA-mgv8-5r6j-2gjq](https://github.com/advisories/GHSA-mgv8-5r6j-2gjq) |
| GHSA-m7hp-ffpv-6jhv (no CVE) | Moderate (CVSS 3.1, PR:L, C:L) | On multi-site installs with `CMS_PERMISSION = True`, the per-user permission cache key omits the site, so page titles, slugs and tree structure of other sites leak to users with no rights there. GHSA lists 4.0.0 through 5.1.3 as affected with no fixed release; a fix commit (450c700) is referenced. Published 2026-12-08. | none released (last affected 5.1.3) | [GHSA-m7hp-ffpv-6jhv](https://github.com/advisories/GHSA-m7hp-ffpv-6jhv) |

*Full advisory list: https://github.com/advisories?query=django-cms*

## Security Posture Notes

- The 2026 records cluster in three areas: plugin copy / move / paste endpoints that check only the target placeholder (four records, including two follow-ups to incomplete 5.0.8 fixes), page-tree and add-page flows that skip source or parent authorization, and the delegated-permission model (`CMS_PERMISSION = True`) failing to keep delegates from escalating, up to superuser takeover (GHSA-vwcw-r26r-22cc).
- Nearly all need an authenticated staff account. The risk is highest for multi-site or multi-team installs that rely on delegated page permissions to separate editors.
- 5.1.3 / 5.0.13 clear every mapped advisory except GHSA-m7hp-ffpv-6jhv, which has no fixed release as of 2026-12-10. 4.1.x (latest 4.1.11, 2026-05-05) and 3.11.x (latest 3.11.11) received no fixes for the 2026 batch; GHSA ranges for several records start at 0, 3.0 or 4.0.0, so those lines remain affected.
- No django-cms entry in CISA KEV (catalog 2026.12.08).

## Dependencies of Note

- Built on Django; see [[python/django]] for framework advisories, including the 2026-12-02 security release.

## Open Questions

- When will a release ship the GHSA-m7hp-ffpv-6jhv cache-key fix, and will CVE IDs be assigned to the ten December records that have none?
- Does the django CMS Association plan any 4.1.x backports for the 2026 access-control fixes?

## Related Pages

- [[python/django]]
- [[python/index]]

---
*Last updated: 2026-12-10 | Sources: 23 (21 GHSA records, PyPI JSON metadata, upstream SECURITY.md)*
