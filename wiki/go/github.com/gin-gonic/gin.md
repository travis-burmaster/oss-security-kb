# github.com/gin-gonic/gin (go)

**Registry:** pkg.go.dev
**Weekly Downloads:** unknown (as of 2026-04-12)
**Repository:** https://github.com/gin-gonic/gin
**Security Contact:** none listed
**Disclosure Policy:** none listed
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-12 | OpenClaw recurring review | package advisory history | manual | 4 clean public module vulnerabilities curated from OSV, GHSA, CVE, Go vuln entries, and upstream release / PR history; 1 additional OSV/GHSA package mapping was left out of the core table because the public references point primarily to `gin-contrib/cors` rather than core Gin itself | https://osv.dev/list?ecosystem=Go&q=github.com/gin-gonic/gin |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2020-36567 / GHSA-6vm3-jj99-7229 / GO-2020-0001 | High | Gin's default logger allowed unsanitized input, enabling remote log-line injection in applications that exposed attacker-controlled data to default logging paths. | 1.6.0 | https://github.com/advisories/GHSA-6vm3-jj99-7229 |
| CVE-2020-28483 / GHSA-h395-qcrw-5vmq / GO-2021-0052 | High | Applications using `ClientIP()` could mis-handle `X-Forwarded-For`, letting clients spoof source IP information when Gin was exposed directly or trusted-proxy settings were too permissive. | 1.7.7 | https://github.com/advisories/GHSA-h395-qcrw-5vmq |
| CVE-2023-26125 / GHSA-3vp4-m3rf-835h | Medium | Specially crafted `X-Forwarded-Prefix` input could lead to improper input validation and downstream cache-poisoning risk depending on deployment and application logic. | 1.9.0 | https://github.com/advisories/GHSA-3vp4-m3rf-835h |
| CVE-2023-29401 / GHSA-2c4m-59x9-fr2g / GO-2023-1737 | Medium | `Context.FileAttachment` did not properly sanitize the filename parameter, allowing crafted values to alter `Content-Disposition` behavior and serve attachments under unexpected names. | 1.9.1 | https://github.com/advisories/GHSA-2c4m-59x9-fr2g |

*Full CVE history: https://osv.dev/list?ecosystem=Go&q=github.com/gin-gonic/gin*

## Security Posture Notes

- Gin sits on multiple trust boundaries at once: request routing, proxy-header interpretation, attachment/header generation, and default logging. Its advisory history reflects exactly those edges.
- The clearest recurring public bug class is boundary confusion around HTTP metadata: `X-Forwarded-For`, `X-Forwarded-Prefix`, and `Content-Disposition` handling all produced security-relevant behavior when applications trusted framework defaults or attacker-controlled header values.
- Upstream release notes provide useful fix anchors: v1.6.0 includes the log-injection mitigation, v1.7.7 explicitly calls out the `X-Forwarded-For` / `CVE-2020-28483` fix, v1.9.0 references the `X-Forwarded-Prefix` security work, and v1.9.1 includes the `FileAttachment` escaping fix.
- Exploitability varies sharply by deployment pattern. Several advisories become much more meaningful when apps are internet-facing, rely on proxy-derived client identity, or pass untrusted values into file-download helpers.
- One additional OSV / GHSA record (`GHSA-869c-j7wc-8jqv` / `CVE-2019-25211`) currently maps to the Gin package name but the cited public references point primarily to `gin-contrib/cors`. This pass did not treat it as a clean core-Gin vulnerability claim.

## Dependencies of Note

- `gin-contrib/cors` now has its own KB page and should be reviewed separately when applications use Gin's first-party CORS middleware; `CVE-2019-25211` maps cleanly to that module's wildcard-origin parsing logic rather than to core Gin alone.
- Reverse proxies, load balancers, and ingress layers materially affect the real-world impact of the forwarded-header and client-IP issues on this page.
- Go's standard `net/http` stack and transitive HTTP/2 components remain adjacent risk surfaces even when the published flaw is recorded against Gin.

## Open Questions

- Should this page eventually separate core-framework bugs from middleware-adjacent advisories even more explicitly so shared-ecosystem package boundaries stay easier to audit?
- Are there public maintainer-authored hardening notes on trusted proxies, header sanitization, or safe file-download patterns worth citing in a later pass?
- Are there other first-party Gin ecosystem modules with enough public advisory history to deserve companion pages?

## Related Pages

- [[go/github.com/gin-contrib/cors]]
- [[go/index]]

---
*Last updated: 2026-04-17 | Sources: 10 (OSV package query, four GHSA advisory pages, three public Go / upstream release references, two upstream issue / PR threads)*

---

## CVE-2025-4123 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Grafana contains a cross-site scripting involving client-side path traversal and an open redirect vulnerability where an attacker could redirect a user to a site hosting a malicious frontend plugin, resulting in arbitrary JavaScript execution in the user’s browser. If the Grafana Image Renderer plugin is installed, the open redirect could also enable server-side request forgery and unauthorized reading of resources. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: OPEN_REDIRECT, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-111793 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Openwave Messaging Limited Webtop Media Transcoder contains an incorrect resource transfer between spheres vulnerability that may allow an authenticated user to process and convert unintended document types if bypassing the Webmail experience. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-87886 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Acronis Backup plugin for cPanel & WHM and extension for Plesk contains an incorrect default permissions vulnerability that could allow for privilege escalation. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-75650 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Adobe Commerce and Magento Open Source contain an improper neutralization of special elements used in a template engine vulnerability that could allow an attacker to execute arbitrary code. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1068 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft SQL Server contains a remote code execution vulnerability that could allow an attacker to execute code in the context of the SQL Server Database Engine service account. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-60137 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress Core contains a SQL injection vulnerability when a plugin or theme passes untrusted input to the parameter. This vulnerability can be chained with CVE-2026-63030 to allow an unauthenticated attacker to gain remote code execution on default WordPress installations. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-48558 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

SimpleHelp contains an authentication bypass vulnerability in the OIDC authentication flow. When OIDC authentication is configured, identity tokens submitted during login are accepted without verifying their cryptographic signature. In a vulnerable configuration, a remote, unauthenticated attacker can submit a forged token containing arbitrary identity claims to obtain a fully authenticated technician session. In some configurations, this may also allow bypass of multi-factor authentication. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-48172 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

LiteSpeed cPanel Plugin contains privilege escalation vulnerability that is exposed via the user-end cPanel plugin, which can be abused by any cPanel user account to execute arbitrary scripts with root privileges. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-41940 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WebPros cPanel & WHM (WebHost Manager) and WP2 (WordPress Squared) contain an authentication bypass vulnerability in the login flow that allows unauthenticated remote attackers to gain unauthorized access to the control panel. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-2749 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Kentico Xperience contains a path traversal vulnerability that could allow an authenticated user's Staging Sync Server to upload arbitrary data to path relative locations. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-20337 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Identity Services Engine contains an injection vulnerability in a specific API of Cisco ISE and Cisco ISE-PIC due to insufficient validation of user-supplied input allowing an attacker to exploit this vulnerability by submitting a crafted API request. Successful exploitation could allow an attacker to perform remote code execution and obtaining root privileges on an affected device. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-20281 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Identity Services Engine contains an injection vulnerability in a specific API of Cisco ISE and Cisco ISE-PIC due to insufficient validation of user-supplied input allowing an attacker to exploit this vulnerability by submitting a crafted API request. Successful exploitation could allow an attacker to perform remote code execution and obtaining root privileges on an affected device. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-7262 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Kingsoft WPS Office contains a path traversal vulnerability in promecefpluginhost.exe on Windows that allows an attacker to load an arbitrary Windows library. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-38178 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Scripting Engine contains a memory corruption vulnerability that allows unauthenticated attacker to initiate remote code execution via a specially crafted URL. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-20017 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

D-Link DSL-2750B devices contain a command injection vulnerability that allows remote, unauthenticated command injection via the login.cgi cli parameter. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-34362 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Progress MOVEit Transfer contains a SQL injection vulnerability that could allow an unauthenticated attacker to gain unauthorized access to MOVEit Transfer's database. Depending on the database engine being used (MySQL, Microsoft SQL Server, or Azure SQL), an attacker may be able to infer information about the structure and contents of the database in addition to executing SQL statements that alter or delete database elements. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-28810 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ADSelfService Plus contains an unspecified vulnerability allowing for remote code execution when performing a password change or reset. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-47966 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Multiple Zoho ManageEngine products contain an unauthenticated remote code execution vulnerability due to the usage of an outdated third-party dependency, Apache Santuario. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-44877 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

CWP Control Web Panel (formerly CentOS Web Panel) contains an OS command injection vulnerability that allows remote attackers to execute commands via shell metacharacters in the login parameter. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-35405 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine PAM360, Password Manager Pro, and Access Manager Plus contain an unspecified vulnerability that allows for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-2386 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

SQL injection vulnerability in the UDDI server in SAP NetWeaver J2EE Engine 7.40 allows remote attackers to execute arbitrary SQL commands via unspecified vectors. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-16057 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The login_mgr.cgi script in D-Link DNS-320 is vulnerable to remote code execution. — The impacted product is end-of-life and should be disconnected if still in use.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-38646 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Office Access Connectivity Engine contains an unspecified vulnerability which can allow for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1003030 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Jenkins Matrix Project plugin contains a vulnerability which can allow users to escape the sandbox, opening opportunity to perform remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8373 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A remote code execution vulnerability exists in the way that the scripting engine handles objects in memory in Internet Explorer. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2015-3035 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Directory traversal vulnerability in multiple TP-Link Archer devices allows remote attackers to read arbitrary files via a .. (dot dot) in the PATH_INFO to login/. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: DIRECTORY_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21973 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

VMware vCenter Server and Cloud Foundation Server contain a SSRF vulnerability due to improper validation of URLs in a vCenter Server plugin. This allows for information disclosure. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SSRF, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8298 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The ChakraCore scripting engine contains a type confusion vulnerability which can allow for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-8540 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Microsoft Malware Protection Engine running on Microsoft Forefront and Microsoft Defender on Microsoft Windows Server 2008 SP2 and R2 SP1, Windows 7 SP1, Windows 8.1, Windows Server 2012 Gold and R2, Windows RT 8.1, Windows 10 Gold, 1511, 1607, and 1703, and Windows Server 2016, Microsoft Exchange Server 2013 and 2016, does not properly scan a specially crafted file leading to memory corruption. aka "Microsoft Malware Protection Engine Remote Code Execution Vulnerability". — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0752 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A remote code execution vulnerability exists in the way that the scripting engine handles objects in memory in Internet Explorer — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8174 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A remote code execution vulnerability exists in the way that the VBScript engine handles objects in memory, aka "Windows VBScript Engine Remote Code Execution" — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-9791 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Struts 1 plugin in Apache Struts might allow remote code execution via a malicious field value passed in a raw message to the ActionMessage. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-37415 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ServiceDesk Plus before 11302 is vulnerable to authentication bypass that allows a few REST-API URLs without authentication — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-44077 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ServiceDesk Plus before 11306, ServiceDesk Plus MSP before 10530, and SupportCenter Plus before 11014 are vulnerable to unauthenticated remote code execution — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-9805 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache Struts REST Plugin uses an XStreamHandler with an instance of XStream for deserialization without any type filtering, which can lead to remote code execution when deserializing XML payloads. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: DESERIALIZATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-41773 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache HTTP Server contains a path traversal vulnerability that allows an attacker to perform remote code execution if files outside directories configured by Alias-like directives are not under default �require all denied� or if CGI scripts are enabled. The original patch issued under this CVE ID is insufficient, please review remediation information under CVE-2021-42013. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-11580 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Atlassian Crowd and Crowd Data Center contain a remote code execution vulnerability resulting from a pdkinstall development plugin being incorrectly enabled in release builds. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8653 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability due to how the Scripting Engine handles objects in memory, leading to remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0541 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft MSHTML engine contains an improper input validation vulnerability that allows for remote code execution vulnerability. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0674 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability due to the way the Scripting Engine handles objects in memory. Successful exploitation could allow remote code execution in the context of the current user. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1367 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability in how the scripting engine handles objects in memory. Successful exploitation allows for remote code execution in the context of the current user. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0968 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability due to how the Scripting Engine handles objects in memory, leading to remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-15949 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Nagios XI contains a remote code execution vulnerability in which a user can modify the check_plugin executable and insert malicious commands to execute as root. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-3643 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

SolarWinds Virtualization Manager allows for privilege escalation through leveraging a misconfiguration of sudo. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-6327 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Symantec Messaging Gateway contains an unspecified vulnerability which can allow for remote code execution. With the ability to perform remote code execution, an attacker may also desire to perform privilege escalating actions. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21972 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

VMware vCenter Server vSphere Client contains a remote code execution vulnerability in a vCenter Server plugin which allows an attacker with network access to port 443 to execute commands with unrestricted privileges on the underlying operating system. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-25213 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress File Manager plugin contains a remote code execution vulnerability that allows unauthenticated users to execute PHP code and upload malicious files on a target site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-9978 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress Social Warfare plugin contains a cross-site scripting (XSS) vulnerability that allows for remote code execution. This vulnerability affects Social Warfare and Social Warfare Pro. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-40539 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ADSelfService Plus contains an authentication bypass vulnerability affecting the REST API URLs which allow for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-10189 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine Desktop Central contains a file upload vulnerability that allows for unauthenticated remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-16232 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Check Point SmartConsole contains an improper authentication vulnerability which could allow an unauthenticated remote attacker to obtain an application login token and use it to authenticate with full administrative privileges. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2023-33246 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Several components of Apache RocketMQ, including NameServer, Broker, and Controller, are exposed to the extranet and lack permission verification. An attacker can exploit this vulnerability by using the update configuration function to execute commands as the system users that RocketMQ is running as or achieve the same effect by forging the RocketMQ protocol content. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2018-13374 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Fortinet FortiOS and FortiADC contain an improper access control vulnerability that allows attackers to obtain the LDAP server login credentials configured in FortiGate by pointing a LDAP server connectivity test request to a rogue LDAP server. — Apply updates per vendor instructions.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2017-9841 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

PHPUnit allows remote attackers to execute arbitrary PHP code via HTTP POST data beginning with a "<?php " substring, as demonstrated by an attack on a site with an exposed /vendor folder, i.e., external access to the /vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php URI. — Apply updates per vendor instructions.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2020-12812 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Fortinet FortiOS SSL VPN contains an improper authentication vulnerability that may allow a user to login successfully without being prompted for the second factor of authentication (FortiToken) if they change the case in their username. — Apply updates per vendor instructions.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-110683 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 9.8 | **Package:** gin | **Ecosystem:** Go

The RSVPMaker plugin for WordPress is vulnerable to unauthorized modification of data that can lead to privilege escalation due to a missing capability check in all versions up to, and including, 12.3.7 This makes it possible for unauthenticated attackers to update arbitrary options on the WordPress

**ARTEX relevance score:** 90/100
**Reasons:** CVSS 9.8 (Critical), High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION

**References:** https://plugins.trac.wordpress.org/browser/rsvpmaker/tags/12.2.4/rsvpmaker-api-endpoints.php#L1940, https://plugins.trac.wordpress.org/browser/rsvpmaker/tags/12.2.4/rsvpmaker-api-endpoints.php#L1946, https://plugins.trac.wordpress.org/browser/rsvpmaker/tags/12.2.4/rsvpmaker-api-endpoints.php#L1957

**Patch status:** None

---

## CVE-2026-131530 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco AsyncOS Software for Cisco Secure Email Gateway contains an improper neutralization of directives in dynamically evaluated code vulnerability in the Anti-Spam engine's email-header parsing logic. An unauthenticated remote attacker can send a crafted email containing arbitrary code in certain SMTP headers, which may result in root-level command execution on the underlying operating system. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-87887 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Acronis Backup plugin for cPanel & WHM and Acronis Backup extension for Plesk contain an incorrect authorization vulnerability that allows for sensitive information disclosure. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-61500 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-10441 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Synology DSM contains an improper encoding or escaping of output vulnerability in the system plugin daemon in Synology BeeStation OS (BSM) that could allow a remote attacker to execute arbitrary code via unspecified vectors. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-119977 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress WordPress Core contains a time-of-check time-of-use (TOCTOU) race condition vulnerability that could allow unauthenticated attackers to execute code on the server during the upgrade window. This is due to predictable, web-accessible staging paths used during full-package core upgrades. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-41709 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Broadcom VMWare ESX contains an insufficient logging vulnerability that could allow a malicious actor with admin access to perform certain operations without being logged. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-96654 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Plex Media Server contains an improper neutralization of encoded URI schemes in a web page vulnerability that could allow an attacker to call other plugins' functions and supply their own parameters. This vulnerability can be chained with CVE-2026-96652, CVE-2026-96655, and CVE-2026-96656. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-76460 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Identity Services Engine (ISE) and Cisco ISE Passive Identity Connector (ISE-PIC) contain an incorrect use of privileged APIs vulnerability that could allow an unauthenticated, remote attacker to gain unauthorized access to the affected device by bypassing the web-based management interface. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-55255 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Langflow contains an authorization bypass through user-controlled key vulnerability which allows an authenticated attacker to execute any flow belonging to another user by specifying the victim's flow ID in the request. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-54420 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

LiteSpeed cPanel plugin contains a UNIX symbolic link (Symlink) following vulnerability that could allow a user with FTP or web shell access on a shared hosting server running CloudLinux/CageFS. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-59718 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Fortinet FortiOS, FortiSwitchMaster, FortiProxy, and FortiWeb contain an improper verification of cryptographic signature vulnerability that may allow an unauthenticated attacker to bypass the FortiCloud SSO login authentication via a crafted SAML message. Please be aware that CVE-2025-59719 pertains to the same problem and is mentioned in the same vendor advisory. Ensure to apply all patches mentioned in the advisory. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2011-3402 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Kernel contains an unspecified vulnerability in the TrueType font parsing engine in win32k.sys in the kernel-mode drivers that allows remote attackers to execute arbitrary code via crafted font data in a Word document or web page. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-10585 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium contains a type confusion vulnerability in the V8 JavaScript and WebAssembly engine. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-30397 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Scripting Engine contains a type confusion vulnerability that allows an unauthorized attacker to execute code over a network via a specially crafted URL. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-3393 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Palo Alto Networks PAN-OS contains a vulnerability in parsing and logging malicious DNS packets in the DNS Security feature that, when exploited, allows an unauthenticated attacker to remotely reboot the firewall. Repeated attempts to trigger this condition will cause the firewall to enter maintenance mode. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-55956 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cleo Harmony, VLTrader, and LexiCom, which are managed file transfer products, contain an unrestricted file upload vulnerability that could allow an unauthenticated user to import and execute arbitrary bash or PowerShell commands on the host system by leveraging the default settings of the Autorun directory. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2014-2120 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Adaptive Security Appliance (ASA) contains a cross-site scripting (XSS) vulnerability in the WebVPN login page. This vulnerability allows remote attackers to inject arbitrary web script or HTML via an unspecified parameter. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-38217 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Mark of the Web (MOTW) contains a protection mechanism failure vulnerability that allows an attacker to bypass MOTW-based defenses. This can result in a limited loss of integrity and availability of security features such as Protected View in Microsoft Office, which rely on MOTW tagging. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-23692 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Rejetto HTTP File Server contains an improper neutralization of special elements used in a template engine vulnerability. This allows a remote, unauthenticated attacker to execute commands on the affected system by sending a specially crafted HTTP request. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-4761 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an unspecified out-of-bounds memory write vulnerability via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-40655 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

D-Link DIR-605 routers contain an information disclosure vulnerability that allows attackers to obtain a username and password by forging a post request to the /getcfg.php page. — This vulnerability affects legacy D-Link products. All associated hardware revisions have reached their end-of-life (EOL) or end-of-service (EOS) life cycle and should be retired and replaced per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-0519 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds memory access vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-3079 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-2033 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-4262 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-3723 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19323 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GPCIDrv and GDrv low-level drivers in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU expose functionality to read and write arbitrary physical memory. This could be leveraged by a local attacker to elevate privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19322 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GPCIDrv and GDrv low-level drivers in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU II expose functionality to read/write data from/to IO ports. This could be leveraged in a number of ways to ultimately run code with elevated privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19321 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GPCIDrv and GDrv low-level drivers in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU II expose functionality to read and write arbitrary physical memory. This could be leveraged by a local attacker to elevate privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19320 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GDrv low-level driver in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU II exposes ring0 memcpy-like functionality that could allow a local attacker to take complete control of the affected system. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2011-1823 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The vold volume manager daemon in Android kernel trusts messages from a PF_NETLINK socket, which allows an attacker to execute code and gain root privileges. This vulnerability is associated with GingerBreak and Exploit.AndroidOS.Lotoor. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-5825 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds write vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-6065 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an integer overflow vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-17480 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains out-of-bounds write vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-17463 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an unspecified vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-5070 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-5030 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a memory corruption vulnerability that allows a remote attacker to execute code via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-5198 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds memory access vulnerability that allows a remote attacker to perform read/write operations, leading to code execution, via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-1646 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds read vulnerability that allows a remote attacker to cause a denial of service or possibly have another unspecified impact via crafted JavaScript code. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2015-4495 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Moxilla Firefox allows remote attackers to bypass the Same Origin Policy to read arbitrary files or gain privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2013-3993 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Certain APIs within BigInsights can take invalid input that might allow attackers unauthorized access to read, write, modify, or delete data. — The impacted product is end-of-life and should be disconnected if still in use.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-3298 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

An information disclosure vulnerability exists when the Microsoft Internet Messaging API improperly handles objects in memory. An attacker who successfully exploited this vulnerability could allow the attacker to test for the presence of files on disk. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1003029 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Jenkins Script Security Plugin contains a protection mechanism failure, allowing an attacker to bypass the sandbox. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-1364 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-1096 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-7201 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Chakra JavaScript scripting engine in Microsoft Edge allows remote attackers to execute remote code or cause a denial of service (memory corruption) via a crafted web site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-7200 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Chakra JavaScript scripting engine in Microsoft Edge allows remote attackers to execute remote code or cause a denial of service (memory corruption) via a crafted web site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-0189 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Microsoft JScript nd VBScript engines, as used in Internet Explorer and other products, allow attackers to execute remote code or cause a denial of service (memory corruption) via a crafted web site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2015-1427 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Groovy scripting engine in Elasticsearch allows remote attackers to bypass the sandbox protection mechanism and execute arbitrary shell commands. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2010-4345 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Exim allows local users to gain privileges by leveraging the ability of the exim user account to specify an alternate configuration file with a directive that contains arbitrary commands. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-0180 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A vulnerability in the Login Enhancements (Login Block) feature of Cisco IOS Software could allow an unauthenticated, remote attacker to trigger a reload of an affected system, resulting in a denial of service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-0179 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A vulnerability in the Login Enhancements (Login Block) feature of Cisco IOS Software could allow an unauthenticated, remote attacker to trigger a reload of an affected system, resulting in a denial of service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-0154 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A vulnerability in the crypto engine of the Cisco Integrated Services Module for VPN (ISM-VPN) running Cisco IOS Software could allow an unauthenticated, remote attacker to cause a denial-of-service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2011-3544 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

An access control vulnerability exists in the Applet Rhino Script Engine component of Oracle's Java Runtime Environment allows an attacker to remotely execute arbitrary code. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2002-0367 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

smss.exe debugging subsystem in Microsoft Windows does not properly authenticate programs that connect to other programs, which allows local users to gain administrator or SYSTEM privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-22991 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Traffic Management Microkernel of BIG-IP ASM Risk Engine has a buffer overflow vulnerability, leading to a bypassing of URL-based access controls. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-4102 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a use-after-free vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-40438 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A crafted request uri-path can cause mod_proxy to forward the request to an origin server choosen by the remote user. This issue affects Apache HTTP Server 2.4.48 and earlier. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-8655 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

EyesOfNetwork contains an improper privilege management vulnerability that may allow a user to run commands as root via a crafted Nmap Scripting Engine (NSE) script to nmap7. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-16009 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-30632 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds write vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-16013 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an inappropriate implementation vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21148 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a heap buffer overflow vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-30551 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-37975 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a use-after-free vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-6418 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-38003 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine has a bug in JSON.stringify, where the internal TheHole value can leak to script code, causing memory corruption. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21224 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21220 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an improper input validation vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-30563 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-4716 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

IBM Planning Analytics is vulnerable to a configuration overwrite that allows an unauthenticated user to login as "admin", and then execute code as root or SYSTEM via TM1 scripting. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-7269 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Server 2003 R2 contains a buffer overflow vulnerability in Internet Information Services (IIS) 6.0 which allows remote attackers to execute code via a long header beginning with "If: <http://" in a PROPFIND request. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-34448 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Scripting Engine contains an unspecified vulnerability that allows for memory corruption. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-16651 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Roundcube Webmail contains a file disclosure vulnerability caused by insufficient input validation in conjunction with file-based attachment plugins, which are used by default. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-18988 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

TeamViewer Desktop allows for bypass of remote-login access control because the same AES key is used for different customers' installations. If an attacker were to know this key, they could decrypt protected information stored in registry or configuration files or decryption of the Unattended Access password to the system (which allows for remote login to the system). — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-8599 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Trend Micro Apex One and OfficeScan server contain a vulnerable EXE file that could allow a remote attacker to write data to a path on affected installations and bypass root login. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-11738 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress Snap Creek Duplicator plugin contains a file download vulnerability when an administrator creates a new copy of their site that allows an attacker to download the generated files from their Wordpress dashboard. This vulnerability affects Duplicator and Dulplicator Pro. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-8394 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ServiceDesk Plus (SDP) contains an unspecified vulnerability that allows remote users to upload files via login page customization. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-125299 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.5 | **Package:** gin | **Ecosystem:** Go

The Houzez theme for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.4.4 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present 

**ARTEX relevance score:** 75/100
**Reasons:** CVSS 7.5 (High), High-priority package: gin, ARTEX-relevant type: DESERIALIZATION

**References:** https://themeforest.net/item/houzez-real-estate-wordpress-theme/15752549, https://www.wordfence.com/threat-intel/vulnerabilities/id/3644a387-5f38-4b06-8530-76c8fe797859?source=cve

**Patch status:** None

---

## CVE-2026-132205 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.2 | **Package:** gin | **Ecosystem:** Go

The YITH WooCommerce Subscription plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name / billing_address.last_name' parameter in all versions up to, and including, 4.24.0 due to insufficient input sanitization and output escaping. This makes it possib

**ARTEX relevance score:** 75/100
**Reasons:** CVSS 7.2 (High), High-priority package: gin, ARTEX-relevant type: RCE

**References:** https://plugins.trac.wordpress.org/browser/yith-woocommerce-subscription/tags/4.23.0/includes/admin/class-ywsbs-subscription-list-table.php#L133, https://plugins.trac.wordpress.org/browser/yith-woocommerce-subscription/tags/4.23.0/includes/class-ywsbs-subscription-order.php#L87, https://plugins.trac.wordpress.org/browser/yith-woocommerce-subscription/tags/4.23.0/includes/class-ywsbs-subscription-user.php#L151

**Patch status:** None

---

## CVE-2026-129097 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 6.5 | **Package:** gin | **Ecosystem:** Go

The Cloudinary – Deliver Images and Videos at Scale plugin for WordPress is vulnerable to generic SQL Injection via the 'search' parameter in all versions up to, and including, 3.3.9 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL qu

**ARTEX relevance score:** 60/100
**Reasons:** CVSS 6.5 (Medium), High-priority package: gin, ARTEX-relevant type: SQL_INJECTION

**References:** https://plugins.trac.wordpress.org/browser/cloudinary-image-management-and-manipulation-in-the-cloud-cdn/tags/3.3.9/php/assets/class-rest-assets.php#L337, https://plugins.trac.wordpress.org/browser/cloudinary-image-management-and-manipulation-in-the-cloud-cdn/tags/3.3.9/php/assets/class-rest-assets.php#L445, https://plugins.trac.wordpress.org/browser/cloudinary-image-management-and-manipulation-in-the-cloud-cdn/tags/3.3.9/php/assets/class-rest-assets.php#L454

**Patch status:** None

---

## CVE-2025-71499 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.8 | **Package:** gin | **Ecosystem:** Go

Graphviz before 16.1.1 contains a heap-based buffer overflow vulnerability in the dot layout engine because make_aux_edge in lib/dotgen/position.c clamps overlong auxiliary edge lengths instead of failing. Attackers can supply a crafted DOT file with huge fontsize or height values to trigger integer

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 7.8 (High), High-priority package: gin

**References:** https://gitlab.com/graphviz/graphviz/-/blob/16.1.0/lib/dotgen/position.c#L183-L199, https://gitlab.com/graphviz/graphviz/-/commit/73c1fd4d19bebb9d26fe02bdfcf5b131c7d41816, https://gitlab.com/graphviz/graphviz/-/commit/f86899fcc07151562135b9c65343c0cd8b50c902

**Patch status:** None

---

## CVE-2026-123126 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 8.0 | **Package:** gin | **Ecosystem:** Go

The Export WordPress Pages to Static HTML & PDF — Static Site Export plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.0.8.1 via the `download_asset()` function. This is due to a raw strpos-based same-origin check that is bypassed by userinfo URLs, c

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 8.0 (High), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/export-wp-page-to-static-html/tags/6.0.8.1/includes/class-exporter.php#L1393, https://plugins.trac.wordpress.org/browser/export-wp-page-to-static-html/tags/6.0.8.1/includes/class-exporter.php#L1440, https://plugins.trac.wordpress.org/browser/export-wp-page-to-static-html/tags/6.0.8.1/includes/class-exporter.php#L967

**Patch status:** None

---

## CVE-2026-124075 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.2 | **Package:** gin | **Ecosystem:** Go

The Country and State Selection Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<id>.1 and input_<id>.2' parameter in all versions up to, and including, 1.3 due to insufficient input sanitization and output escaping. This makes it possible for

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 7.2 (High), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/gforms-addon-for-country-and-state-selection/tags/1.2/includes/class-gf-cws-admin-fields.php#L254, https://plugins.trac.wordpress.org/browser/gforms-addon-for-country-and-state-selection/tags/1.2/includes/class-gf-cws-admin-fields.php#L51, https://plugins.trac.wordpress.org/changeset/3872234/gforms-addon-for-country-and-state-selection/trunk/includes/class-gf-cws-admin-fields.php

**Patch status:** None

---

## CVE-2026-131860 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.2 | **Package:** gin | **Ecosystem:** Go

The PeproDev Ultimate Invoice plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_email' parameter in all versions up to, and including, 3.2.50 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject ar

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 7.2 (High), High-priority package: gin

**References:** https://github.com/peprodev/ultimate-invoice/releases/tag/v3.2.53, https://plugins.trac.wordpress.org/browser/pepro-ultimate-invoice/tags/3.2.50/include/admin/class-column.php#L146, https://plugins.trac.wordpress.org/browser/pepro-ultimate-invoice/tags/3.2.50/include/admin/class-column.php#L148

**Patch status:** None

---

## CVE-2026-135619 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 6.5 | **Package:** gin | **Ecosystem:** Go

The ووسلام – همگام سازی ووکامرس و باسلام plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 1.10.59 via the 'sync_basalam_settings[token]' parameter. This makes it possible for authenticated attackers, with contributor-level access and above, t

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 6.5 (Medium), High-priority package: gin, Credential/secret exposure

**References:** https://plugins.trac.wordpress.org/browser/sync-basalam/tags/1.10.51/includes/Registrar/AdminRegistrar.php#L402, https://plugins.trac.wordpress.org/browser/sync-basalam/tags/1.10.51/includes/Registrar/AdminRegistrar.php#L59, https://plugins.trac.wordpress.org/browser/sync-basalam/tags/1.10.51/includes/Utilities/ChatWidget.php#L11

**Patch status:** None

---

## CVE-2026-136456 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache Pinot versions 1.0.0 through 1.6.0 have an authentication bypass affecting broker administration when ZooKeeper-backed Basic Auth is enabled on the broker. In Pinot 1.6.0, a caller who can reach the broker administration API without passing an independent authentication check can read protect

**ARTEX relevance score:** 50/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS

**References:** https://github.com/apache/pinot/pull/20370, https://lists.apache.org/thread/mtnd0bzpq2r2qkfx05n6r78m59r0xgst

**Patch status:** None

---

## CVE-2026-138353 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

When broker table-level access control is enabled, the Apache Pinot single-stage query engine can omit a dimension table from the authorization checks for a partitioned subquery. An authenticated user with permission to query a source table can infer information from a dimension table they lack perm

**ARTEX relevance score:** 50/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE

**References:** https://github.com/apache/pinot/pull/20373, https://lists.apache.org/thread/96hm7g0wpts42ds0r99t097901lw045c

**Patch status:** None

---

## CVE-2026-140135 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Missing authorization in the Apache Pinot multi-stage query engine can expose data from physical tables behind a logical table. In deployments that enforce table permissions, an authenticated user with permission to query a logical table can receive data from its backing tables without READ permissi

**ARTEX relevance score:** 50/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE

**References:** https://github.com/apache/pinot/pull/20456, https://lists.apache.org/thread/qvq9ms6gd23mm2fb4gqfkq67dyl70z37

**Patch status:** None

---

## CVE-2026-124076 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The WP Affiliate Disclosure plugin for WordPress is vulnerable to Stored Cross-Site Scripting in versions up to, and including, 1.4.1 This is due to a combination of three defects: (1) the 'wpadcb-update-overview' AJAX handler lacks any capability or nonce check and mints a valid 'wpadcb_start_wizar

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/wp-affiliate-disclosure/tags/1.4.1/builder/settings-page/controller.php#L362, https://plugins.trac.wordpress.org/browser/wp-affiliate-disclosure/tags/1.4.1/builder/settings-page/controller.php#L378, https://plugins.trac.wordpress.org/browser/wp-affiliate-disclosure/tags/1.4.1/builder/start-wizard/controller.php#L104

**Patch status:** None

---

## CVE-2026-125989 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Event Post plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'event_status' parameter in all versions up to, and including, 6.1.3 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access 

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/event-post/tags/6.1.3/eventpost.php#L1544, https://plugins.trac.wordpress.org/browser/event-post/tags/6.1.3/eventpost.php#L1842, https://plugins.trac.wordpress.org/browser/event-post/tags/6.1.3/eventpost.php#L2251

**Patch status:** None

---

## CVE-2026-132228 (2026-12-17)
**CVSS:** 5.3 | **Package:** gin | **Ecosystem:** Go

The Hustle – Email Marketing, Lead Generation, Optins, Popups plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 7.8.14.6 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthen

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 5.3 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/wordpress-popup/tags/7.8.14.6/inc/front/hustle-module-front-ajax.php#L1219, https://plugins.trac.wordpress.org/browser/wordpress-popup/tags/7.8.14.6/inc/front/hustle-module-front-ajax.php#L28, https://plugins.trac.wordpress.org/browser/wordpress-popup/tags/7.8.14.6/inc/hustle-sshare-model.php#L464

**Patch status:** None

---

## CVE-2026-135632 (2026-12-17)
**CVSS:** 5.4 | **Package:** gin | **Ecosystem:** Go

The Forminator Forms – Contact Form, Payment Form & Custom Form Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'postdata-<id>-post-content' parameter in all versions up to, and including, 1.58.6 due to insufficient input sanitization and output escaping. This makes

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 5.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/forminator/tags/1.58.6/library/abstracts/abstract-class-front-action.php#L127, https://plugins.trac.wordpress.org/browser/forminator/tags/1.58.6/library/class-core.php#L823, https://plugins.trac.wordpress.org/browser/forminator/tags/1.58.6/library/fields/postdata.php#L1037

**Patch status:** None

---

## CVE-2026-135635 (2026-12-17)
**CVSS:** 6.1 | **Package:** gin | **Ecosystem:** Go

The Make Paths Relative plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.1.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web s

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.1 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/make-paths-relative/tags/2.1.0/includes/class-make-paths-relative-frontend.php#L143, https://plugins.trac.wordpress.org/browser/make-paths-relative/tags/2.1.0/includes/class-make-paths-relative-frontend.php#L169, https://plugins.trac.wordpress.org/browser/make-paths-relative/tags/2.1.0/includes/class-make-paths-relative-frontend.php#L49

**Patch status:** None

---

## CVE-2026-136207 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Email Encoder – Protect Email Addresses and Phone Numbers plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'content' parameter in all versions up to, and including, 2.5.7 due to insufficient input sanitization and output escaping. This makes it possible for aut

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/email-encoder-bundle/tags/2.5.6/core/includes/assets/js/encoder-form.js#L5, https://plugins.trac.wordpress.org/browser/email-encoder-bundle/tags/2.5.6/core/includes/assets/js/encoder-form.js#L55, https://plugins.trac.wordpress.org/browser/email-encoder-bundle/tags/2.5.6/core/includes/assets/js/encoder-form.js#L65

**Patch status:** None

---

## CVE-2026-136529 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Knowledge Base documentation & wiki plugin – BasePress Docs plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'form[section-icon-class]' parameter in all versions up to, and including, 2.17.0.3 due to insufficient input sanitization and output escaping. This makes it poss

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/basepress/trunk/admin/class-basepress-sections-page.php#L400, https://plugins.trac.wordpress.org/browser/basepress/trunk/admin/class-basepress-sections-page.php#L429, https://plugins.trac.wordpress.org/browser/basepress/trunk/admin/class-basepress-sections-page.php#L689

**Patch status:** None

---

## CVE-2026-136593 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Speed Kit plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'parameter[bbqPassword] (and parameter[bbqUsername])' parameter in all versions up to, and including, 2.0.2 due to insufficient input sanitization and output escaping. This makes it possible for authenticated att

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/baqend/tags/2.0.2/includes/Controller/AdminController.php#L384, https://plugins.trac.wordpress.org/browser/baqend/tags/2.0.2/includes/Controller/AjaxController.php#L173, https://plugins.trac.wordpress.org/browser/baqend/tags/2.0.2/includes/Plugin.php#L355

**Patch status:** None

---

## CVE-2026-136605 (2026-12-17)
**CVSS:** 5.4 | **Package:** gin | **Ecosystem:** Go

The WP EXtra – One Click Optimize plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 8.7.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbit

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 5.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/wp-extra/tags/8.7.1/assets/js/settings.js#L275, https://plugins.trac.wordpress.org/browser/wp-extra/tags/8.7.1/src/Modules/Common/SMTP.php#L258, https://plugins.trac.wordpress.org/browser/wp-extra/tags/8.7.1/src/Modules/Common/SMTP.php#L304

**Patch status:** None

---

## CVE-2026-140282 (2026-12-17)
**CVSS:** 4.3 | **Package:** gin | **Ecosystem:** Go

The WP Wand – AI Content Writer for OpenAI, Claude, Gemini, OpenRouter and Deepseek plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 2.1.2 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it po

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 4.3 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/ai-content-generation/tags/2.1.2/src/Rest/Controllers/AbstractController.php#L26, https://plugins.trac.wordpress.org/browser/ai-content-generation/tags/2.1.2/src/Rest/Controllers/SettingsController.php#L224, https://plugins.trac.wordpress.org/browser/ai-content-generation/tags/2.1.2/src/Rest/Controllers/SettingsController.php#L273

**Patch status:** None

---

## CVE-2026-136583 (2026-12-17)
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache Pinot 1.3.0 through 1.6.0 can disclose protected time-series results when the time-series query engine is enabled. The engine is disabled by default. A broker user with restricted table permissions can retrieve metric and dimension values from a table outside their grants if the configured la

**ARTEX relevance score:** 30/100
**Reasons:** High-priority package: gin

**References:** https://github.com/apache/pinot/pull/20369, https://github.com/apache/pinot/pull/20370, https://lists.apache.org/thread/44swrbgon7xm75rq54fc72339h0lr2jt

**Patch status:** None

---

## CVE-2025-4123 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Grafana contains a cross-site scripting involving client-side path traversal and an open redirect vulnerability where an attacker could redirect a user to a site hosting a malicious frontend plugin, resulting in arbitrary JavaScript execution in the user’s browser. If the Grafana Image Renderer plugin is installed, the open redirect could also enable server-side request forgery and unauthorized reading of resources. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-111793 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Openwave Messaging Limited Webtop Media Transcoder contains an incorrect resource transfer between spheres vulnerability that may allow an authenticated user to process and convert unintended document types if bypassing the Webmail experience. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-87886 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Acronis Backup plugin for cPanel & WHM and extension for Plesk contains an incorrect default permissions vulnerability that could allow for privilege escalation. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-75650 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Adobe Commerce and Magento Open Source contain an improper neutralization of special elements used in a template engine vulnerability that could allow an attacker to execute arbitrary code. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1068 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft SQL Server contains a remote code execution vulnerability that could allow an attacker to execute code in the context of the SQL Server Database Engine service account. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-60137 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress Core contains a SQL injection vulnerability when a plugin or theme passes untrusted input to the parameter. This vulnerability can be chained with CVE-2026-63030 to allow an unauthenticated attacker to gain remote code execution on default WordPress installations. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-48558 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

SimpleHelp contains an authentication bypass vulnerability in the OIDC authentication flow. When OIDC authentication is configured, identity tokens submitted during login are accepted without verifying their cryptographic signature. In a vulnerable configuration, a remote, unauthenticated attacker can submit a forged token containing arbitrary identity claims to obtain a fully authenticated technician session. In some configurations, this may also allow bypass of multi-factor authentication. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-48172 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

LiteSpeed cPanel Plugin contains privilege escalation vulnerability that is exposed via the user-end cPanel plugin, which can be abused by any cPanel user account to execute arbitrary scripts with root privileges. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-41940 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WebPros cPanel & WHM (WebHost Manager) and WP2 (WordPress Squared) contain an authentication bypass vulnerability in the login flow that allows unauthenticated remote attackers to gain unauthorized access to the control panel. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-2749 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Kentico Xperience contains a path traversal vulnerability that could allow an authenticated user's Staging Sync Server to upload arbitrary data to path relative locations. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-20337 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Identity Services Engine contains an injection vulnerability in a specific API of Cisco ISE and Cisco ISE-PIC due to insufficient validation of user-supplied input allowing an attacker to exploit this vulnerability by submitting a crafted API request. Successful exploitation could allow an attacker to perform remote code execution and obtaining root privileges on an affected device. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-20281 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Identity Services Engine contains an injection vulnerability in a specific API of Cisco ISE and Cisco ISE-PIC due to insufficient validation of user-supplied input allowing an attacker to exploit this vulnerability by submitting a crafted API request. Successful exploitation could allow an attacker to perform remote code execution and obtaining root privileges on an affected device. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-7262 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Kingsoft WPS Office contains a path traversal vulnerability in promecefpluginhost.exe on Windows that allows an attacker to load an arbitrary Windows library. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-38178 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Scripting Engine contains a memory corruption vulnerability that allows unauthenticated attacker to initiate remote code execution via a specially crafted URL. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-20017 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

D-Link DSL-2750B devices contain a command injection vulnerability that allows remote, unauthenticated command injection via the login.cgi cli parameter. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-34362 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Progress MOVEit Transfer contains a SQL injection vulnerability that could allow an unauthenticated attacker to gain unauthorized access to MOVEit Transfer's database. Depending on the database engine being used (MySQL, Microsoft SQL Server, or Azure SQL), an attacker may be able to infer information about the structure and contents of the database in addition to executing SQL statements that alter or delete database elements. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-28810 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ADSelfService Plus contains an unspecified vulnerability allowing for remote code execution when performing a password change or reset. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-47966 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Multiple Zoho ManageEngine products contain an unauthenticated remote code execution vulnerability due to the usage of an outdated third-party dependency, Apache Santuario. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-44877 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

CWP Control Web Panel (formerly CentOS Web Panel) contains an OS command injection vulnerability that allows remote attackers to execute commands via shell metacharacters in the login parameter. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: COMMAND_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-35405 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine PAM360, Password Manager Pro, and Access Manager Plus contain an unspecified vulnerability that allows for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-2386 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

SQL injection vulnerability in the UDDI server in SAP NetWeaver J2EE Engine 7.40 allows remote attackers to execute arbitrary SQL commands via unspecified vectors. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SQL_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-16057 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The login_mgr.cgi script in D-Link DNS-320 is vulnerable to remote code execution. — The impacted product is end-of-life and should be disconnected if still in use.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-38646 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Office Access Connectivity Engine contains an unspecified vulnerability which can allow for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1003030 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Jenkins Matrix Project plugin contains a vulnerability which can allow users to escape the sandbox, opening opportunity to perform remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8373 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A remote code execution vulnerability exists in the way that the scripting engine handles objects in memory in Internet Explorer. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2015-3035 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Directory traversal vulnerability in multiple TP-Link Archer devices allows remote attackers to read arbitrary files via a .. (dot dot) in the PATH_INFO to login/. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: DIRECTORY_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21973 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

VMware vCenter Server and Cloud Foundation Server contain a SSRF vulnerability due to improper validation of URLs in a vCenter Server plugin. This allows for information disclosure. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: SSRF, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8298 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The ChakraCore scripting engine contains a type confusion vulnerability which can allow for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-8540 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Microsoft Malware Protection Engine running on Microsoft Forefront and Microsoft Defender on Microsoft Windows Server 2008 SP2 and R2 SP1, Windows 7 SP1, Windows 8.1, Windows Server 2012 Gold and R2, Windows RT 8.1, Windows 10 Gold, 1511, 1607, and 1703, and Windows Server 2016, Microsoft Exchange Server 2013 and 2016, does not properly scan a specially crafted file leading to memory corruption. aka "Microsoft Malware Protection Engine Remote Code Execution Vulnerability". — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0752 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A remote code execution vulnerability exists in the way that the scripting engine handles objects in memory in Internet Explorer — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8174 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A remote code execution vulnerability exists in the way that the VBScript engine handles objects in memory, aka "Windows VBScript Engine Remote Code Execution" — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-9791 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Struts 1 plugin in Apache Struts might allow remote code execution via a malicious field value passed in a raw message to the ActionMessage. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-37415 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ServiceDesk Plus before 11302 is vulnerable to authentication bypass that allows a few REST-API URLs without authentication — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-44077 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ServiceDesk Plus before 11306, ServiceDesk Plus MSP before 10530, and SupportCenter Plus before 11014 are vulnerable to unauthenticated remote code execution — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-9805 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache Struts REST Plugin uses an XStreamHandler with an instance of XStream for deserialization without any type filtering, which can lead to remote code execution when deserializing XML payloads. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-41773 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache HTTP Server contains a path traversal vulnerability that allows an attacker to perform remote code execution if files outside directories configured by Alias-like directives are not under default �require all denied� or if CGI scripts are enabled. The original patch issued under this CVE ID is insufficient, please review remediation information under CVE-2021-42013. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-11580 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Atlassian Crowd and Crowd Data Center contain a remote code execution vulnerability resulting from a pdkinstall development plugin being incorrectly enabled in release builds. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-8653 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability due to how the Scripting Engine handles objects in memory, leading to remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-0541 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft MSHTML engine contains an improper input validation vulnerability that allows for remote code execution vulnerability. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0674 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability due to the way the Scripting Engine handles objects in memory. Successful exploitation could allow remote code execution in the context of the current user. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1367 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability in how the scripting engine handles objects in memory. Successful exploitation allows for remote code execution in the context of the current user. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-0968 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Internet Explorer contains a memory corruption vulnerability due to how the Scripting Engine handles objects in memory, leading to remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-15949 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Nagios XI contains a remote code execution vulnerability in which a user can modify the check_plugin executable and insert malicious commands to execute as root. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-3643 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

SolarWinds Virtualization Manager allows for privilege escalation through leveraging a misconfiguration of sudo. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-6327 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Symantec Messaging Gateway contains an unspecified vulnerability which can allow for remote code execution. With the ability to perform remote code execution, an attacker may also desire to perform privilege escalating actions. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21972 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

VMware vCenter Server vSphere Client contains a remote code execution vulnerability in a vCenter Server plugin which allows an attacker with network access to port 443 to execute commands with unrestricted privileges on the underlying operating system. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-25213 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress File Manager plugin contains a remote code execution vulnerability that allows unauthenticated users to execute PHP code and upload malicious files on a target site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-9978 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress Social Warfare plugin contains a cross-site scripting (XSS) vulnerability that allows for remote code execution. This vulnerability affects Social Warfare and Social Warfare Pro. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-40539 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ADSelfService Plus contains an authentication bypass vulnerability affecting the REST API URLs which allow for remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-10189 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine Desktop Central contains a file upload vulnerability that allows for unauthenticated remote code execution. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-16232 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Check Point SmartConsole contains an improper authentication vulnerability which could allow an unauthenticated remote attacker to obtain an application login token and use it to authenticate with full administrative privileges. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2023-33246 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Several components of Apache RocketMQ, including NameServer, Broker, and Controller, are exposed to the extranet and lack permission verification. An attacker can exploit this vulnerability by using the update configuration function to execute commands as the system users that RocketMQ is running as or achieve the same effect by forging the RocketMQ protocol content. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2018-13374 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Fortinet FortiOS and FortiADC contain an improper access control vulnerability that allows attackers to obtain the LDAP server login credentials configured in FortiGate by pointing a LDAP server connectivity test request to a rogue LDAP server. — Apply updates per vendor instructions.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2017-9841 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

PHPUnit allows remote attackers to execute arbitrary PHP code via HTTP POST data beginning with a "<?php " substring, as demonstrated by an attack on a site with an exposed /vendor folder, i.e., external access to the /vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php URI. — Apply updates per vendor instructions.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2020-12812 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Fortinet FortiOS SSL VPN contains an improper authentication vulnerability that may allow a user to login successfully without being prompted for the second factor of authentication (FortiToken) if they change the case in their username. — Apply updates per vendor instructions.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-110683 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 9.8 | **Package:** gin | **Ecosystem:** Go

The RSVPMaker plugin for WordPress is vulnerable to unauthorized modification of data that can lead to privilege escalation due to a missing capability check in all versions up to, and including, 12.3.7 This makes it possible for unauthenticated attackers to update arbitrary options on the WordPress

**ARTEX relevance score:** 90/100
**Reasons:** CVSS 9.8 (Critical), High-priority package: gin, ARTEX-relevant type: PRIVILEGE_ESCALATION

**References:** https://plugins.trac.wordpress.org/browser/rsvpmaker/tags/12.2.4/rsvpmaker-api-endpoints.php#L1940, https://plugins.trac.wordpress.org/browser/rsvpmaker/tags/12.2.4/rsvpmaker-api-endpoints.php#L1946, https://plugins.trac.wordpress.org/browser/rsvpmaker/tags/12.2.4/rsvpmaker-api-endpoints.php#L1957

**Patch status:** None

---

## CVE-2026-131530 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco AsyncOS Software for Cisco Secure Email Gateway contains an improper neutralization of directives in dynamically evaluated code vulnerability in the Anti-Spam engine's email-header parsing logic. An unauthenticated remote attacker can send a crafted email containing arbitrary code in certain SMTP headers, which may result in root-level command execution on the underlying operating system. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-87887 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Acronis Backup plugin for cPanel & WHM and Acronis Backup extension for Plesk contain an incorrect authorization vulnerability that allows for sensitive information disclosure. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-61500 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-10441 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Synology DSM contains an improper encoding or escaping of output vulnerability in the system plugin daemon in Synology BeeStation OS (BSM) that could allow a remote attacker to execute arbitrary code via unspecified vectors. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-119977 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress WordPress Core contains a time-of-check time-of-use (TOCTOU) race condition vulnerability that could allow unauthenticated attackers to execute code on the server during the upgrade window. This is due to predictable, web-accessible staging paths used during full-package core upgrades. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-41709 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Broadcom VMWare ESX contains an insufficient logging vulnerability that could allow a malicious actor with admin access to perform certain operations without being logged. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-96654 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Plex Media Server contains an improper neutralization of encoded URI schemes in a web page vulnerability that could allow an attacker to call other plugins' functions and supply their own parameters. This vulnerability can be chained with CVE-2026-96652, CVE-2026-96655, and CVE-2026-96656. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-76460 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Identity Services Engine (ISE) and Cisco ISE Passive Identity Connector (ISE-PIC) contain an incorrect use of privileged APIs vulnerability that could allow an unauthenticated, remote attacker to gain unauthorized access to the affected device by bypassing the web-based management interface. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-55255 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Langflow contains an authorization bypass through user-controlled key vulnerability which allows an authenticated attacker to execute any flow belonging to another user by specifying the victim's flow ID in the request. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-54420 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

LiteSpeed cPanel plugin contains a UNIX symbolic link (Symlink) following vulnerability that could allow a user with FTP or web shell access on a shared hosting server running CloudLinux/CageFS. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-59718 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Fortinet FortiOS, FortiSwitchMaster, FortiProxy, and FortiWeb contain an improper verification of cryptographic signature vulnerability that may allow an unauthenticated attacker to bypass the FortiCloud SSO login authentication via a crafted SAML message. Please be aware that CVE-2025-59719 pertains to the same problem and is mentioned in the same vendor advisory. Ensure to apply all patches mentioned in the advisory. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2011-3402 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Kernel contains an unspecified vulnerability in the TrueType font parsing engine in win32k.sys in the kernel-mode drivers that allows remote attackers to execute arbitrary code via crafted font data in a Word document or web page. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-10585 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium contains a type confusion vulnerability in the V8 JavaScript and WebAssembly engine. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-30397 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Scripting Engine contains a type confusion vulnerability that allows an unauthorized attacker to execute code over a network via a specially crafted URL. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-3393 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Palo Alto Networks PAN-OS contains a vulnerability in parsing and logging malicious DNS packets in the DNS Security feature that, when exploited, allows an unauthenticated attacker to remotely reboot the firewall. Repeated attempts to trigger this condition will cause the firewall to enter maintenance mode. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-55956 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cleo Harmony, VLTrader, and LexiCom, which are managed file transfer products, contain an unrestricted file upload vulnerability that could allow an unauthenticated user to import and execute arbitrary bash or PowerShell commands on the host system by leveraging the default settings of the Autorun directory. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2014-2120 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Cisco Adaptive Security Appliance (ASA) contains a cross-site scripting (XSS) vulnerability in the WebVPN login page. This vulnerability allows remote attackers to inject arbitrary web script or HTML via an unspecified parameter. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-38217 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Mark of the Web (MOTW) contains a protection mechanism failure vulnerability that allows an attacker to bypass MOTW-based defenses. This can result in a limited loss of integrity and availability of security features such as Protected View in Microsoft Office, which rely on MOTW tagging. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-23692 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Rejetto HTTP File Server contains an improper neutralization of special elements used in a template engine vulnerability. This allows a remote, unauthenticated attacker to execute commands on the affected system by sending a specially crafted HTTP request. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-4761 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an unspecified out-of-bounds memory write vulnerability via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-40655 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

D-Link DIR-605 routers contain an information disclosure vulnerability that allows attackers to obtain a username and password by forging a post request to the /getcfg.php page. — This vulnerability affects legacy D-Link products. All associated hardware revisions have reached their end-of-life (EOL) or end-of-service (EOS) life cycle and should be retired and replaced per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-0519 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds memory access vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-3079 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-2033 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-4262 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-3723 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19323 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GPCIDrv and GDrv low-level drivers in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU expose functionality to read and write arbitrary physical memory. This could be leveraged by a local attacker to elevate privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19322 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GPCIDrv and GDrv low-level drivers in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU II expose functionality to read/write data from/to IO ports. This could be leveraged in a number of ways to ultimately run code with elevated privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19321 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GPCIDrv and GDrv low-level drivers in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU II expose functionality to read and write arbitrary physical memory. This could be leveraged by a local attacker to elevate privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-19320 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The GDrv low-level driver in GIGABYTE App Center, AORUS Graphics Engine, XTREME Gaming Engine, and OC GURU II exposes ring0 memcpy-like functionality that could allow a local attacker to take complete control of the affected system. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2011-1823 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The vold volume manager daemon in Android kernel trusts messages from a PF_NETLINK socket, which allows an attacker to execute code and gain root privileges. This vulnerability is associated with GingerBreak and Exploit.AndroidOS.Lotoor. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-5825 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds write vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-6065 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an integer overflow vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-17480 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains out-of-bounds write vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-17463 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an unspecified vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-5070 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-5030 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a memory corruption vulnerability that allows a remote attacker to execute code via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-5198 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds memory access vulnerability that allows a remote attacker to perform read/write operations, leading to code execution, via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-1646 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds read vulnerability that allows a remote attacker to cause a denial of service or possibly have another unspecified impact via crafted JavaScript code. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2015-4495 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Moxilla Firefox allows remote attackers to bypass the Same Origin Policy to read arbitrary files or gain privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2013-3993 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Certain APIs within BigInsights can take invalid input that might allow attackers unauthorized access to read, write, modify, or delete data. — The impacted product is end-of-life and should be disconnected if still in use.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-3298 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

An information disclosure vulnerability exists when the Microsoft Internet Messaging API improperly handles objects in memory. An attacker who successfully exploited this vulnerability could allow the attacker to test for the presence of files on disk. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-1003029 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Jenkins Script Security Plugin contains a protection mechanism failure, allowing an attacker to bypass the sandbox. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-1364 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-1096 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-7201 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Chakra JavaScript scripting engine in Microsoft Edge allows remote attackers to execute remote code or cause a denial of service (memory corruption) via a crafted web site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-7200 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Chakra JavaScript scripting engine in Microsoft Edge allows remote attackers to execute remote code or cause a denial of service (memory corruption) via a crafted web site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2016-0189 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Microsoft JScript nd VBScript engines, as used in Internet Explorer and other products, allow attackers to execute remote code or cause a denial of service (memory corruption) via a crafted web site. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2015-1427 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Groovy scripting engine in Elasticsearch allows remote attackers to bypass the sandbox protection mechanism and execute arbitrary shell commands. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2010-4345 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Exim allows local users to gain privileges by leveraging the ability of the exim user account to specify an alternate configuration file with a directive that contains arbitrary commands. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-0180 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A vulnerability in the Login Enhancements (Login Block) feature of Cisco IOS Software could allow an unauthenticated, remote attacker to trigger a reload of an affected system, resulting in a denial of service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-0179 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A vulnerability in the Login Enhancements (Login Block) feature of Cisco IOS Software could allow an unauthenticated, remote attacker to trigger a reload of an affected system, resulting in a denial of service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-0154 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A vulnerability in the crypto engine of the Cisco Integrated Services Module for VPN (ISM-VPN) running Cisco IOS Software could allow an unauthenticated, remote attacker to cause a denial-of-service (DoS) condition. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2011-3544 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

An access control vulnerability exists in the Applet Rhino Script Engine component of Oracle's Java Runtime Environment allows an attacker to remotely execute arbitrary code. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2002-0367 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

smss.exe debugging subsystem in Microsoft Windows does not properly authenticate programs that connect to other programs, which allows local users to gain administrator or SYSTEM privileges. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-22991 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

The Traffic Management Microkernel of BIG-IP ASM Risk Engine has a buffer overflow vulnerability, leading to a bypassing of URL-based access controls. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-4102 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a use-after-free vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-40438 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

A crafted request uri-path can cause mod_proxy to forward the request to an origin server choosen by the remote user. This issue affects Apache HTTP Server 2.4.48 and earlier. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-8655 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

EyesOfNetwork contains an improper privilege management vulnerability that may allow a user to run commands as root via a crafted Nmap Scripting Engine (NSE) script to nmap7. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-16009 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-30632 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an out-of-bounds write vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-16013 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an inappropriate implementation vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21148 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a heap buffer overflow vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-30551 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-37975 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a use-after-free vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-6418 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-38003 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine has a bug in JSON.stringify, where the internal TheHole value can leak to script code, causing memory corruption. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21224 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to execute code inside a sandbox via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-21220 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains an improper input validation vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-30563 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Google Chromium V8 Engine contains a type confusion vulnerability that allows a remote attacker to potentially exploit heap corruption via a crafted HTML page. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-4716 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

IBM Planning Analytics is vulnerable to a configuration overwrite that allows an unauthenticated user to login as "admin", and then execute code as root or SYSTEM via TM1 scripting. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-7269 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Server 2003 R2 contains a buffer overflow vulnerability in Internet Information Services (IIS) 6.0 which allows remote attackers to execute code via a long header beginning with "If: <http://" in a PROPFIND request. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-34448 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Microsoft Windows Scripting Engine contains an unspecified vulnerability that allows for memory corruption. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2017-16651 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Roundcube Webmail contains a file disclosure vulnerability caused by insufficient input validation in conjunction with file-based attachment plugins, which are used by default. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-18988 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

TeamViewer Desktop allows for bypass of remote-login access control because the same AES key is used for different customers' installations. If an attacker were to know this key, they could decrypt protected information stored in registry or configuration files or decryption of the Unattended Access password to the system (which allows for remote login to the system). — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-8599 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Trend Micro Apex One and OfficeScan server contain a vulnerable EXE file that could allow a remote attacker to write data to a path on affected installations and bypass root login. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2020-11738 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

WordPress Snap Creek Duplicator plugin contains a file download vulnerability when an administrator creates a new copy of their site that allows an attacker to download the generated files from their Wordpress dashboard. This vulnerability affects Duplicator and Dulplicator Pro. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-8394 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Zoho ManageEngine ServiceDesk Plus (SDP) contains an unspecified vulnerability that allows remote users to upload files via login page customization. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: gin, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-125299 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.5 | **Package:** gin | **Ecosystem:** Go

The Houzez theme for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.4.4 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present 

**ARTEX relevance score:** 75/100
**Reasons:** CVSS 7.5 (High), High-priority package: gin, ARTEX-relevant type: DESERIALIZATION

**References:** https://themeforest.net/item/houzez-real-estate-wordpress-theme/15752549, https://www.wordfence.com/threat-intel/vulnerabilities/id/3644a387-5f38-4b06-8530-76c8fe797859?source=cve

**Patch status:** None

---

## CVE-2026-132205 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.2 | **Package:** gin | **Ecosystem:** Go

The YITH WooCommerce Subscription plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name / billing_address.last_name' parameter in all versions up to, and including, 4.24.0 due to insufficient input sanitization and output escaping. This makes it possib

**ARTEX relevance score:** 75/100
**Reasons:** CVSS 7.2 (High), High-priority package: gin, ARTEX-relevant type: RCE

**References:** https://plugins.trac.wordpress.org/browser/yith-woocommerce-subscription/tags/4.23.0/includes/admin/class-ywsbs-subscription-list-table.php#L133, https://plugins.trac.wordpress.org/browser/yith-woocommerce-subscription/tags/4.23.0/includes/class-ywsbs-subscription-order.php#L87, https://plugins.trac.wordpress.org/browser/yith-woocommerce-subscription/tags/4.23.0/includes/class-ywsbs-subscription-user.php#L151

**Patch status:** None

---

## CVE-2026-129097 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 6.5 | **Package:** gin | **Ecosystem:** Go

The Cloudinary – Deliver Images and Videos at Scale plugin for WordPress is vulnerable to generic SQL Injection via the 'search' parameter in all versions up to, and including, 3.3.9 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL qu

**ARTEX relevance score:** 60/100
**Reasons:** CVSS 6.5 (Medium), High-priority package: gin, ARTEX-relevant type: SQL_INJECTION

**References:** https://plugins.trac.wordpress.org/browser/cloudinary-image-management-and-manipulation-in-the-cloud-cdn/tags/3.3.9/php/assets/class-rest-assets.php#L337, https://plugins.trac.wordpress.org/browser/cloudinary-image-management-and-manipulation-in-the-cloud-cdn/tags/3.3.9/php/assets/class-rest-assets.php#L445, https://plugins.trac.wordpress.org/browser/cloudinary-image-management-and-manipulation-in-the-cloud-cdn/tags/3.3.9/php/assets/class-rest-assets.php#L454

**Patch status:** None

---

## CVE-2025-71499 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.8 | **Package:** gin | **Ecosystem:** Go

Graphviz before 16.1.1 contains a heap-based buffer overflow vulnerability in the dot layout engine because make_aux_edge in lib/dotgen/position.c clamps overlong auxiliary edge lengths instead of failing. Attackers can supply a crafted DOT file with huge fontsize or height values to trigger integer

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 7.8 (High), High-priority package: gin

**References:** https://gitlab.com/graphviz/graphviz/-/blob/16.1.0/lib/dotgen/position.c#L183-L199, https://gitlab.com/graphviz/graphviz/-/commit/73c1fd4d19bebb9d26fe02bdfcf5b131c7d41816, https://gitlab.com/graphviz/graphviz/-/commit/f86899fcc07151562135b9c65343c0cd8b50c902

**Patch status:** None

---

## CVE-2026-123126 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 8.0 | **Package:** gin | **Ecosystem:** Go

The Export WordPress Pages to Static HTML & PDF — Static Site Export plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.0.8.1 via the `download_asset()` function. This is due to a raw strpos-based same-origin check that is bypassed by userinfo URLs, c

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 8.0 (High), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/export-wp-page-to-static-html/tags/6.0.8.1/includes/class-exporter.php#L1393, https://plugins.trac.wordpress.org/browser/export-wp-page-to-static-html/tags/6.0.8.1/includes/class-exporter.php#L1440, https://plugins.trac.wordpress.org/browser/export-wp-page-to-static-html/tags/6.0.8.1/includes/class-exporter.php#L967

**Patch status:** None

---

## CVE-2026-124075 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.2 | **Package:** gin | **Ecosystem:** Go

The Country and State Selection Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<id>.1 and input_<id>.2' parameter in all versions up to, and including, 1.3 due to insufficient input sanitization and output escaping. This makes it possible for

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 7.2 (High), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/gforms-addon-for-country-and-state-selection/tags/1.2/includes/class-gf-cws-admin-fields.php#L254, https://plugins.trac.wordpress.org/browser/gforms-addon-for-country-and-state-selection/tags/1.2/includes/class-gf-cws-admin-fields.php#L51, https://plugins.trac.wordpress.org/changeset/3872234/gforms-addon-for-country-and-state-selection/trunk/includes/class-gf-cws-admin-fields.php

**Patch status:** None

---

## CVE-2026-131860 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 7.2 | **Package:** gin | **Ecosystem:** Go

The PeproDev Ultimate Invoice plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_email' parameter in all versions up to, and including, 3.2.50 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject ar

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 7.2 (High), High-priority package: gin

**References:** https://github.com/peprodev/ultimate-invoice/releases/tag/v3.2.53, https://plugins.trac.wordpress.org/browser/pepro-ultimate-invoice/tags/3.2.50/include/admin/class-column.php#L146, https://plugins.trac.wordpress.org/browser/pepro-ultimate-invoice/tags/3.2.50/include/admin/class-column.php#L148

**Patch status:** None

---

## CVE-2026-135619 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 6.5 | **Package:** gin | **Ecosystem:** Go

The ووسلام – همگام سازی ووکامرس و باسلام plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 1.10.59 via the 'sync_basalam_settings[token]' parameter. This makes it possible for authenticated attackers, with contributor-level access and above, t

**ARTEX relevance score:** 55/100
**Reasons:** CVSS 6.5 (Medium), High-priority package: gin, Credential/secret exposure

**References:** https://plugins.trac.wordpress.org/browser/sync-basalam/tags/1.10.51/includes/Registrar/AdminRegistrar.php#L402, https://plugins.trac.wordpress.org/browser/sync-basalam/tags/1.10.51/includes/Registrar/AdminRegistrar.php#L59, https://plugins.trac.wordpress.org/browser/sync-basalam/tags/1.10.51/includes/Utilities/ChatWidget.php#L11

**Patch status:** None

---

## CVE-2026-136456 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache Pinot versions 1.0.0 through 1.6.0 have an authentication bypass affecting broker administration when ZooKeeper-backed Basic Auth is enabled on the broker. In Pinot 1.6.0, a caller who can reach the broker administration API without passing an independent authentication check can read protect

**ARTEX relevance score:** 50/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: AUTHENTICATION_BYPASS

**References:** https://github.com/apache/pinot/pull/20370, https://lists.apache.org/thread/mtnd0bzpq2r2qkfx05n6r78m59r0xgst

**Patch status:** None

---

## CVE-2026-138353 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

When broker table-level access control is enabled, the Apache Pinot single-stage query engine can omit a dimension table from the authorization checks for a partitioned subquery. An authenticated user with permission to query a source table can infer information from a dimension table they lack perm

**ARTEX relevance score:** 50/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE

**References:** https://github.com/apache/pinot/pull/20373, https://lists.apache.org/thread/96hm7g0wpts42ds0r99t097901lw045c

**Patch status:** None

---

## CVE-2026-140135 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Missing authorization in the Apache Pinot multi-stage query engine can expose data from physical tables behind a logical table. In deployments that enforce table permissions, an authenticated user with permission to query a logical table can receive data from its backing tables without READ permissi

**ARTEX relevance score:** 50/100
**Reasons:** High-priority package: gin, ARTEX-relevant type: RCE

**References:** https://github.com/apache/pinot/pull/20456, https://lists.apache.org/thread/qvq9ms6gd23mm2fb4gqfkq67dyl70z37

**Patch status:** None

---

## CVE-2026-124076 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The WP Affiliate Disclosure plugin for WordPress is vulnerable to Stored Cross-Site Scripting in versions up to, and including, 1.4.1 This is due to a combination of three defects: (1) the 'wpadcb-update-overview' AJAX handler lacks any capability or nonce check and mints a valid 'wpadcb_start_wizar

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/wp-affiliate-disclosure/tags/1.4.1/builder/settings-page/controller.php#L362, https://plugins.trac.wordpress.org/browser/wp-affiliate-disclosure/tags/1.4.1/builder/settings-page/controller.php#L378, https://plugins.trac.wordpress.org/browser/wp-affiliate-disclosure/tags/1.4.1/builder/start-wizard/controller.php#L104

**Patch status:** None

---

## CVE-2026-125989 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Event Post plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'event_status' parameter in all versions up to, and including, 6.1.3 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with contributor-level access 

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/event-post/tags/6.1.3/eventpost.php#L1544, https://plugins.trac.wordpress.org/browser/event-post/tags/6.1.3/eventpost.php#L1842, https://plugins.trac.wordpress.org/browser/event-post/tags/6.1.3/eventpost.php#L2251

**Patch status:** None

---

## CVE-2026-132228 (2026-12-17)
**CVSS:** 5.3 | **Package:** gin | **Ecosystem:** Go

The Hustle – Email Marketing, Lead Generation, Optins, Popups plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 7.8.14.6 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthen

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 5.3 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/wordpress-popup/tags/7.8.14.6/inc/front/hustle-module-front-ajax.php#L1219, https://plugins.trac.wordpress.org/browser/wordpress-popup/tags/7.8.14.6/inc/front/hustle-module-front-ajax.php#L28, https://plugins.trac.wordpress.org/browser/wordpress-popup/tags/7.8.14.6/inc/hustle-sshare-model.php#L464

**Patch status:** None

---

## CVE-2026-135632 (2026-12-17)
**CVSS:** 5.4 | **Package:** gin | **Ecosystem:** Go

The Forminator Forms – Contact Form, Payment Form & Custom Form Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'postdata-<id>-post-content' parameter in all versions up to, and including, 1.58.6 due to insufficient input sanitization and output escaping. This makes

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 5.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/forminator/tags/1.58.6/library/abstracts/abstract-class-front-action.php#L127, https://plugins.trac.wordpress.org/browser/forminator/tags/1.58.6/library/class-core.php#L823, https://plugins.trac.wordpress.org/browser/forminator/tags/1.58.6/library/fields/postdata.php#L1037

**Patch status:** None

---

## CVE-2026-135635 (2026-12-17)
**CVSS:** 6.1 | **Package:** gin | **Ecosystem:** Go

The Make Paths Relative plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.1.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web s

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.1 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/make-paths-relative/tags/2.1.0/includes/class-make-paths-relative-frontend.php#L143, https://plugins.trac.wordpress.org/browser/make-paths-relative/tags/2.1.0/includes/class-make-paths-relative-frontend.php#L169, https://plugins.trac.wordpress.org/browser/make-paths-relative/tags/2.1.0/includes/class-make-paths-relative-frontend.php#L49

**Patch status:** None

---

## CVE-2026-136207 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Email Encoder – Protect Email Addresses and Phone Numbers plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'content' parameter in all versions up to, and including, 2.5.7 due to insufficient input sanitization and output escaping. This makes it possible for aut

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/email-encoder-bundle/tags/2.5.6/core/includes/assets/js/encoder-form.js#L5, https://plugins.trac.wordpress.org/browser/email-encoder-bundle/tags/2.5.6/core/includes/assets/js/encoder-form.js#L55, https://plugins.trac.wordpress.org/browser/email-encoder-bundle/tags/2.5.6/core/includes/assets/js/encoder-form.js#L65

**Patch status:** None

---

## CVE-2026-136529 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Knowledge Base documentation & wiki plugin – BasePress Docs plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'form[section-icon-class]' parameter in all versions up to, and including, 2.17.0.3 due to insufficient input sanitization and output escaping. This makes it poss

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/basepress/trunk/admin/class-basepress-sections-page.php#L400, https://plugins.trac.wordpress.org/browser/basepress/trunk/admin/class-basepress-sections-page.php#L429, https://plugins.trac.wordpress.org/browser/basepress/trunk/admin/class-basepress-sections-page.php#L689

**Patch status:** None

---

## CVE-2026-136593 (2026-12-17)
**CVSS:** 6.4 | **Package:** gin | **Ecosystem:** Go

The Speed Kit plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'parameter[bbqPassword] (and parameter[bbqUsername])' parameter in all versions up to, and including, 2.0.2 due to insufficient input sanitization and output escaping. This makes it possible for authenticated att

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 6.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/baqend/tags/2.0.2/includes/Controller/AdminController.php#L384, https://plugins.trac.wordpress.org/browser/baqend/tags/2.0.2/includes/Controller/AjaxController.php#L173, https://plugins.trac.wordpress.org/browser/baqend/tags/2.0.2/includes/Plugin.php#L355

**Patch status:** None

---

## CVE-2026-136605 (2026-12-17)
**CVSS:** 5.4 | **Package:** gin | **Ecosystem:** Go

The WP EXtra – One Click Optimize plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 8.7.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbit

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 5.4 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/wp-extra/tags/8.7.1/assets/js/settings.js#L275, https://plugins.trac.wordpress.org/browser/wp-extra/tags/8.7.1/src/Modules/Common/SMTP.php#L258, https://plugins.trac.wordpress.org/browser/wp-extra/tags/8.7.1/src/Modules/Common/SMTP.php#L304

**Patch status:** None

---

## CVE-2026-140282 (2026-12-17)
**CVSS:** 4.3 | **Package:** gin | **Ecosystem:** Go

The WP Wand – AI Content Writer for OpenAI, Claude, Gemini, OpenRouter and Deepseek plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 2.1.2 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it po

**ARTEX relevance score:** 40/100
**Reasons:** CVSS 4.3 (Medium), High-priority package: gin

**References:** https://plugins.trac.wordpress.org/browser/ai-content-generation/tags/2.1.2/src/Rest/Controllers/AbstractController.php#L26, https://plugins.trac.wordpress.org/browser/ai-content-generation/tags/2.1.2/src/Rest/Controllers/SettingsController.php#L224, https://plugins.trac.wordpress.org/browser/ai-content-generation/tags/2.1.2/src/Rest/Controllers/SettingsController.php#L273

**Patch status:** None

---

## CVE-2026-136583 (2026-12-17)
**CVSS:** 0.0 | **Package:** gin | **Ecosystem:** Go

Apache Pinot 1.3.0 through 1.6.0 can disclose protected time-series results when the time-series query engine is enabled. The engine is disabled by default. A broker user with restricted table permissions can retrieve metric and dimension values from a table outside their grants if the configured la

**ARTEX relevance score:** 30/100
**Reasons:** High-priority package: gin

**References:** https://github.com/apache/pinot/pull/20369, https://github.com/apache/pinot/pull/20370, https://lists.apache.org/thread/44swrbgon7xm75rq54fc72339h0lr2jt

**Patch status:** None
