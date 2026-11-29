# GPUStack (python)

**Registry:** PyPI (`gpustack`)
**Weekly Downloads:** unknown (pypistats.org is blocked from this environment) (as of 2026-11-29)
**Repository:** https://github.com/gpustack/gpustack
**Security Contact:** GitHub private vulnerability reporting (https://github.com/gpustack/gpustack/security)
**Disclosure Policy:** none found (no SECURITY.md at the repository root or under `.github/` on `main` via raw.githubusercontent.com)
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-11-29 | OSS Security KB | GHSA records naming GPUStack in github/advisory-database (sparse clone current to 2026-11-29 03:36 UTC, plus GitHub code search), PyPI JSON metadata, CISA KEV catalog 2026.11.27 | automated (advisory mapping, not an audit) | 4 advisories (2 Critical, 2 High); 1 on CISA KEV, exploited in the wild | [GHSA-gj9m-f8ph-pmhr](https://github.com/advisories/GHSA-gj9m-f8ph-pmhr), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-102895) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-102895 / GHSA-gj9m-f8ph-pmhr **CISA KEV** | Critical (CVSS 3.1 AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H) | Authentication bypass: with `force_auth_localhost=False` (the default), `get_current_user` treats any loopback-source request as the built-in administrator. Behind a same-host reverse proxy every remote request arrives from 127.0.0.1, and a forged `X-GPUStack-Real-IP: 127.0.0.1` header also works. Gives unauthenticated admin: users, models, workers, persistent `*`-scope API keys, worker and cloud-provider secrets, and code execution on workers via `POST /v2/inference-backends/from-yaml`. The record states exploitation in the wild against a v2.1.1 deployment (custom backends running reverse shells). Added to CISA KEV 2026-11-09 (due 2026-11-12; forensic triage required) | 2.2.0 | [GHSA-gj9m-f8ph-pmhr](https://github.com/gpustack/gpustack/security/advisories/GHSA-gj9m-f8ph-pmhr), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-102895) |
| CVE-2026-102894 / GHSA-62m9-f875-rqw6 | Critical (CVSS 3.1 AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N) | SAML callback (`/auth/saml/callback`) decodes the posted SAMLResponse and mints a session without calling `process_response()`, so signature, issuer, audience and time checks never run. Anyone who can reach the endpoint can log in as any user, including an administrator. Every deployment is affected, whether or not SAML is configured, and captured responses replay indefinitely. Affects 0.7.1 up to 2.2.2 | 2.2.2 (workaround: block `/auth/saml/callback` at the proxy) | [GHSA-62m9-f875-rqw6](https://github.com/gpustack/gpustack/security/advisories/GHSA-62m9-f875-rqw6) |
| CVE-2026-103002 / GHSA-3hch-x692-6qj3 | High (CVSS 3.1 AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H) | Missing authorization in the Kubernetes API proxy (`cluster_apiserver_proxy`) and several cluster and resource endpoints: an authenticated non-admin user can reach clusters they are not authorized for, acting with the worker's ServiceAccount credentials (read secrets, create workloads, code execution in the cluster, limited by that ServiceAccount's permissions). Affects 2.2.0 up to 2.2.2 | 2.2.2 | [GHSA-3hch-x692-6qj3](https://github.com/gpustack/gpustack/security/advisories/GHSA-3hch-x692-6qj3) |
| CVE-2026-58658 / GHSA-26wv-hf3j-hjjh | High (CVSS 3.1 AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N) | Unauthenticated `/serveLogs` and `/debug` endpoints on the worker port let an attacker enumerate model instance IDs and stream serving logs (prompts and completions), change log levels and read memory profiling data. Affects GPUStack through 2.2.1 | Commit 4e20551 (the record names no release; first release containing it unverified, likely 2.2.2) | [GHSA-26wv-hf3j-hjjh](https://github.com/advisories/GHSA-26wv-hf3j-hjjh), [issue #5836](https://github.com/gpustack/gpustack/issues/5836), [commit 4e20551](https://github.com/gpustack/gpustack/commit/4e20551b5aaf76f93a8769d32b7fef999e22a4d3) |

## Security Posture Notes

- **Act now:** CVE-2026-102895 is exploited and on CISA KEV. Upgrade to at least 2.2.2, which also fixes the unauthenticated SAML bypass (CVE-2026-102894) and the Kubernetes proxy authorization gap. The current PyPI release is 2.3.1 (2026-11-11). CISA requires forensic triage, so treat any reachable server that ran a version before 2.2.0, especially behind a same-host reverse proxy, as possibly compromised: review admin API keys, users and custom inference backends.
- **Disclosure lag:** the fixes shipped well before the advisories. PyPI dates 2.2.0 to 2026-06-18 and 2.2.2 to 2026-07-24, while the GHSA records were published 2026-11-09 and 2026-11-10 (NVD 2026-11-04). Deployments that pinned 2.1.x or earlier through the summer had no advisory to act on.
- **Exposure model:** GPUStack is a GPU cluster manager and model-serving control plane (FastAPI server plus workers). Two of the four advisories need no credentials, and the worker port exposes its own endpoints, so neither the API port nor worker ports should face untrusted networks.
- **Workarounds for pinned versions:** set `force_auth_localhost=true`, strip client-supplied `X-GPUStack-Real-IP` at the edge, and block `/auth/saml/callback`.

## Dependencies of Note

- `fastapi<0.137.0,>=0.115.0` (see [[python/fastapi]]), `jinja2>=3.1.6` (see [[python/jinja2]]), `cryptography>=50.0.0` (see [[python/cryptography]]), `lxml>=6.0.2` (see [[python/lxml]]), `aiohttp>=3.14.4`, `httpx`, `kubernetes`, `huggingface-hub`, `openai`.
- Pins its own runner and runtime packages exactly (`gpustack-runner==0.1.32.post5`, `gpustack-runtime==0.2.7.post2`, `gpustack-higress-plugins==0.5.1.post2`).

## Open Questions

- Confirm the first release that contains commit 4e20551 (CVE-2026-58658) when github.com HTML is reachable.
- A secondary search result described a GPUStack advisory dated 2026-07-31 that reported exploitation; this does not match the GHSA publication dates and is not mapped. Check the upstream advisory history.
- Pull weekly download counts when pypistats.org is reachable.

## Related Pages

- [[python/litellm]]
- [[python/fastapi]]
- [[python/index]]

---
*Last updated: 2026-11-29 | Sources: 5 (GHSA-gj9m-f8ph-pmhr, GHSA-62m9-f875-rqw6, GHSA-3hch-x692-6qj3, GHSA-26wv-hf3j-hjjh via github/advisory-database; PyPI JSON metadata; CISA KEV catalog 2026.11.27)*
