# express-session (npm)

**Registry:** npm
**Weekly Downloads:** ~3,598,044 (last week, fetched 2026-04-19)
**Repository:** https://github.com/expressjs/session
**Security Contact:** none listed
**Disclosure Policy:** none listed
**Current Status:** baseline stub

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-04-19 | OpenClaw recurring review | package baseline / public-source triage | public-source curation (npm registry metadata, npm downloads API, OSV.dev package query, upstream releases, upstream HISTORY.md, spot-check of public GHSA/CVE pages) | Added a conservative baseline page for a high-usage package with no clearly confirmed package-level OSV/GHSA records in this pass; captured security-relevant upstream history and important non-advisory caveats. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| 2026-04-19 | OpenClaw recurring review | dependency-context refresh | public-source curation (OSV.dev package query, upstream HISTORY.md, npm registry metadata, npm downloads API, and comparison against public `cookie` / `cookie-signature` advisory records) | Kept the page as a baseline stub because no direct package-level advisories were confirmed, but added evidence-backed dependency-level security context for the `cookie` and `cookie-signature` update trails shipped in maintained `express-session` releases. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| *No public proactive audits on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| No package-level GHSA / OSV record clearly confirmed in this review pass | — | Public-source review did **not** surface a clean, package-scoped OSV entry for `npm/express-session`.

**Typosquat / namespace-confusion warning (evidence-backed):** an OSV query for the string `express-session` surfaced **MAL (malicious package) records** for similarly named packages (for example: `express-session-js`, `express-session-vailidator`, and `express-session-validator`). These are **not** the legitimate `express-session` package, so this page intentionally avoids attributing those malicious-package advisories to `express-session` itself. | — | https://osv.dev/list?ecosystem=npm&q=express-session |

## Security Posture Notes

- `express-session` is widely deployed and sits directly on the authentication/session boundary in many Node.js applications, so even small behavior changes can matter operationally.
- Public package-level advisory mapping remained empty in this pass: the OSV package query for `npm/express-session` returned **no direct package-scoped vulnerability records**.
- The strongest security-relevant public evidence in this pass was therefore **dependency history**, not direct advisories. Upstream `HISTORY.md` shows `1.18.1` pulling in `cookie@0.7.0` / `0.7.1` / `0.7.2`, including the `0.7.0` validation tightening tied to `GHSA-pxg6-pf52-xh8x` / `CVE-2024-47764` in `cookie`.
- The upstream changelog also shows `1.5.2` updated `cookie-signature@1.0.4` with a note that it included a **fix for timing attacks**, matching the public `GHSA-92vm-wfm5-mxvv` / `CVE-2016-1000236` record on that dependency.
- These dependency notes are relevant for risk assessment, but they are **not** being counted here as direct `express-session` advisories.
- The project has long documented that the default **MemoryStore is not intended for production use**. That is a design/operational warning rather than a confirmed package-level CVE in this pass, but it remains important context because session persistence, memory growth, and reliability/security expectations are often misunderstood.
- The package's practical risk profile is heavily shaped by **deployment choices**: cookie settings (`secure`, `httpOnly`, `sameSite`), secret management, proxy trust configuration, store selection, and session lifecycle flags such as `resave` and `saveUninitialized`.
- Current public metadata in this pass showed `latest=1.19.0`, with active maintenance and regular releases through 2024-2026.

## Dependencies of Note

- `cookie`
  - `express-session` `1.18.1` updated into the `cookie@0.7.x` line, which includes the `GHSA-pxg6-pf52-xh8x` / `CVE-2024-47764` fix in `0.7.0`
- `cookie-signature`
  - `express-session` `1.5.2` updated to `cookie-signature@1.0.4`, the public timing-attack fix release for `GHSA-92vm-wfm5-mxvv` / `CVE-2016-1000236`
- Session-store choice is security-relevant in practice even when it is outside the package's own vulnerability record

## Open Questions

- Are there any package-scoped GitHub Advisory Database records for `express-session` that are currently hard to retrieve anonymously but can be cleanly confirmed in a future pass?
- Should the KB eventually add a broader session-management cluster view linking `express-session`, `cookie`, and `cookie-signature` because real-world risk often sits at their boundary?
- Which public maintainer issues or release notes best explain the historical timing-attack fix trail beyond the short HISTORY.md note?
- Would a future pass benefit from enumerating the exact `express-session` version ranges that still transitively pull pre-fix `cookie` or `cookie-signature` releases?

## Related Pages

- [[npm/cookie]]
- [[npm/cookie-signature]]
- [[npm/express]]
- [[npm/index]]

---
*Last updated: 2026-04-19 | Sources: 8 (npm registry metadata, npm downloads API, OSV.dev package query for npm/express-session, expressjs/session releases, expressjs/session HISTORY.md, public GHSA / OSV records for `cookie` and `cookie-signature`, and spot-checks of public GHSA/CVE pages to avoid misattribution)*

---

## CVE-2025-68613 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

n8n contains an improper control of dynamically managed code resources vulnerability in its workflow expression evaluation system that allows for remote code execution. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-36401 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

OSGeo GeoServer GeoTools contains an improper neutralization of directives in dynamically evaluated code vulnerability due to unsafely evaluating property names as XPath expressions. This allows unauthenticated attackers to conduct remote code execution via specially crafted input. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-14667 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Red Hat JBoss RichFaces Framework contains an expression language injection vulnerability via the UserResource resource. A remote, unauthenticated attacker could exploit this vulnerability to execute malicious code using a chain of Java serialized objects via org.ajax4jsf.resource.UserResource$UriData. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-22963 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

When using routing functionality in VMware Tanzu's Spring Cloud Function, it is possible for a user to provide a specially crafted SpEL as a routing-expression that may result in remote code execution and access to local resources. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-10758 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

mongo-express before 0.54.0 is vulnerable to Remote Code Execution via endpoints that uses the `toBSON` method. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-76466 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on a clustered device via the database service. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-97229 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a specially crafted regular expression in a CI/CD configuration, due to insufficient regular expression validation. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-5217 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

ServiceNow Washington DC, Vancouver, and earlier Now Platform releases contain an incomplete list of disallowed inputs vulnerability in the GlideExpression script. An unauthenticated user could exploit this vulnerability to execute code remotely. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-26143 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

A vulnerability has been identified in MiCollab and MiVoice Business Express that may allow a malicious actor to gain unauthorized access to sensitive information and services, cause performance degradations or a denial of service condition on the affected system. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2014-3120 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Elasticsearch enables dynamic scripting, which allows remote attackers to execute arbitrary MVEL expressions and Java code. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2013-2251 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Apache Struts allows remote attackers to execute arbitrary Object-Graph Navigation Language (OGNL) expressions. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-138348 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 8.8 | **Package:** express | **Ecosystem:** npm

Apache Pinot 1.3.0 through 1.6.0 accepts unregistered plan-node types during time-series worker plan deserialization and allows Groovy script functions in time-series leaf expressions. A caller who can submit plans to a worker configured to execute those expressions could run code with the privilege

**ARTEX relevance score:** 75/100
**Reasons:** CVSS 8.8 (High), High-priority package: express, ARTEX-relevant type: DESERIALIZATION

**References:** https://github.com/apache/pinot/commit/c52014a721e778773661f559be16b1cfc201d26d, https://lists.apache.org/thread/d9mz03wlh1by1hkx490wm7q0r1foggho

**Patch status:** None

---

## CVE-2025-68613 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

n8n contains an improper control of dynamically managed code resources vulnerability in its workflow expression evaluation system that allows for remote code execution. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-36401 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

OSGeo GeoServer GeoTools contains an improper neutralization of directives in dynamically evaluated code vulnerability due to unsafely evaluating property names as XPath expressions. This allows unauthenticated attackers to conduct remote code execution via specially crafted input. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2018-14667 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Red Hat JBoss RichFaces Framework contains an expression language injection vulnerability via the UserResource resource. A remote, unauthenticated attacker could exploit this vulnerability to execute malicious code using a chain of Java serialized objects via org.ajax4jsf.resource.UserResource$UriData. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: RCE, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-22963 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

When using routing functionality in VMware Tanzu's Spring Cloud Function, it is possible for a user to provide a specially crafted SpEL as a routing-expression that may result in remote code execution and access to local resources. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2019-10758 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

mongo-express before 0.54.0 is vulnerable to Remote Code Execution via endpoints that uses the `toBSON` method. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: express, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-76466 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on a clustered device via the database service. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2026-97229 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a specially crafted regular expression in a CI/CD configuration, due to insufficient regular expression validation. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2024-5217 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

ServiceNow Washington DC, Vancouver, and earlier Now Platform releases contain an incomplete list of disallowed inputs vulnerability in the GlideExpression script. An unauthenticated user could exploit this vulnerability to execute code remotely. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2022-26143 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

A vulnerability has been identified in MiCollab and MiVoice Business Express that may allow a malicious actor to gain unauthorized access to sensitive information and services, cause performance degradations or a denial of service condition on the affected system. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2014-3120 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Elasticsearch enables dynamic scripting, which allows remote attackers to execute arbitrary MVEL expressions and Java code. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2013-2251 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** express | **Ecosystem:** npm

Apache Struts allows remote attackers to execute arbitrary Object-Graph Navigation Language (OGNL) expressions. — Apply updates per vendor instructions.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: express, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-138348 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 8.8 | **Package:** express | **Ecosystem:** npm

Apache Pinot 1.3.0 through 1.6.0 accepts unregistered plan-node types during time-series worker plan deserialization and allows Groovy script functions in time-series leaf expressions. A caller who can submit plans to a worker configured to execute those expressions could run code with the privilege

**ARTEX relevance score:** 75/100
**Reasons:** CVSS 8.8 (High), High-priority package: express, ARTEX-relevant type: DESERIALIZATION

**References:** https://github.com/apache/pinot/commit/c52014a721e778773661f559be16b1cfc201d26d, https://lists.apache.org/thread/d9mz03wlh1by1hkx490wm7q0r1foggho

**Patch status:** None
