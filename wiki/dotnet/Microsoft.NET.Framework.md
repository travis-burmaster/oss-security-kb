# Microsoft .NET Framework (dotnet)

**Registry:** Windows Update / Microsoft Update Catalog (proprietary Windows component; tracked alongside `.NET` ecosystem due to CISA KEV active exploitation)
**Weekly Downloads:** unknown (ships with Windows / Windows Server)
**Repository:** https://referencesource.microsoft.com/ (reference source; proprietary Windows distribution)
**Security Contact:** https://msrc.microsoft.com/report/vulnerability
**Disclosure Policy:** https://www.microsoft.com/en-us/msrc/faqs-report-an-issue
**Current Status:** advisory-mapped · **CISA KEV:** CVE-2026-142748 (added 2026-12-09, due 2026-12-12, ransomware: Known, forensic triage: Yes)

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-15 | advisory review | CISA KEV & CVEProject/cvelistV5 records for December 2026 active exploitation of classic ASP.NET / .NET Framework (`CVE-2026-142748`, "NemesIIS") | public-source curation (CVEProject/cvelistV5, CISA KEV catalog 2026.12.11, MSRC advisory links) | 1 Critical CISA KEV advisory mapped (`CVE-2026-142748`, CVSS 3.1 9.8, CWE-94) | [raw/advisory-review-20261215-1628/notes.md](../../raw/advisory-review-20261215-1628/notes.md) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-142748 ("NemesIIS") | **Critical** (CVSS 3.1 9.8, `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`); **CISA KEV** | Improper control of generation of code (`CWE-94`) in the classic ASP.NET dynamic compilation pipeline of Microsoft .NET Framework allows an unauthenticated remote attacker to execute arbitrary code over the network via a specially crafted HTTP request path processed by an affected IIS/ASP.NET application. Affects .NET Framework 3.5, 4.6.2/4.7/4.7.1/4.7.2, 4.8, and 4.8.1 on supported Windows Client (Windows 10/11) and Windows Server (2016–2025). Published 2026-12-08; CISA added to KEV on 2026-12-09 (due 2026-12-12) with `knownRansomwareCampaignUse: Known`, `forensicTriage: Yes`, and BOD 26-04 enforcement; CISA SSVC: `Exploitation: active`, `Automatable: yes`, `Technical Impact: total`. Modern open-source ASP.NET Core / .NET 8–11 are **not** affected. | December 2026 .NET Framework security updates (`2.0.50727.8990` / `2.0.50727.9077` / `2.0.50727.9192`, `4.7.4152.0`, `4.8.4813.0`, `4.8.9366.0` depending on Windows release; **reboot required**) | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748), [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/142xxx/CVE-2026-142748.json), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-142748), [Huntress](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet), [SLCyber](https://www.slcyber.io/research/nemesiis) |

*Note: This page currently tracks the December 2026 CISA KEV emergency (`CVE-2026-142748`) and is not a complete historical catalog of all .NET Framework CVEs. Check the [MSRC Security Update Guide](https://msrc.microsoft.com/update-guide) for full .NET Framework patch history.*

## Security Posture Notes

- **Active exploitation & ransomware:** CISA KEV marks `CVE-2026-142748` as `knownRansomwareCampaignUse: Known` and `forensicTriage: Yes` under [BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk), requiring Federal Civilian Executive Branch (FCEB) agencies and strongly urging all defenders to both patch immediately and perform forensic triage for prior compromise.
- **Scope boundary vs. modern .NET:** Classic Windows-only `.NET Framework` (3.5 / 4.x) is affected; modern open-source `.NET` (`[[dotnet/Microsoft.NETCore.App.Runtime]]`) and `ASP.NET Core` (`[[dotnet/Microsoft.AspNetCore.App.Runtime]]`) do not use the classic ASP.NET dynamic compilation pipeline and are not affected by `CVE-2026-142748`.
- **Companion IIS emergency:** Two days after `CVE-2026-142748`, Microsoft shipped an out-of-band IIS update for `CVE-2026-105519` (also on CISA KEV) affecting IIS applications using ASP.NET Forms authentication; see `[[dotnet/Microsoft.IIS]]`.
- **Post-patch requirements:** A full server restart is required after installing the .NET Framework update so vulnerable assemblies are cleared from memory. Because attackers target ASP.NET configuration files during post-exploitation, incident responders also advise rotating ASP.NET `machineKey` values on any internet-facing server that was unpatched during the exploitation window.

## Dependencies of Note

- Typically deployed behind [[dotnet/Microsoft.IIS]] (Windows Internet Information Services).
- Legacy ASP.NET WebForms deployments may also carry third-party modules such as [[dotnet/Idunno.AntiCsrf]] (also CISA KEV, `CVE-2026-131914`).

## Open Questions

- Track whether additional .NET Framework or ASP.NET classic CISA KEV entries are added following the December 2026 campaign.
- Confirm specific Windows Server KB numbers per OS build from the MSRC update guide when needed for patch verification.

## Related Pages

- [[dotnet/Microsoft.IIS]]
- [[dotnet/Microsoft.AspNetCore.App.Runtime]]
- [[dotnet/Microsoft.NETCore.App.Runtime]]
- [[dotnet/Idunno.AntiCsrf]]
- [[dotnet/index]]

---
*Last updated: 2026-12-15 | Sources: 3 (CVEProject/cvelistV5 CVE-2026-142748.json, CISA KEV catalog 2026.12.11, MSRC update guide)*
