# mongodb (npm)

**Registry:** npm
**Weekly Downloads:** unknown (api.npmjs.org blocked on 2026-12-09)
**Repository:** https://github.com/mongodb/node-mongodb-native
**Security Contact:** https://github.com/mongodb/node-mongodb-native/security/advisories
**Disclosure Policy:** GitHub Security Advisories (https://github.com/mongodb/node-mongodb-native/security/advisories); no repository-root `SECURITY.md` found on 2026-12-09
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-09 | nightly advisory review | all GitHub-reviewed advisories for npm `mongodb` (official MongoDB Node.js driver) | public-source curation (GitHub Advisory Database clone current to 2026-12-09 00:56 UTC, npm registry metadata, CISA KEV 2026.12.08) | 4 advisories mapped (1 Critical, 2 High, 1 Moderate), including two published 2026-12-08 | [GHSA records](https://github.com/advisories?query=ecosystem%3Anpm+mongodb) |

*No independent audits on record.*

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-126837 / GHSA-qmhq-mh7j-xr7c | Critical | With a `mongodb+srv://` connection string, a crafted SRV record `target` (for example a name containing `/` that still ends in the expected parent domain) passes the same-domain check, and the driver connects to an attacker-controlled host. TLS does not help because the certificate is checked against the redirected host. Requires control of the DNS responses the driver receives; `mongodb://` host lists are not affected. Published 2026-12-08. | 7.8.0 (affects 3.3.3 to <7.8.0; GHSA lists no 4.x, 5.x or 6.x fix) | [GHSA](https://github.com/advisories/GHSA-qmhq-mh7j-xr7c) |
| CVE-2026-119179 / GHSA-77w5-j825-v4qm | High | When the experimental `timeoutMS` (Client-Side Operation Timeout) fires after a write was already sent, the driver returned the connection to the pool with the server's reply unread, so the next operation on that connection received the previous operation's reply with no error. In a multi-user application this can expose one user's data to another. Applications that never set `timeoutMS` are not affected. In the fixed versions `timeoutMS` is deprecated and ignored. Published 2026-12-08. | 6.22.0 / 7.8.0 (affects 6.11.0 to <6.22.0 and 7.0.0 to <7.8.0) | [GHSA](https://github.com/advisories/GHSA-77w5-j825-v4qm) |
| CVE-2021-32050 / GHSA-vxvm-qww3-2fh7 | Moderate | The driver could publish command-monitoring events containing authentication-related data to an application's command listener (not enabled by default), which the application might then log. | 3.6.10 / 4.17.0 / 5.8.0 | [GHSA](https://github.com/advisories/GHSA-vxvm-qww3-2fh7) |
| GHSA-mh5c-679w-hh4r (no CVE) | High | An uncaught exception on an invalid collection name when the database does not exist crashed the application (DoS). | 3.1.13 | [GHSA](https://github.com/advisories/GHSA-mh5c-679w-hh4r) |

*Full advisory list: https://github.com/advisories?query=ecosystem%3Anpm+mongodb*

## Security Posture Notes

- `mongodb` is the official MongoDB driver for Node.js and is the transport under `mongoose` and many other ODMs, so driver advisories reach far more applications than the package's own direct-dependency count suggests.
- **SRV redirect (CVE-2026-126837) is fixed only in 7.8.0.** The GHSA range is 3.3.3 to <7.8.0 with no backport, so the current `6x` dist-tag release (6.22.0, 2026-11-03), `5x` (5.9.2) and `4x` (4.17.2) all remain affected according to the advisory. The only workaround the advisory gives is a `mongodb://` connection string with an explicit host list. Atlas connection strings use `mongodb+srv://` by default, so most hosted-MongoDB users are in scope; exploitation needs DNS control (resolver poisoning, a compromised resolver or an on-path attacker).
- **`timeoutMS` reply mix-up (CVE-2026-119179)** affects only applications that opted in to the experimental Client-Side Operation Timeout. The fix removes the feature's effect instead of repairing it: in 6.22.0 and 7.8.0 `timeoutMS` is deprecated and does nothing, so applications that relied on it for deadline enforcement lose that behavior on upgrade.
- 7.8.0 was published 2026-10-30 and 6.22.0 on 2026-11-03, about five weeks before the advisories were published on 2026-12-08. The latest release on 2026-12-09 is 7.10.0 (2026-12-03), which requires Node.js >=20.19.0; the 6.x line supports Node.js >=16.20.1.
- No `mongodb` driver CVE is in CISA KEV (catalog 2026.12.08).

## Dependencies of Note

- `bson` and `mongodb-connection-string-url` are the driver's core runtime dependencies; neither is mapped in this KB.
- Downstream: [[npm/mongoose]] depends on this driver. The latest mongoose release on each line (all published 2026-12-08) pins: 9.13.3 `mongodb ~7.9` (fixed for both 2026 advisories); 8.24.13 `~6.20.0` (inside the affected range for both, since the `timeoutMS` fix is in 6.22.0 and the SRV fix only in 7.8.0); 7.8.15 `5.9.2` and 6.13.14 `4.17.2` (affected by the SRV advisory). Mongoose 8.x and earlier therefore cannot reach an SRV-fixed driver without overriding the pinned range.

## Open Questions

- Will mongoose 8.x widen its `mongodb ~6.20.0` pin to pick up 6.22.0, and is forcing a newer driver under mongoose 8.x supported?
- Will MongoDB backport the SRV validation fix to 6.x, given that 6.22.0 shipped the `timeoutMS` fix but not the SRV fix?
- Do other official MongoDB drivers share the SRV target validation flaw? Only the Node.js record was reviewed.

## Related Pages

- [[npm/mongoose]]
- [[npm/index]]

---
*Last updated: 2026-12-09 | Sources: 4 (GitHub Advisory Database records via github/advisory-database clone, npm registry metadata for mongodb and mongoose, CISA KEV catalog 2026.12.08, upstream repository SECURITY.md check)*
*Auditor contact: [@travis-burmaster](https://github.com/travis-burmaster)*
