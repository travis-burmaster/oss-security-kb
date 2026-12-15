# Microsoft Internet Information Services / IIS (dotnet)

**Registry:** Windows Update / Microsoft Update Catalog (proprietary Windows component; tracked alongside `.NET` ecosystem due to CISA KEV active exploitation of IIS + ASP.NET deployments)
**Weekly Downloads:** unknown (ships as a Windows / Windows Server role)
**Repository:** unknown (closed-source Windows component)
**Security Contact:** https://msrc.microsoft.com/report/vulnerability
**Disclosure Policy:** https://www.microsoft.com/en-us/msrc/faqs-report-an-issue
**Current Status:** advisory-mapped · **CISA KEV:** CVE-2026-105519 (added 2026-12-10, due 2026-12-13, forensic triage: Yes)

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-15 | advisory review | CISA KEV & CVEProject/cvelistV5 records for December 2026 out-of-band IIS security update (`CVE-2026-105519`) | public-source curation (CVEProject/cvelistV5, CISA KEV catalog 2026.12.11, MSRC advisory links) | 1 High CISA KEV advisory mapped (`CVE-2026-105519`, CVSS 3.1 8.1, CWE-41) | [raw/advisory-review-20261215-1628/notes.md](../../raw/advisory-review-20261215-1628/notes.md) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-105519 | **High** (CVSS 3.1 8.1, `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H`); **CISA KEV** | Improper resolution of path equivalence (`CWE-41`) in Microsoft Internet Information Services (IIS) allows an unauthenticated attacker to bypass access restrictions and achieve remote code execution over a network. Per CISA KEV, successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions (e.g., `<authorization>` or `<location>` rules in `web.config`) on a protected endpoint. Affects Windows 10 (1607, 1809, 21H2, 22H2), Windows 11 (24H2–26H2), Windows Server (2016, 2019, 2022, 2025 including Server Core), and Microsoft Visual Studio (2017 15.9, 2019 16.11, 2022 17.14, 2026 18.11/18.13). Out-of-band update published 2026-12-10; CISA added to KEV on 2026-12-10 (due 2026-12-13) with `forensicTriage: Yes` and BOD 26-04 enforcement; CISA SSVC: `Exploitation: active`, `Automatable: no`, `Technical Impact: total`. | December 10, 2026 out-of-band Windows/IIS and Visual Studio security updates (e.g., Windows Server/Client builds `10.0.14393.9784`, `10.0.17763.9625`, `10.0.19044.7943`, `10.0.19045.7943`, `10.0.26100.10251`, `10.0.26200.10251`, `10.0.26300.10251`, `10.0.28000.3782`; **reboot required**) | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519), [MSRC OOB Guidance](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519), [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/105xxx/CVE-2026-105519.json), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-105519) |

*Note: This page currently tracks the December 2026 out-of-band CISA KEV emergency (`CVE-2026-105519`) and is not a complete historical catalog of all IIS CVEs. Check the [MSRC Security Update Guide](https://msrc.microsoft.com/update-guide) for full IIS patch history.*

## Security Posture Notes

- **Out-of-band emergency + CISA BOD 26-04:** Released out-of-band on 2026-12-10 and added to CISA KEV the same day with `forensicTriage: Yes`, mandating immediate patching and forensic triage for Federal Civilian Executive Branch (FCEB) agencies under [BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk).
- **Reboot required:** Servers remain vulnerable after installing the out-of-band update until restarted.
- **Related December 2026 IIS / .NET exposures:**
  - Classic ASP.NET on `.NET Framework` hosted on IIS is also affected by Critical CISA KEV **`CVE-2026-142748` ("NemesIIS")** — see [[dotnet/Microsoft.NET.Framework]].
  - Open-source ASP.NET Core SignalR hosted in IIS in-process (.NET 11 on Windows) had a High use-after-free DoS (**`CVE-2026-136580`**, fixed in `11.0.1`) — see [[dotnet/Microsoft.AspNetCore.App.Runtime]].

## Dependencies of Note

- Frequently hosts classic ASP.NET applications on [[dotnet/Microsoft.NET.Framework]] or ASP.NET Core applications via the ASP.NET Core Module ([[dotnet/Microsoft.AspNetCore.App.Runtime]]).

## Open Questions

- Verify whether any follow-up out-of-band IIS patches or additional path-equivalence bypass variants are disclosed after 2026-12-15.
- Confirm specific KB article numbers per Windows Server release from MSRC.

## Related Pages

- [[dotnet/Microsoft.NET.Framework]]
- [[dotnet/Microsoft.AspNetCore.App.Runtime]]
- [[dotnet/Microsoft.NETCore.App.Runtime]]
- [[dotnet/Idunno.AntiCsrf]]
- [[dotnet/index]]

---
*Last updated: 2026-12-15 | Sources: 3 (CVEProject/cvelistV5 CVE-2026-105519.json, CISA KEV catalog 2026.12.11, MSRC update guide & OOB guidance blog)*
