# mongoose (npm)

**Registry:** npm
**Weekly Downloads:** unknown (api.npmjs.org blocked on 2026-09-07 and 2026-12-05)
**Repository:** https://github.com/Automattic/mongoose
**Security Contact:** https://github.com/Automattic/mongoose/security/advisories
**Disclosure Policy:** GitHub Security Advisories (https://github.com/Automattic/mongoose/security/advisories)
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-05 | oss-security-kb advisory-review pass | package advisory update | public-source curation (GitHub Advisory Database records via a sparse clone of github/advisory-database, npm registry metadata) | Added 8 advisories published 2026-11-10 to 2026-12-04 (1 Critical, 3 High, 3 Moderate, 1 Low); page now maps 17. Not an audit. | [GHSA list](https://github.com/advisories?query=mongoose) |

*No independent security audits on record.*

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| GHSA-r5xw-q988-826m | Moderate (CVSS 3.1 AV:L/AC:H) | Remote memory exposure: saving a numeric value to a Buffer-type field allocates uninitialized memory and persists it to the database | 3.8.39, 4.3.6 | [GHSA](https://github.com/advisories/GHSA-r5xw-q988-826m) |
| CVE-2019-17426 / GHSA-8687-vv9j-hgph | Critical (CVSS 9.x AV:N/AC:L) | `_bsontype` attribute bypass: Mongoose fails to validate query objects containing a `_bsontype` field, enabling access-control bypass in applications relying on Mongoose filter validation against older BSON parsers | 4.13.21, 5.7.5 | [GHSA](https://github.com/advisories/GHSA-8687-vv9j-hgph) |
| CVE-2022-2564 / GHSA-f825-f98c-gj3g | High (CVSS AV:N/AC:H) | Schema.path() prototype pollution: `indexOf()` called on array inputs rather than strings enables bypass of the `__proto__` guard, allowing `Object.prototype` manipulation and potential DoS | 5.13.15, 6.4.6 | [GHSA](https://github.com/advisories/GHSA-f825-f98c-gj3g) |
| CVE-2022-24304 / GHSA-h8hf-x3f4-xwgp | Critical (CVSS 9.8 AV:N/AC:L) | Schema.path() prototype pollution: `Schema._getSchema/path` getter allows `__proto__`-prefixed paths to pollute `Object.prototype`; in Express and EJS environments could enable RCE | 5.13.15, 6.4.6 | [GHSA](https://github.com/advisories/GHSA-h8hf-x3f4-xwgp) |
| CVE-2023-3696 / GHSA-9m93-w8w6-76hh | Critical | Prototype pollution in `document.js` functions including `findByIdAndUpdate()`: attacker-controlled field paths containing `__proto__` pollute `Object.prototype`; could enable RCE in Express/EJS environments | 5.13.20, 6.11.3, 7.3.3 | [GHSA](https://github.com/advisories/GHSA-9m93-w8w6-76hh) |
| CVE-2024-53900 / GHSA-m7xq-9374-9rvx | High (CVSS 9.8 AV:N/AC:L) | `$where` operator enables arbitrary JavaScript execution in MongoDB queries when user-controlled input reaches Mongoose query construction — authentication bypass, unauthorized data access, and potential code injection | 5.13.23, 6.13.5, 7.8.3, 8.8.3 | [GHSA](https://github.com/advisories/GHSA-m7xq-9374-9rvx) |
| CVE-2025-23061 / GHSA-vg7j-7cwx-8wgw | Critical (CVSS AV:N/AC:H/S:C) | Incomplete fix for CVE-2024-53900: `$where` operator injection remained exploitable in certain MongoDB query paths despite the prior patch | 6.13.6, 7.8.4, 8.9.5 | [GHSA](https://github.com/advisories/GHSA-vg7j-7cwx-8wgw) |
| CVE-2026-42334 / GHSA-wpg9-53fq-2r8h | High (CVSS 9.1 AV:N/AC:L) | `sanitizeFilter` fails to recursively sanitize `$nor` clauses, allowing injection of `$ne`, `$gt`, or `$regex` operators inside `$nor` — authentication bypass, unauthorized data access, and data exfiltration | 6.13.9, 7.8.9, 8.22.1, 9.1.6 | [GHSA](https://github.com/advisories/GHSA-wpg9-53fq-2r8h) |
| CVE-2026-73562 / GHSA-664h-wqgq-64gw | Moderate (CVSS 3.1 AV:N/AC:L) | Prototype pollution in update casting: user-controlled updates with `__proto__`-prefixed dotted paths pollute `Object.prototype` with `$fullPath` and `$parentSchemaDocArray` properties via `Schema._getSchema/path` | 6.13.10, 7.8.10, 8.24.1, 9.7.2 | [GHSA](https://github.com/advisories/GHSA-664h-wqgq-64gw) |
| CVE-2026-125120 / GHSA-pcrw-h46h-c93h | Critical (CVSS 3.1 AV:N/AC:L/PR:N, C:H/I:H/A:H) | `sanitizeFilter` was not applied to `countDocuments()` queries, leaving them open to query selector injection. The advisory gives a `pre('countDocuments')` middleware workaround. Published 2026-11-10. | 6.13.11, 7.8.12, 8.24.3, 9.9.2 | [GHSA](https://github.com/advisories/GHSA-pcrw-h46h-c93h) |
| CVE-2026-125117 / GHSA-8332-j7wj-wjw4 | High (CVSS 3.1 AV:N/AC:L/PR:N, I:L/A:H) | Document init / `hydrate()`, dotted-path `$__set` and `utils.mergeClone` copy data by property name without own-property checks, so attacker keys such as `toString` or `$__schema` overwrite inherited built-ins (DoS) or shared schema state. Published 2026-11-10. | 6.13.12, 7.8.13, 8.24.7, 9.11.4 | [GHSA](https://github.com/advisories/GHSA-8332-j7wj-wjw4) |
| CVE-2026-125119 / GHSA-gg4r-jv3p-qx3c | High (CVSS 3.1 AV:N/AC:L/PR:N, C:H) | Connection-level `sanitizeFilter` (set through `mongoose.connect()` or `createConnection()`) was reported as enabled but never applied to queries, so selector injection such as `{ $ne: null }` passwords still worked. Affected from 6.0.0. Published 2026-11-10. | 6.13.12, 7.8.13, 8.24.7, 9.11.4 | [GHSA](https://github.com/advisories/GHSA-gg4r-jv3p-qx3c) |
| CVE-2026-125118 / GHSA-6972-9mcm-vhwj | Moderate (CVSS 3.1 AV:N/AC:L/PR:N, I:L/A:L) | Prototype pollution through `Schema.prototype.virtual()`, which never received the special-property check added to `path()` / `add()` for CVE-2022-2564 / CVE-2022-24304. Published 2026-11-10. | 6.13.12, 7.8.13, 8.24.7, 9.11.4 | [GHSA](https://github.com/advisories/GHSA-6972-9mcm-vhwj) |
| CVE-2026-125116 / GHSA-wr5m-5jph-8m96 | Moderate (CVSS 3.1 AC:H, I:L/A:L) | Discriminator key values that name inherited properties (for example `__t: 'constructor'`) bypass schema casting; through `bulkWrite()` `insertOne` with `skipValidation` the advisory says raw user objects can poison collections. Published 2026-11-10. | 6.13.12, 7.8.13, 8.24.7, 9.11.4 | [GHSA](https://github.com/advisories/GHSA-wr5m-5jph-8m96) |
| CVE-2026-142608 / GHSA-rxm2-55pg-68q6 | Low (GHSA rating) | Mongoose 6.3.5 to 6.13.12 treats any object with a matching `_bsontype` as a BSON value; a forged `{"_bsontype":"ObjectID","id":""}` passes ObjectId casting and, with bson 4.x, replays bytes left from a previous command (for example another request's id). Reachable from request bodies, cookies and Express 4 query strings; `sanitizeFilter` does not catch it. 6.x only. Published 2026-12-03. | 6.13.13 | [GHSA](https://github.com/advisories/GHSA-rxm2-55pg-68q6) |
| CVE-2026-142595 / GHSA-25v4-hrwm-qj9f | Moderate (CVSS 3.1 AC:H, C:H/I:L) | `sanitizeFilter` bypass: it blocked only `$jsonSchema`, `$where`, `$expr` and `$text` at the top level, so internal operators such as `$_internalSchemaXor` and `$_internalSchemaCond` carried unsanitized sub-filters (`$ne`, `$regex`) to MongoDB. Published 2026-12-04. | 6.13.13, 7.8.14, 8.24.10, 9.12.2 | [GHSA](https://github.com/advisories/GHSA-25v4-hrwm-qj9f) |
| CVE-2026-142596 / GHSA-xfcm-rmv3-crmq | High (CVSS 3.1 AV:N/AC:L/PR:N, C:H) | `sanitizeProjection` bypass: several projection forms could include fields the schema marks `select: false` (password hashes, reset tokens). The `select: false` protection exists only since 8.5.0, so 8.5.0+ and 9.x are affected. Published 2026-12-04. | 8.24.10, 9.12.2 | [GHSA](https://github.com/advisories/GHSA-xfcm-rmv3-crmq) |

## Security Posture Notes

Mongoose is the dominant MongoDB ODM for Node.js, maintained by Automattic. Its security profile is dominated by three recurring vulnerability classes:

**1. Prototype pollution and inherited-property bugs (2022–2026):** The `Schema.path()` / `Schema._getSchema/path` code path and the update-casting layer are repeatedly affected (CVE-2022-2564, CVE-2022-24304, CVE-2023-3696, CVE-2026-73562), and the 2026-11 batch added `Schema.prototype.virtual()` (CVE-2026-125118), unchecked inherited properties in hydrate / set / merge (CVE-2026-125117) and discriminator-key lookups (CVE-2026-125116). Any application that passes user-controlled input directly to Mongoose update methods (e.g., `Model.updateOne(filter, req.body)`) without prior sanitization is at risk. Mongoose introduced the `sanitizeFilter` option as a mitigation, but CVE-2026-42334 shows the sanitizer itself had a `$nor` blind spot, compounding the risk.

**2. `$where` operator injection (2 advisories, 2024–2025):** CVE-2024-53900 and its incomplete-fix follow-on CVE-2025-23061 exploit MongoDB's `$where` operator executing arbitrary server-side JavaScript. The risk is highest on MongoDB deployments with `--enableJavaScriptEngine` enabled (disabled by default since MongoDB 4.4). Mitigation: disable JavaScript execution at the MongoDB server level.

**3. `sanitizeFilter` / `sanitizeProjection` gaps (5 advisories, 2026):** The opt-in sanitizers that applications rely on against query selector injection have repeatedly missed paths: `$nor` (CVE-2026-42334), `countDocuments()` (CVE-2026-125120, Critical), the connection-level option that was never applied (CVE-2026-125119), internal top-level operators such as `$_internalSchemaXor` (CVE-2026-142595), and `select: false` projection bypasses (CVE-2026-142596). The forged `_bsontype` casting issue (CVE-2026-142608, 6.x only) is not caught by `sanitizeFilter` at all. Treat these options as defense in depth, not a substitute for validating filter and projection shapes from request input.

**2026-11 / 2026-12 batches (2026-12-05 update):** GitHub published five advisories on 2026-11-10 and three on 2026-12-03 / 2026-12-04. Fixes shipped before disclosure: 6.13.11 / 7.8.12 / 8.24.3 / 9.9.2 (2026-08-10), 6.13.12 / 7.8.13 / 8.24.7 / 9.11.4 (2026-10-23) and 6.13.13 / 7.8.14 / 8.24.10 / 9.12.2 (2026-11-16). The current npm dist-tags (latest 9.13.2, 8x 8.24.12, 7x 7.8.14, 6x 6.13.13) are at or past every fixed version on this page. The 5.x line (`5x` tag 5.13.23) gets no fixes: six of the eight new GHSA ranges start at version 0 and name 6.13.x as the lowest fix, so scanners will flag every 5.x install. No Mongoose CVE is in CISA KEV (catalog 2026.12.04).

The maintainer (vkarpov15 / Automattic) discloses through GitHub Security Advisories, usually after fixed releases are out. Security patches are backported to the 6.x, 7.x, 8.x and 9.x lines (6.13.13 and 7.8.14 shipped 2026-11-16). The last 5.x release is 5.13.23 (2024-12-17), so 5.x users have no fix for the 2026 advisories.

## Dependencies of Note

- `mpath` — path-based object traversal helper used internally; had its own prototype-pollution advisory (CVE-2021-23438 / GHSA-p92x-r36w-9395, fixed mpath 0.8.4) which indirectly affects Mongoose consumers.
- `bson` — MongoDB BSON serialization library; CVE-2019-17426 relates to an interaction with a `_bsontype` field in older BSON parser versions.
- `kareem` — hook/middleware system for Mongoose; no known direct advisories.

## Open Questions

- Current weekly download count unknown (api.npmjs.org blocked on 2026-09-07 and 2026-12-05).
- Do other top-level `$` operators or aggregation stages still bypass `sanitizeFilter` after the CVE-2026-142595 allowlist change?
- Are there additional `__proto__`-adjacent schema-resolution paths in 8.x / 9.x that were not covered by the CVE-2026-73562 patch?
- Does the `$where` fix train fully eliminate the attack surface when combined with `allowDiskUse`, query projection, or aggregation pipeline stages?

## Related Pages

- [[npm/express]]
- [[npm/body-parser]]
- [[npm/index]]

---
*Last updated: 2026-12-05 | Sources: 18 (17 GHSA records from github/advisory-database plus npm registry metadata)*
