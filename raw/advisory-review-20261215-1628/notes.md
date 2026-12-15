# Advisory Review Notes — 2026-12-15 (IIS & .NET Framework CISA KEV Additions)

## Scope
Added dedicated KB pages under `wiki/dotnet/` for the two December 2026 actively exploited Microsoft .NET Framework / IIS CISA KEV vulnerabilities (`CVE-2026-142748` "NemesIIS" and `CVE-2026-105519`), previously noted as out-of-scope Windows components in `wiki/dotnet/Microsoft.AspNetCore.App.Runtime.md` and `wiki/log.md`.

## Primary Sources Consulted
- CVEProject/cvelistV5 — `CVE-2026-142748`:
  - `https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/142xxx/CVE-2026-142748.json`
  - Published: `2026-12-08T17:59:34.908Z`, Updated: `2026-12-14T19:58:27.948Z`
  - CVSS 3.1: `9.8` (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), `CWE-94`
  - MSRC: `https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748`
  - CISA ADP SSVC: `Exploitation: active`, `Automatable: yes`, `Technical Impact: total`
  - CVE Program Container references: `https://www.slcyber.io/research/nemesiis`, `https://www.aikido.dev/blog/nemesiis`, `https://nemesiis.org`, `https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet`
- CVEProject/cvelistV5 — `CVE-2026-105519`:
  - `https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/105xxx/CVE-2026-105519.json`
  - Published: `2026-12-10T19:17:29.320Z`, Updated: `2026-12-14T19:36:36.792Z`
  - CVSS 3.1: `8.1` (`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), `CWE-41`
  - MSRC: `https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519`
  - CISA ADP SSVC: `Exploitation: active`, `Automatable: no`, `Technical Impact: total`
- CISA KEV Catalog (`catalogVersion: 2026.12.11`, `dateReleased: 2026-12-11T20:18:40.5654Z`):
  - `https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json`
  - `CVE-2026-142748`: `dateAdded: 2026-12-09`, `dueDate: 2026-12-12`, `knownRansomwareCampaignUse: Known`, `forensicTriage: Yes`
  - `CVE-2026-105519`: `dateAdded: 2026-12-10`, `dueDate: 2026-12-13`, `knownRansomwareCampaignUse: Unknown`, `forensicTriage: Yes`, MSRC OOB blog: `https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519`
  - BOD 26-04: `https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk`
