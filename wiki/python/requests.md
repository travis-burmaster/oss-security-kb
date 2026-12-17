# requests (python)

**Registry:** PyPI
**Weekly Downloads:** ~311,677,866 (as of 2026-04-09)
**Repository:** https://github.com/psf/requests
**Security Contact:** none listed
**Disclosure Policy:** none listed
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-11 | OpenClaw recurring review | api-surface | manual | 4 publicly disclosed package vulnerabilities curated from OSV, GHSA, CVE, and upstream release notes | https://osv.dev/list?ecosystem=PyPI&q=requests |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-25645 / GHSA-gc5v-m9x4-r6x2 | Moderate | `requests.utils.extract_zipped_paths()` used a predictable temp filename and could reuse an existing file without validation, enabling local temp-dir pre-creation attacks. Standard Requests HTTP usage is not affected; only applications calling `extract_zipped_paths()` directly are impacted. | 2.33.0 | https://github.com/psf/requests/security/advisories/GHSA-gc5v-m9x4-r6x2 |
| CVE-2024-47081 / GHSA-9hjg-9r4m-mvj7 | Moderate | Maliciously crafted URLs could cause Requests to retrieve credentials for the wrong hostname or machine from a trusted `.netrc` environment. | 2.32.4 | https://github.com/psf/requests/security/advisories/GHSA-9hjg-9r4m-mvj7 |
| CVE-2024-35195 / GHSA-9wx4-h78v-vm56 | Moderate | A `Session` could keep TLS certificate verification disabled for a reused pooled connection after an initial request with `verify=False`, even if later requests set `verify=True`. | 2.32.0 | https://github.com/psf/requests/security/advisories/GHSA-9wx4-h78v-vm56 |
| CVE-2023-32681 / GHSA-j8r2-6x86-q33q | Moderate | Requests could leak `Proxy-Authorization` headers to destination servers on HTTPS redirects when proxy credentials were embedded in the proxy URL userinfo component. | 2.31.0 | https://github.com/psf/requests/security/advisories/GHSA-j8r2-6x86-q33q |
| CVE-2018-18074 / GHSA-x84v-xcm2-53pg | High | Requests before 2.20.0 sends an HTTP `Authorization` header to an `http` URI upon receiving a same-hostname HTTPS→HTTP redirect, which can expose credentials to passive network observers. | 2.20.0 | https://osv.dev/vulnerability/PYSEC-2018-28 (OSV) · https://github.com/advisories/GHSA-x84v-xcm2-53pg (GHSA) |
| CVE-2015-2296 / GHSA-pg2w-x9wp-vw92 | Moderate | OSV lists a Requests session-fixation issue (CVE-2015-2296). | 2.6.0 | https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2022/05/GHSA-pg2w-x9wp-vw92/GHSA-pg2w-x9wp-vw92.json |
| CVE-2014-1830 / GHSA-652x-xj99-gmcc | Moderate | OSV lists an exposure-of-sensitive-information issue (CVE-2014-1830) fixed in Requests 2.3.0. | 2.3.0 | https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2022/05/GHSA-652x-xj99-gmcc/GHSA-652x-xj99-gmcc.json |
| CVE-2014-1829 / GHSA-cfj3-7x9c-4p3h | Moderate | OSV lists an exposure-of-sensitive-information issue (CVE-2014-1829) fixed in Requests 2.3.0. | 2.3.0 | https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2022/05/GHSA-cfj3-7x9c-4p3h/GHSA-cfj3-7x9c-4p3h.json |

*Full CVE history: https://osv.dev/list?ecosystem=PyPI&q=requests*

## Security Posture Notes

- Requests is a high-leverage HTTP client dependency, so redirect handling, proxy behavior, TLS verification, and ambient credential lookup (`.netrc`, environment-derived proxy settings) are its most security-sensitive surfaces.
- The public advisory history is dominated by credential-handling and transport-boundary mistakes rather than memory-safety bugs: redirect credential leakage, proxy credential forwarding, pooled TLS verification state, and hostname-to-`.netrc` credential confusion.
- A newer advisory (CVE-2026-25645 / GHSA-gc5v-m9x4-r6x2) is notable for being **narrowly scoped**: it concerns a utility helper (`requests.utils.extract_zipped_paths()`) and impacts only applications that call that helper directly, not standard HTTP client usage. The advisory recommends upgrading to Requests `>= 2.33.0`.
- OSV also lists older Requests CVEs (CVE-2014-1829, CVE-2014-1830, CVE-2015-2296) with fixes in the `2.3.0` to `2.6.0` era; these are primarily relevant to long-lived legacy deployments.
- Upstream release notes directly call out the 2.31.0, 2.32.0, and 2.32.4 security fixes, which makes this page a good candidate for future maintenance keyed to Requests release announcements.
- The package remains widely deployed enough that even moderate-severity behavior bugs can have large downstream exposure when applications rely on default session or redirect behavior.

## Dependencies of Note

- `urllib3` remains the most important follow-on page because proxying, redirect, and connection-management behavior often spans the Requests / urllib3 boundary.
- Environment-derived trust and credential sources such as `.netrc` and proxy configuration are operational dependencies worth mentioning even when they are not Python package dependencies.

## Open Questions

- Which historical Requests issues are best tracked here versus on a future `urllib3` page where lower-level transport behavior may actually originate?
- Are there public audits or postmortems covering Requests' credential-source precedence rules (`.netrc`, proxy URLs, environment settings) beyond individual GHSA disclosures?
- Should this page eventually add a small hardening section for safe Session usage, redirect controls, and proxy credential handling once that guidance can be sourced cleanly from upstream docs?

## Related Pages

- [[python/index]]

---
*Last updated: 2026-05-02 | Sources: 10 (OSV package query + GitHub Advisory Database JSON for GHSA-pg2w-x9wp-vw92, GHSA-652x-xj99-gmcc, GHSA-cfj3-7x9c-4p3h + OSV/GHSA for GHSA-gc5v-m9x4-r6x2; GHSA advisory pages for recent fixes; upstream Requests release notes; OSV PYSEC-2018-28 + GHSA-x84v-xcm2-53pg for CVE-2018-18074)*

---

## CVE-2026-142383 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-90817 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Vanderbilt University Research Electronic Data Capture (REDCap) contains a code injection vulnerability which could allow an unauthenticated attacker to execute arbitrary code on the server. An attacker could exploit this via crafted HTTP requests that access an unintended controller route from a public survey context and supply a crafted file-path or stream parameter during data import processing. Exploitation requires knowledge of a valid public survey hash. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: CODE_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-115731 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Perforce Puppet Enterprise contains a deserialization of untrusted data vulnerability in Puppet’s report-processing code that allows a client with any CA-signed agent certificate to execute arbitrary code on the Puppet Server as the service user by submitting a report containing a crafted rich-data type through a PUT request. If the certificate authority automatically signs requests without strong verification, an unauthenticated network attacker can obtain a valid certificate and exploit the vulnerability. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DESERIALIZATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-104286 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiMail contains a path traversal and an improper neutralization of NULL byte or NULL character vulnerability that may allow an unauthenticated attacker to write arbitrary files on the underlying system via crafted HTTP or HTTPS requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-73570 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Zimbra Collaboration Suite (ZCS) contains an OS command injection vulnerability which could allow an unauthenticated attacker to send specially crafted SMTP requests that may result in execution of arbitrary operating system commands as the Zimbra user. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-25089 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiSandbox, FortiSandbox Cloud, and FortiSandbox PaaS contain an OS command injection vulnerability that allows an unauthenticated attacker to execute unauthorized commands via specifically crafted HTTP requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-39808 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiSandbox contains an OS command injection vulnerability that could allow an unauthenticated attacker to execute unauthorized code or commands via crafted HTTP requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-28318 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SolarWinds Serv-U contains an uncontrolled resource consumption vulnerability that allows specially crafted POST requests using the Content-Encoding: deflate header to crash the Serv-U service without authentication. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-9082 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Drupal Core contains a SQL injection vulnerability that could allow for privilege escalation and remote code execution via specially crafted requests sent with the database abstraction API. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-21643 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiClient EMS contains a SQL injection vulnerability that may allow an unauthenticated attacker to execute unauthorized code or commands via specifically crafted HTTP requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-22054 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Omnissa Workspace One UEM formerly known as VMware Workspace One UEM contains a server-side request forgery (SSRF) vulnerability that could allow a malicious actor with network access to UEM to send their requests without authentication and to gain access to sensitive information. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SSRF, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-20127 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco Catalyst SD-WAN Controller, formerly SD-WAN vSmart, and Cisco Catalyst SD-WAN Manager, formerly SD-WAN vManage, contain an authentication bypass vulnerability could allow an unauthenticated, remote attacker to bypass authentication and obtain administrative privileges on an affected system. This vulnerability exists because the peering authentication mechanism in an affected system is not working properly. An attacker could exploit this vulnerability by sending crafted requests to an affected system. A successful exploit could allow the attacker to log in to an affected Cisco Catalyst SD-WAN Controller as an internal, high-privileged, non-root user account. Using this account, the attacker could access NETCONF, which would then allow the attacker to manipulate network configuration for the SD-WAN fabric. — Please adhere to CISA’s guidelines to assess exposure and mitigate risks associated with Cisco SD-WAN devices as outlines in CISA’s Emergency Directive 26-03 (URL listed below in Notes) and CISA’s “Hunt & Hardening Guidance for Cisco SD-WAN Devices (URL listed below in Notes). Adhere to the applicable BOD 22-01 guidance for cloud services or discontinue use of the product if mitigations are not available.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2021-22175 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

GitLab contains a server-side request forgery (SSRF) vulnerability when requests to the internal network for webhooks are enabled. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SSRF, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-43468 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Configuration Manager contains an SQL injection vulnerability. An unauthenticated attacker could exploit this vulnerability by sending specially crafted requests to the target environment which are processed in an unsafe manner enabling the attacker to execute commands on the server and/or underlying database. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-11953 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

React Native Community CLI contains an OS command injection vulnerability which could allow unauthenticated network attackers to send POST requests to the Metro Development Server and run arbitrary executables via a vulnerable endpoint exposed by the server. On Windows, attackers can also execute arbitrary shell commands with fully controlled arguments. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-23760 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SmarterTools SmarterMail contains an authentication bypass using an alternate path or channel vulnerability in the password reset API. The force-reset-password endpoint permits anonymous requests and fails to verify the existing password or a reset token when resetting system administrator accounts. This could allow an unauthenticated attacker to supply a target administrator username and a new password to reset the account, resulting in full administrative compromise of the SmarterMail instance. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-58034 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains an OS command Injection vulnerability that may allow an authenticated attacker to execute unauthorized code on the underlying system via crafted HTTP requests or CLI commands. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-64446 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains a relative path traversal vulnerability that may allow an unauthenticated attacker to execute administrative commands on the system via crafted HTTP or HTTPS requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-25257 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains a SQL injection vulnerability that may allow an unauthenticated attacker to execute unauthorized SQL code or commands via crafted HTTP or HTTPs requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-4428 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Ivanti Endpoint Manager Mobile (EPMM) contains a code injection vulnerability in the API component that allows an authenticated attacker to remotely execute arbitrary code via crafted API requests. This vulnerability results from an insecure implementation of the Hibernate Validator open-source library, as represented by CVE-2025-35036. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: CODE_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-4427 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Ivanti Endpoint Manager Mobile (EPMM) contains an authentication bypass vulnerability in the API component that allows an attacker to access protected resources without proper credentials via crafted API requests. This vulnerability results from an insecure implementation of the Spring Framework open-source library. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-1316 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Edimax IC-7100 IP camera contains an OS command injection vulnerability due to improper input sanitization that allows an attacker to achieve remote code execution via specially crafted requests. The impacted product could be end-of-life (EoL) and/or end-of-service (EoS). Users should discontinue product utilization. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-24472 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS and FortiProxy contain an authentication bypass vulnerability that allows a remote attacker to gain super-admin privileges via crafted CSF proxy requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-57727 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SimpleHelp remote support software contains multiple path traversal vulnerabilities that allow unauthenticated remote attackers to download arbitrary files from the SimpleHelp host via crafted HTTP requests. These files may include server configuration files and hashed user passwords. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-55591 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS and FortiProxy contain an authentication bypass vulnerability that may allow an unauthenticated, remote attacker to gain super-admin privileges via crafted requests to Node.js websocket module. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0618 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft SQL Server Reporting Services contains a deserialization vulnerability when handling page requests incorrectly. An authenticated attacker can exploit this vulnerability to execute code in the context of the Report Server service account. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DESERIALIZATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-48788 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiClient EMS contains a SQL injection vulnerability that allows an unauthenticated attacker to execute commands as SYSTEM via specifically crafted requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-21887 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Ivanti Connect Secure (ICS, formerly known as Pulse Connect Secure) and Ivanti Policy Secure contain a command injection vulnerability in the web components of these products, which can allow an authenticated administrator to send crafted requests to execute code on affected appliances. This vulnerability can be leveraged in conjunction with CVE-2023-46805, an authenticated bypass issue. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-41266 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Qlik Sense contains a path traversal vulnerability that allows a remote, unauthenticated attacker to create an anonymous session by sending maliciously crafted HTTP requests. This anonymous session could allow the attacker to send further requests to unauthorized endpoints. — Apply remediations or mitigations per vendor instructions or discontinue use of the product if remediation or mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-46747 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

F5 BIG-IP Configuration utility contains an authentication bypass using an alternate path or channel vulnerability due to undisclosed requests that may allow an unauthenticated attacker with network access to the BIG-IP system through the management port and/or self IP addresses to execute system commands. This vulnerability can be used in conjunction with CVE-2023-46748. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-28434 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

MinIO contains a security feature bypass vulnerability that allows an attacker to use crafted requests to bypass metadata bucket name checking and put an object into any bucket while processing `PostPolicyBucket` to conduct privilege escalation. To carry out this attack, the attacker requires credentials with `arn:aws:s3:::*` permission, as well as enabled Console API access. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2021-3560 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Red Hat Polkit contains an incorrect authorization vulnerability through the bypassing of credential checks for D-Bus requests, allowing for privilege escalation. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2022-40684 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS, FortiProxy, and FortiSwitchManager contain an authentication bypass vulnerability that could allow an unauthenticated attacker to perform operations on the administrative interface via specially crafted HTTP or HTTPS requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1322 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

A privilege escalation vulnerability exists when Windows improperly handles authentication requests. An attacker who successfully exploited this vulnerability could run processes in an elevated context. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0543 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

A privilege escalation vulnerability exists when Windows improperly handles authentication requests. An attacker who successfully exploited this vulnerability could run processes in an elevated context. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0796 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

A remote code execution vulnerability exists in the way that the Microsoft Server Message Block 3.1.1 (SMBv3) protocol handles certain requests. An attacker who successfully exploited the vulnerability could gain the ability to execute code on the target server or client. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-3452 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco Adaptive Security Appliance (ASA) and Firepower Threat Defense (FTD) contain an improper input validation vulnerability when HTTP requests process URLs.  An attacker could exploit this vulnerability by sending a crafted HTTP request containing directory traversal character sequences to an affected device. A successful exploit could allow the attacker to view arbitrary files within the web services file system on the targeted device. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DIRECTORY_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-13379 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS SSL VPN web portal contains a path traversal vulnerability that may allow an unauthenticated attacker to download FortiOS system files through specially crafted HTTP resource requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0708 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Remote Desktop Services, formerly known as Terminal Service, contains an unspecified vulnerability that allows an unauthenticated attacker to connect to the target system using RDP and send specially crafted requests. Successful exploitation allows for remote code execution. The vulnerability is also known under the moniker of BlueKeep. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-1350 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Windows DNS Servers fail to properly handle requests, allowing an attacker to perform remote code execution in the context of the Local System Account. The vulnerability is also known under the moniker of SIGRed. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-20085 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

TVT devices utilizing NVMS-1000 software contain a directory traversal vulnerability via GET /.. requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DIRECTORY_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-139934 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-34291 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Langflow contains an origin validation error vulnerability in which an overly permissive CORS configuration combined with a refresh token cookie configured as SameSite=None allows a malicious webpage to perform cross-origin requests that include credentials and successfully call the refresh endpoint. This could allow the attacker to execute arbitrary code and achieve full system compromise via obtained tokens that permit access to authenticated endpoints. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-54249 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Adobe Experience Manager contains a server-side request forgery vulnerability that could allow a low-privileged attacker to manipulate server-side requests, bypass security controls, and obtain unauthorized read access — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-45648 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Apache Tomcat contains an improper input validation vulnerability in the parsing of HTTP trailer headers. An unauthenticated remote attacker can submit a specially crafted invalid trailer header that may cause Tomcat to treat a single request as multiple requests, potentially enabling HTTP request smuggling when Tomcat is deployed behind a reverse proxy. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-145705 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Windows contains an out-of-bounds read vulnerability in HTTP.sys that allows an unauthenticated remote attacker to disclose sensitive memory by sending crafted HTTP requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-147577 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-0342 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-145717 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-144435 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

F5 AI Guardrails and F5 AI Red Team contains a server-side request forgery vulnerability. When configured with the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting enabled, an authenticated attacker with high-level administrative access may cause the affected system to send HTTP requests to services on the local network. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-68686 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS contains an exposure of sensitive information to an unauthorized actor vulnerability. This may allow a remote unauthenticated attacker to bypass the patch developed for the symbolic link persistency mechanism observed in some post-exploit cases, via crafted HTTP requests. An attacker would need first to have compromised the product via another vulnerability, at filesystem level. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-15409 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SonicWall SMA1000 Appliances contain a server-side request forgery vulnerability that could allow a remote unauthenticated attacker to potentially cause the appliance to make requests to unintended location. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-35616 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiClient EMS contains an improper access control vulnerability that may allow an unauthenticated attacker to execute unauthorized code or commands via crafted requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-39935 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

GitLab Community and Enterprise Editions contain a server-side request forgery vulnerability which could allow unauthorized external users to perform Server Side Requests via the CI Lint API. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-68645 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Synacor Zimbra Collaboration Suite (ZCS) contains a PHP remote file inclusion vulnerability that could allow for remote attackers to craft requests to the /h/rest endpoint to influence internal request dispatching, allowing inclusion of arbitrary files from the WebRoot directory. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-32756 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiFone, FortiVoice, FortiNDR and FortiMail contain a stack-based overflow vulnerability that may allow a remote unauthenticated attacker to execute arbitrary code or commands via crafted HTTP requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-3248 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Langflow contains a missing authentication vulnerability in the /api/v1/validate/code endpoint that allows a remote, unauthenticated attacker to execute arbitrary code via crafted HTTP requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-48365 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Qlik Sense contains an HTTP tunneling vulnerability that allows an attacker to escalate privileges and execute HTTP requests on the backend server hosting the software. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-11680 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

ProjectSend contains an improper authentication vulnerability that allows a remote, unauthenticated attacker to enable unauthorized modification of the application's configuration via crafted HTTP requests to options.php. Successful exploitation allows attackers to create accounts, upload webshells, and embed malicious JavaScript. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-47575 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiManager contains a missing authentication vulnerability in the fgfmd daemon that allows a remote, unauthenticated attacker to execute arbitrary code or commands via specially crafted requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-23113 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS, FortiPAM, FortiProxy, and FortiWeb contain a format string vulnerability that allows a remote, unauthenticated attacker to execute arbitrary code or commands via specially crafted requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-21762 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS contains an out-of-bound write vulnerability that allows a remote unauthenticated attacker to execute code or commands via specially crafted HTTP requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-41265 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Qlik Sense contains an HTTP tunneling vulnerability that allows an attacker to escalate privileges and execute HTTP requests on the backend server hosting the software. — Apply remediations or mitigations per vendor instructions or discontinue use of the product if remediation or mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-27997 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS and FortiProxy SSL-VPN contain a heap-based buffer overflow vulnerability which can allow an unauthenticated, remote attacker to execute code or commands via specifically crafted requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-6415 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco IOS, IOS XR, and IOS XE contain insufficient condition checks in the part of the code that handles Internet Key Exchange version 1 (IKEv1) security negotiation requests. contains an information disclosure vulnerability in the Internet Key Exchange version 1 (IKEv1) that could allow an attacker to retrieve memory contents. Successful exploitation could allow the attacker to retrieve memory contents, which can lead to information disclosure. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-42475 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Multiple versions of Fortinet FortiOS SSL-VPN contain a heap-based buffer overflow vulnerability which can allow an unauthenticated, remote attacker to execute arbitrary code or commands via specifically crafted requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-5521 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Multiple NETGEAR devices are prone to admin password disclosure via simple crafted requests to the web management server. — Apply updates per vendor instructions. If the affected device has since entered end-of-life, it should be disconnected if still in use.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2010-0738 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

The JMX-Console web application in JBossAs in Red Hat JBoss Enterprise Application Platform performs access control only for the GET and POST methods, which allows remote attackers to send requests to this application's GET handler by using a different method. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0703 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

An information disclosure vulnerability exists in the way that the Windows SMB Server handles certain requests, which could lead to information disclosure from the server. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-13927 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

The previous default setting for Airflow's Experimental API was to allow all API requests without authentication. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-11261 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Memory corruption due to improper check to return error when user application requests memory allocation of a huge size in Snapdragon Auto, Snapdragon Compute, Snapdragon Connectivity, Snapdragon Consumer IOT, Snapdragon Industrial IOT, Snapdragon Mobile, Snapdragon Voice & Music, Snapdragon Wearables — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-3161 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco IP Phones contain an improper input validation vulnerability for HTTP requests. Exploitation could allow an attacker to execute code remotely with root privileges or cause a denial-of-service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-8928 (2026-12-17)
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Temporary files left behind by aborted requests can fill the disk.

PHP stores uploaded files and buffered request bodies in temporary files before the script starts. The CGI, FPM and LiteSpeed SAPIs skip request shutdown when request startup fails, for example when parsing a multipart request excee

**ARTEX relevance score:** 30/100
**Reasons:** High-priority package: requests

**References:** https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p, http://www.openwall.com/lists/oss-security/2025/04/13/2

**Patch status:** None

---

## CVE-2026-142383 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-90817 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Vanderbilt University Research Electronic Data Capture (REDCap) contains a code injection vulnerability which could allow an unauthenticated attacker to execute arbitrary code on the server. An attacker could exploit this via crafted HTTP requests that access an unintended controller route from a public survey context and supply a crafted file-path or stream parameter during data import processing. Exploitation requires knowledge of a valid public survey hash. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: CODE_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-115731 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Perforce Puppet Enterprise contains a deserialization of untrusted data vulnerability in Puppet’s report-processing code that allows a client with any CA-signed agent certificate to execute arbitrary code on the Puppet Server as the service user by submitting a report containing a crafted rich-data type through a PUT request. If the certificate authority automatically signs requests without strong verification, an unauthenticated network attacker can obtain a valid certificate and exploit the vulnerability. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-104286 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiMail contains a path traversal and an improper neutralization of NULL byte or NULL character vulnerability that may allow an unauthenticated attacker to write arbitrary files on the underlying system via crafted HTTP or HTTPS requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-73570 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Zimbra Collaboration Suite (ZCS) contains an OS command injection vulnerability which could allow an unauthenticated attacker to send specially crafted SMTP requests that may result in execution of arbitrary operating system commands as the Zimbra user. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-25089 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiSandbox, FortiSandbox Cloud, and FortiSandbox PaaS contain an OS command injection vulnerability that allows an unauthenticated attacker to execute unauthorized commands via specifically crafted HTTP requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-39808 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiSandbox contains an OS command injection vulnerability that could allow an unauthenticated attacker to execute unauthorized code or commands via crafted HTTP requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-28318 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SolarWinds Serv-U contains an uncontrolled resource consumption vulnerability that allows specially crafted POST requests using the Content-Encoding: deflate header to crash the Serv-U service without authentication. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-9082 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Drupal Core contains a SQL injection vulnerability that could allow for privilege escalation and remote code execution via specially crafted requests sent with the database abstraction API. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-21643 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiClient EMS contains a SQL injection vulnerability that may allow an unauthenticated attacker to execute unauthorized code or commands via specifically crafted HTTP requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-22054 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Omnissa Workspace One UEM formerly known as VMware Workspace One UEM contains a server-side request forgery (SSRF) vulnerability that could allow a malicious actor with network access to UEM to send their requests without authentication and to gain access to sensitive information. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SSRF, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-20127 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco Catalyst SD-WAN Controller, formerly SD-WAN vSmart, and Cisco Catalyst SD-WAN Manager, formerly SD-WAN vManage, contain an authentication bypass vulnerability could allow an unauthenticated, remote attacker to bypass authentication and obtain administrative privileges on an affected system. This vulnerability exists because the peering authentication mechanism in an affected system is not working properly. An attacker could exploit this vulnerability by sending crafted requests to an affected system. A successful exploit could allow the attacker to log in to an affected Cisco Catalyst SD-WAN Controller as an internal, high-privileged, non-root user account. Using this account, the attacker could access NETCONF, which would then allow the attacker to manipulate network configuration for the SD-WAN fabric. — Please adhere to CISA’s guidelines to assess exposure and mitigate risks associated with Cisco SD-WAN devices as outlines in CISA’s Emergency Directive 26-03 (URL listed below in Notes) and CISA’s “Hunt & Hardening Guidance for Cisco SD-WAN Devices (URL listed below in Notes). Adhere to the applicable BOD 22-01 guidance for cloud services or discontinue use of the product if mitigations are not available.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2021-22175 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

GitLab contains a server-side request forgery (SSRF) vulnerability when requests to the internal network for webhooks are enabled. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SSRF, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-43468 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Configuration Manager contains an SQL injection vulnerability. An unauthenticated attacker could exploit this vulnerability by sending specially crafted requests to the target environment which are processed in an unsafe manner enabling the attacker to execute commands on the server and/or underlying database. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-11953 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

React Native Community CLI contains an OS command injection vulnerability which could allow unauthenticated network attackers to send POST requests to the Metro Development Server and run arbitrary executables via a vulnerable endpoint exposed by the server. On Windows, attackers can also execute arbitrary shell commands with fully controlled arguments. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-23760 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SmarterTools SmarterMail contains an authentication bypass using an alternate path or channel vulnerability in the password reset API. The force-reset-password endpoint permits anonymous requests and fails to verify the existing password or a reset token when resetting system administrator accounts. This could allow an unauthenticated attacker to supply a target administrator username and a new password to reset the account, resulting in full administrative compromise of the SmarterMail instance. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-58034 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains an OS command Injection vulnerability that may allow an authenticated attacker to execute unauthorized code on the underlying system via crafted HTTP requests or CLI commands. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-64446 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains a relative path traversal vulnerability that may allow an unauthenticated attacker to execute administrative commands on the system via crafted HTTP or HTTPS requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-25257 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiWeb contains a SQL injection vulnerability that may allow an unauthenticated attacker to execute unauthorized SQL code or commands via crafted HTTP or HTTPs requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-4428 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Ivanti Endpoint Manager Mobile (EPMM) contains a code injection vulnerability in the API component that allows an authenticated attacker to remotely execute arbitrary code via crafted API requests. This vulnerability results from an insecure implementation of the Hibernate Validator open-source library, as represented by CVE-2025-35036. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: CODE_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-4427 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Ivanti Endpoint Manager Mobile (EPMM) contains an authentication bypass vulnerability in the API component that allows an attacker to access protected resources without proper credentials via crafted API requests. This vulnerability results from an insecure implementation of the Spring Framework open-source library. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-1316 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Edimax IC-7100 IP camera contains an OS command injection vulnerability due to improper input sanitization that allows an attacker to achieve remote code execution via specially crafted requests. The impacted product could be end-of-life (EoL) and/or end-of-service (EoS). Users should discontinue product utilization. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-24472 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS and FortiProxy contain an authentication bypass vulnerability that allows a remote attacker to gain super-admin privileges via crafted CSF proxy requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-57727 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SimpleHelp remote support software contains multiple path traversal vulnerabilities that allow unauthenticated remote attackers to download arbitrary files from the SimpleHelp host via crafted HTTP requests. These files may include server configuration files and hashed user passwords. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-55591 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS and FortiProxy contain an authentication bypass vulnerability that may allow an unauthenticated, remote attacker to gain super-admin privileges via crafted requests to Node.js websocket module. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0618 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft SQL Server Reporting Services contains a deserialization vulnerability when handling page requests incorrectly. An authenticated attacker can exploit this vulnerability to execute code in the context of the Report Server service account. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DESERIALIZATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-48788 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiClient EMS contains a SQL injection vulnerability that allows an unauthenticated attacker to execute commands as SYSTEM via specifically crafted requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-21887 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Ivanti Connect Secure (ICS, formerly known as Pulse Connect Secure) and Ivanti Policy Secure contain a command injection vulnerability in the web components of these products, which can allow an authenticated administrator to send crafted requests to execute code on affected appliances. This vulnerability can be leveraged in conjunction with CVE-2023-46805, an authenticated bypass issue. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-41266 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Qlik Sense contains a path traversal vulnerability that allows a remote, unauthenticated attacker to create an anonymous session by sending maliciously crafted HTTP requests. This anonymous session could allow the attacker to send further requests to unauthorized endpoints. — Apply remediations or mitigations per vendor instructions or discontinue use of the product if remediation or mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-46747 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

F5 BIG-IP Configuration utility contains an authentication bypass using an alternate path or channel vulnerability due to undisclosed requests that may allow an unauthenticated attacker with network access to the BIG-IP system through the management port and/or self IP addresses to execute system commands. This vulnerability can be used in conjunction with CVE-2023-46748. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-28434 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

MinIO contains a security feature bypass vulnerability that allows an attacker to use crafted requests to bypass metadata bucket name checking and put an object into any bucket while processing `PostPolicyBucket` to conduct privilege escalation. To carry out this attack, the attacker requires credentials with `arn:aws:s3:::*` permission, as well as enabled Console API access. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2021-3560 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Red Hat Polkit contains an incorrect authorization vulnerability through the bypassing of credential checks for D-Bus requests, allowing for privilege escalation. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2022-40684 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS, FortiProxy, and FortiSwitchManager contain an authentication bypass vulnerability that could allow an unauthenticated attacker to perform operations on the administrative interface via specially crafted HTTP or HTTPS requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1322 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

A privilege escalation vulnerability exists when Windows improperly handles authentication requests. An attacker who successfully exploited this vulnerability could run processes in an elevated context. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0543 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

A privilege escalation vulnerability exists when Windows improperly handles authentication requests. An attacker who successfully exploited this vulnerability could run processes in an elevated context. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0796 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

A remote code execution vulnerability exists in the way that the Microsoft Server Message Block 3.1.1 (SMBv3) protocol handles certain requests. An attacker who successfully exploited the vulnerability could gain the ability to execute code on the target server or client. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-3452 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco Adaptive Security Appliance (ASA) and Firepower Threat Defense (FTD) contain an improper input validation vulnerability when HTTP requests process URLs.  An attacker could exploit this vulnerability by sending a crafted HTTP request containing directory traversal character sequences to an affected device. A successful exploit could allow the attacker to view arbitrary files within the web services file system on the targeted device. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DIRECTORY_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-13379 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS SSL VPN web portal contains a path traversal vulnerability that may allow an unauthenticated attacker to download FortiOS system files through specially crafted HTTP resource requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0708 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Remote Desktop Services, formerly known as Terminal Service, contains an unspecified vulnerability that allows an unauthenticated attacker to connect to the target system using RDP and send specially crafted requests. Successful exploitation allows for remote code execution. The vulnerability is also known under the moniker of BlueKeep. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-1350 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Windows DNS Servers fail to properly handle requests, allowing an attacker to perform remote code execution in the context of the Local System Account. The vulnerability is also known under the moniker of SIGRed. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-20085 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

TVT devices utilizing NVMS-1000 software contain a directory traversal vulnerability via GET /.. requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: requests, ARTEX-relevant type: DIRECTORY_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-139934 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-34291 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Langflow contains an origin validation error vulnerability in which an overly permissive CORS configuration combined with a refresh token cookie configured as SameSite=None allows a malicious webpage to perform cross-origin requests that include credentials and successfully call the refresh endpoint. This could allow the attacker to execute arbitrary code and achieve full system compromise via obtained tokens that permit access to authenticated endpoints. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-54249 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Adobe Experience Manager contains a server-side request forgery vulnerability that could allow a low-privileged attacker to manipulate server-side requests, bypass security controls, and obtain unauthorized read access — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-45648 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Apache Tomcat contains an improper input validation vulnerability in the parsing of HTTP trailer headers. An unauthenticated remote attacker can submit a specially crafted invalid trailer header that may cause Tomcat to treat a single request as multiple requests, potentially enabling HTTP request smuggling when Tomcat is deployed behind a reverse proxy. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-145705 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Microsoft Windows contains an out-of-bounds read vulnerability in HTTP.sys that allows an unauthenticated remote attacker to disclose sensitive memory by sending crafted HTTP requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-147577 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-0342 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-145717 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-144435 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

F5 AI Guardrails and F5 AI Red Team contains a server-side request forgery vulnerability. When configured with the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting enabled, an authenticated attacker with high-level administrative access may cause the affected system to send HTTP requests to services on the local network. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-68686 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS contains an exposure of sensitive information to an unauthorized actor vulnerability. This may allow a remote unauthenticated attacker to bypass the patch developed for the symbolic link persistency mechanism observed in some post-exploit cases, via crafted HTTP requests. An attacker would need first to have compromised the product via another vulnerability, at filesystem level. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-15409 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

SonicWall SMA1000 Appliances contain a server-side request forgery vulnerability that could allow a remote unauthenticated attacker to potentially cause the appliance to make requests to unintended location. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-35616 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiClient EMS contains an improper access control vulnerability that may allow an unauthenticated attacker to execute unauthorized code or commands via crafted requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-39935 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

GitLab Community and Enterprise Editions contain a server-side request forgery vulnerability which could allow unauthorized external users to perform Server Side Requests via the CI Lint API. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-68645 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Synacor Zimbra Collaboration Suite (ZCS) contains a PHP remote file inclusion vulnerability that could allow for remote attackers to craft requests to the /h/rest endpoint to influence internal request dispatching, allowing inclusion of arbitrary files from the WebRoot directory. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-32756 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiFone, FortiVoice, FortiNDR and FortiMail contain a stack-based overflow vulnerability that may allow a remote unauthenticated attacker to execute arbitrary code or commands via crafted HTTP requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-3248 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Langflow contains a missing authentication vulnerability in the /api/v1/validate/code endpoint that allows a remote, unauthenticated attacker to execute arbitrary code via crafted HTTP requests. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-48365 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Qlik Sense contains an HTTP tunneling vulnerability that allows an attacker to escalate privileges and execute HTTP requests on the backend server hosting the software. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-11680 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

ProjectSend contains an improper authentication vulnerability that allows a remote, unauthenticated attacker to enable unauthorized modification of the application's configuration via crafted HTTP requests to options.php. Successful exploitation allows attackers to create accounts, upload webshells, and embed malicious JavaScript. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-47575 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiManager contains a missing authentication vulnerability in the fgfmd daemon that allows a remote, unauthenticated attacker to execute arbitrary code or commands via specially crafted requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-23113 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS, FortiPAM, FortiProxy, and FortiWeb contain a format string vulnerability that allows a remote, unauthenticated attacker to execute arbitrary code or commands via specially crafted requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-21762 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS contains an out-of-bound write vulnerability that allows a remote unauthenticated attacker to execute code or commands via specially crafted HTTP requests. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-41265 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Qlik Sense contains an HTTP tunneling vulnerability that allows an attacker to escalate privileges and execute HTTP requests on the backend server hosting the software. — Apply remediations or mitigations per vendor instructions or discontinue use of the product if remediation or mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-27997 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Fortinet FortiOS and FortiProxy SSL-VPN contain a heap-based buffer overflow vulnerability which can allow an unauthenticated, remote attacker to execute code or commands via specifically crafted requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-6415 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco IOS, IOS XR, and IOS XE contain insufficient condition checks in the part of the code that handles Internet Key Exchange version 1 (IKEv1) security negotiation requests. contains an information disclosure vulnerability in the Internet Key Exchange version 1 (IKEv1) that could allow an attacker to retrieve memory contents. Successful exploitation could allow the attacker to retrieve memory contents, which can lead to information disclosure. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-42475 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Multiple versions of Fortinet FortiOS SSL-VPN contain a heap-based buffer overflow vulnerability which can allow an unauthenticated, remote attacker to execute arbitrary code or commands via specifically crafted requests. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-5521 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Multiple NETGEAR devices are prone to admin password disclosure via simple crafted requests to the web management server. — Apply updates per vendor instructions. If the affected device has since entered end-of-life, it should be disconnected if still in use.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2010-0738 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

The JMX-Console web application in JBossAs in Red Hat JBoss Enterprise Application Platform performs access control only for the GET and POST methods, which allows remote attackers to send requests to this application's GET handler by using a different method. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0703 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

An information disclosure vulnerability exists in the way that the Windows SMB Server handles certain requests, which could lead to information disclosure from the server. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-13927 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

The previous default setting for Airflow's Experimental API was to allow all API requests without authentication. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-11261 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Memory corruption due to improper check to return error when user application requests memory allocation of a huge size in Snapdragon Auto, Snapdragon Compute, Snapdragon Connectivity, Snapdragon Consumer IOT, Snapdragon Industrial IOT, Snapdragon Mobile, Snapdragon Voice & Music, Snapdragon Wearables — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-3161 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Cisco IP Phones contain an improper input validation vulnerability for HTTP requests. Exploitation could allow an attacker to execute code remotely with root privileges or cause a denial-of-service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: requests, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-8928 (2026-12-17)
**CVSS:** 0.0 | **Package:** requests | **Ecosystem:** PyPI

Temporary files left behind by aborted requests can fill the disk.

PHP stores uploaded files and buffered request bodies in temporary files before the script starts. The CGI, FPM and LiteSpeed SAPIs skip request shutdown when request startup fails, for example when parsing a multipart request excee

**ARTEX relevance score:** 30/100
**Reasons:** High-priority package: requests

**References:** https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p, http://www.openwall.com/lists/oss-security/2025/04/13/2

**Patch status:** None
