# MONAI Label (python)

**Registry:** PyPI (`monailabel`)
**Weekly Downloads:** unknown (pypistats.org did not respond from this environment) (as of 2026-11-24)
**Repository:** https://github.com/Project-MONAI/MONAILabel
**Security Contact:** GitHub private vulnerability reporting (https://github.com/Project-MONAI/MONAILabel/security)
**Disclosure Policy:** none found (no SECURITY.md on the `main` branch via raw.githubusercontent.com)
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-18 | OSS Security KB | Refresh of CVE-2026-133968 after GitHub reviewed the upstream advisory GHSA-qc22-rmgc-vg94 (2026-12-16) and withdrew GHSA-2f43-rwqm-6h67 as its duplicate | automated | Same 1 advisory; row updated with CVSS 4.0 vector, second affected endpoint (`PUT /datastore/label`), default-off authentication and `ANNOTATOR`-role exposure | [GHSA-qc22-rmgc-vg94](https://github.com/advisories/GHSA-qc22-rmgc-vg94) |
| 2026-11-24 | OSS Security KB | GHSA records naming MONAI / monailabel in github/advisory-database, PyPI release metadata, CISA KEV catalog 2026.11.23 | automated | 1 advisory (Critical, CISA KEV, exploited since September 2026) | [GHSA-2f43-rwqm-6h67](https://github.com/advisories/GHSA-2f43-rwqm-6h67), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133968) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-133968 / GHSA-qc22-rmgc-vg94 / PYSEC-2026-4401 **CISA KEV** | Critical (GitHub; CVSS 4.0 vector `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`; the withdrawn duplicate GHSA-2f43-rwqm-6h67 carried CVSS 3.1 9.8) | Path traversal (CWE-22) in the datastore upload endpoints: the `image` query parameter of `PUT /datastore/image` is used as the image ID without validation, so `LocalDatastore.add_image()` writes the uploaded file to any path the process can write (for example `../../../tmp/x`); `PUT /datastore/label` (`save_label()`) builds its destination the same way. Arbitrary file write leads to remote code execution. Authentication is off by default (`MONAI_LABEL_AUTH_ENABLE=False`), so any client that can reach the server can exploit it; with authentication on, the `ANNOTATOR` role is enough. Originally reported against MONAI as GHSA-cxx7-378q-5622. Exploited in the wild from September 2026; added to CISA KEV 2026-11-23 (due 2026-11-26; forensic triage required) | 0.8.6 (PR #1915, commit 113527b; the fix resolves both destinations and rejects paths outside the datastore, and `/datastore/image` reduces the ID to its basename; 0.8.6 published to PyPI 2026-11-22) | [GHSA-qc22-rmgc-vg94](https://github.com/advisories/GHSA-qc22-rmgc-vg94) (GitHub-reviewed 2026-12-16), [upstream advisory](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94), [PR #1915](https://github.com/Project-MONAI/MONAILabel/pull/1915), [GHSA-2f43-rwqm-6h67 (withdrawn 2026-12-16 as duplicate)](https://github.com/advisories/GHSA-2f43-rwqm-6h67), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133968) |

Related record filed under the `monai` package: CVE-2026-48705 / GHSA-6hp3-vr39-rqw8 (Critical), a crafted-DICOM upload that crashes a MONAI Label server or silently corrupts inference, fixed in `monai` 1.6.1. See [[python/monai]].

## Security Posture Notes

- **Act now:** CVE-2026-133968 is exploited and on CISA KEV. Upgrade to 0.8.6. CISA's required action is "apply mitigations per vendor instructions", and it asks federal agencies to run forensic triage, so treat any internet-exposed MONAI Label server that ran 0.8.5 or older as possibly compromised.
- **Exposure:** MONAI Label runs as a FastAPI server (per its PyPI dependencies). Per the upstream advisory, authentication is disabled by default, so a default deployment is exploitable by any network client; enabling authentication still leaves users with the `ANNOTATOR` role able to exploit it. The advisory's workarounds: enable authentication and withhold `ANNOTATOR` from untrusted users, keep the server off untrusted networks, and run it as an unprivileged user that can write only to the datastore. The GHSA record references an AWS Security blog post saying AI agents run by a China-nexus actor found the bug on their own; that claim comes from the linked post's title and was not read here.
- **Patch timing:** the fix shipped on 2026-11-22. Secondary coverage (Rescana, 2026-11-21) said no fixed release existed at that time, so there was a window with exploitation and no patch.
- **Dependency on MONAI core:** `monailabel` 0.8.6 requires `monai>=1.4.0`, which permits `monai` versions affected by most of the advisories on [[python/monai]]. Using `monai>=1.6.1` avoids the ones with a stated fix.

## Dependencies of Note

- `monai>=1.4.0` (see [[python/monai]]; most MONAI advisories are fixed only in 1.6.0 or 1.6.1).
- `fastapi`, `uvicorn`, `pydicom`, `pyjwt`, `passlib`, `requests`, `urllib3` (see [[python/fastapi]], [[python/uvicorn]], [[python/pyjwt]], [[python/requests]], [[python/urllib3]]).

## Open Questions

- Read the 0.8.6 release notes when github.com HTML is reachable, to list any other fixes in it. (Resolved 2026-12-18: the GitHub-reviewed GHSA-qc22-rmgc-vg94 record confirms 0.8.6 as the fixed release and that authentication-enabled deployments are exposed to `ANNOTATOR` users.)
- Pull weekly download counts when pypistats.org is reachable.

## Related Pages

- [[python/monai]]
- [[python/fastapi]]
- [[python/index]]

---
*Last updated: 2026-12-18 | Sources: 4 (GHSA-qc22-rmgc-vg94, GHSA-2f43-rwqm-6h67 (withdrawn), PyPI JSON metadata, CISA KEV catalog 2026.12.17)*
