# Advisory review 2026-12-19 04:59 UTC

Public-information-only pass. Target: Node.js runtime (new page `wiki/homebrew/node.md`).

## Selection
- CISA KEV catalog 2026.12.18 (dateReleased 2026-12-18T19:46Z): additions on 2026-12-17/18 were Acronis Backup (2), Mitel MiCollab / MiVoice (8), Barracuda ESG, Drupal Core CVE-2026-154269, Ping Identity PingAM. None in KB ecosystems. No Node.js core entry.
  - https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
- GitHub-reviewed advisories published 2026-12-17/18 (sparse clone of github/advisory-database, HEAD 2026-12-19 03:32 UTC): GHSA-x786-6gw9-p85p (npm `node`, Critical, CVE-2026-143945) was the only high-impact in-scope record. Others: basercms, graby, terriajs-server, Vaadin (5), plumber, openremote, fulgur, avideo, pretalx, zserio-runtime.
  - https://github.com/github/advisory-database (git clone --depth 1 --filter=blob:none --sparse; advisories/github-reviewed/2026)
- Web search "Node.js December 2026 JSON.parse vulnerability CVE-2026-143945 security release" (results used only as leads; summary output was not relied on).

## Primary sources
- https://raw.githubusercontent.com/nodejs/nodejs.org/main/apps/site/pages/en/blog/vulnerability/december-2026-json-parse-vulnerability.md (2026-12-17; CVE-2026-143945, 26.15.1, 27.0.0-alpha.0.4.0; 24/22 not affected; RCE conditions)
- https://raw.githubusercontent.com/nodejs/nodejs.org/main/apps/site/pages/en/blog/vulnerability/december-2026-security-releases.md (2026-12-09; 17 CVEs; 26.15.0 / 24.24.0 / 22.24.0; dependency updates llhttp, openssl, undici, zstd)
- https://raw.githubusercontent.com/nodejs/nodejs.org/main/apps/site/pages/en/blog/vulnerability/november-2026-security-releases.md (2026-11-11; 16 CVEs; 26.13.1 / 24.22.3 / 22.23.5; dependency updates llhttp, undici, sqlite)
- https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/12/GHSA-x786-6gw9-p85p/GHSA-x786-6gw9-p85p.json (via sparse clone)
- CVE JSON records (CNA CVSS, CISA ADP SSVC), https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/<NNN>xxx/CVE-2026-<id>.json for:
  143945, 143941, 143942, 143943, 143948, 143884, 143936, 144275, 143937, 143938, 143940, 143946, 144276, 144277, 143947, 143949, 144283, 123873,
  123863, 123864, 123865, 123866, 126051, 123872, 123874, 123828, 123867, 123868, 123871, 123877, 123875, 123829, 123862, 106071
  - All 34 present. Assigner openjs except CVE-2026-106071 (hackerone). CVE-2026-143945: CNA CVSS 3.0 9.8; CISA ADP SSVC Exploitation none, Automatable yes, Technical Impact total.
- `git ls-remote --tags https://github.com/nodejs/node` (v26.15.1, v26.15.0, v24.24.0 present)
- https://raw.githubusercontent.com/Homebrew/homebrew-core/master/Formula/n/node.rb (url v26.15.1), .../node@24.rb (24.24.0), .../node@22.rb (22.24.0)

## Not used / blocked
- formulae.brew.sh not tried (documented blocked); install counts unknown.
- GHSA references a third-party repo github.com/badrelhouari/cve-2026-143945; not reviewed.
