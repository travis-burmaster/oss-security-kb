# Advisory review notes — 2026-12-17

Trigger: CISA KEV catalog 2026.12.16 (released 2026-12-16T20:17Z) added 22 entries on 2026-12-16. Five fall in KB ecosystems: Vercel Next.js CVE-2025-29927, Apache HTTP Server CVE-2024-38474, Argo CD CVE-2024-37152, Apache Tomcat CVE-2023-45648, Grafana CVE-2025-4123. Out of scope: Apple, Chromium, SAP, Claris, Veeam, F5, Adobe AEM, Liferay, ADOdb (PHP library, no KB ecosystem), Zyxel, Fortinet, Cisco, Microsoft Windows, ONLYOFFICE, VMware vCenter.

## URLs consulted

### CISA KEV
- https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalogVersion 2026.12.16)

### GitHub Advisory Database (sparse shallow clone, HEAD 2026-12-17 03:39 UTC)
- https://github.com/github/advisory-database (paths: advisories/github-reviewed/2021/10, 2021/12, 2023/10, 2024/06, 2025/03, 2025/05, 2025/06, 2026; advisories/unreviewed/2026/12)
- GHSA-f82v-jwr5-mffw (Next.js CVE-2025-29927, already mapped)
- GHSA-x6g9-g4wf-qrf7 (httpd CVE-2024-38474, already mapped)
- GHSA-87p9-x75h-p4j2 (Argo CD CVE-2024-37152; vector AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N = 5.3, page had 4.3, corrected)
- GHSA-j6cw-g6p4-7hch (Argo CD CVE-2026-55797), GHSA-fmxq-cgp8-87wp (Argo CD CVE-2026-77459)
- GHSA-r6j3-px5g-cq3x (Tomcat CVE-2023-45648), GHSA-83qj-6fr2-vhqg (Tomcat CVE-2025-24813), GHSA-69r9-qgr7-g2wj (Tomcat CVE-2026-34486, tomcat-tribes / tomcat only)
- Grafana: GHSA-q53q-gxq9-mgrj, GHSA-69j6-29vr-p3j9, GHSA-3w66-95m3-8jxg, GHSA-f74p-cwhp-x2wx, GHSA-9g84-39mm-q4p3, GHSA-9493-h4f5-633x, GHSA-gxcp-jjxh-rwp4, GHSA-wfhv-mj62-f5xh, GHSA-3q27-7qjq-p9c5, GHSA-7g92-g4vh-hp84, GHSA-cqp7-wf4c-3xgc, GHSA-p5x9-j974-rpfp, GHSA-fcw4-wwqm-m8cf (grafana-operator, excluded), GHSA-v82c-5c2q-hx9g (withdrawn duplicate, excluded)
- httpd 2.4.72 unreviewed records (published 2026-12-10): GHSA-frqp-x45v-3g2x, GHSA-px78-mw3v-849r, GHSA-pj3q-h7c3-5hjw, GHSA-7f7m-525c-4848, GHSA-j2hc-7gfx-9896, GHSA-6hrw-qjgg-5qq4, GHSA-w3rx-g73q-67vq, GHSA-6cpw-gxpv-xh8m, GHSA-qwxm-c2vh-w354, GHSA-fq6m-jg9f-x63h, GHSA-q58p-9hqq-6rmv, GHSA-rrx7-6cgr-6c8w, GHSA-74g7-v63g-6gr6, GHSA-4gmr-9rxq-8j7j

### CVE records (CVEProject/cvelistV5)
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2025/4xxx/CVE-2025-4123.json (CISA ADP: SSVC Exploitation active; KEV 2026-12-16)
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2025/3xxx/CVE-2025-3580.json
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2021/43xxx/CVE-2021-43798.json
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2021/39xxx/CVE-2021-39226.json
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2023/45xxx/CVE-2023-45648.json (Apache: important; CISA ADP CVSS 5.3)

### Apache httpd
- https://raw.githubusercontent.com/apache/httpd/2.4.x/CHANGES (2.4.72 lists 14 SECURITY entries; 2.4.73 section empty)
- https://raw.githubusercontent.com/apache/httpd-site/main/content/security/json/<CVE>.json for CVE-2026-58577, -141404, -140065, -138785, -138782, -137884, -137827, -136280, -135118, -130902, -130807, -128881, -121991, -106165 (all: 2.4.72 released 2026-12-09)

### Grafana
- https://raw.githubusercontent.com/grafana/grafana/main/CHANGELOG.md (13.4.0 released 2026-12-08; 56 distinct CVE-2026 IDs named)
- `git ls-remote --tags https://github.com/grafana/grafana` (confirmed v10.4.18+security-01 through v12.0.0+security-01 tags)
- https://raw.githubusercontent.com/grafana/grafana/main/SECURITY.md and .github/SECURITY.md (both 404)

### Blocked
- grafana.com (HTTP 403 from the egress proxy): security advisory pages and blog cited by CISA KEV were not fetched.

## Not done / leads
- Grafana: map the ~50 CVE-2026 IDs in CHANGELOG without GitHub-reviewed records.
- Master index Maven section has 41 entries, but 21 point to pages that do not exist (for example maven/org.apache.tomcat/tomcat, maven/org.springframework.boot/spring-boot). About 21 of the 41 Maven pages on disk, including maven/org.apache.tomcat.embed/tomcat-embed-core, are missing from the master index (they are in wiki/maven/index.md). Needs a lint pass.
- Remaining stale backlog (from 2026-12-16): rust/tar, python/aiohttp, npm/node-forge, python/pyjwt, npm/dompurify, python/tornado, rust/wasmtime, go echo-v4, golang.org/x/crypto.
