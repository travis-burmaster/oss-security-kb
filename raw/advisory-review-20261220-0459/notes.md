# Advisory review 2026-12-20 04:59 UTC

Public-information-only pass. Targets: npm/node-forge (update, 22 records) and rust/tar (update, 1 record).

## Selection
- CISA KEV catalog 2026.12.18 (dateReleased 2026-12-18T19:46Z): no additions since the 2026-12-19 pass. Last additions (2026-12-17/18) were Acronis Backup, Mitel MiCollab / MiVoice, Barracuda ESG, Drupal Core, PingAM; none in KB ecosystems.
  - https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
- GitHub-reviewed advisories published since 2026-12-18 (sparse clone of github/advisory-database, HEAD 2026-12-19 09:37 UTC): pretalx, openremote, plumber, zserio-runtime, Vaadin (5), terriajs-server. All low-download; none taken.
  - https://github.com/github/advisory-database (git clone --depth 1 --filter=blob:none --sparse)
- WebSearch "open source vulnerability advisory December 2026 critical patch": only undated IBM Support bulletins (ibm.com/support/pages/node/7299120 and similar). No dated in-scope item.
- So the pass took priority (b), the stale-page backlog: rust/tar (listed as 36 unmapped) and npm/node-forge (22).

## rust/tar
- The "36 unmapped" backlog figure was wrong. A recount of 2026 GitHub-reviewed records for crates.io packages whose name contains "tar" found: `tar` 3, `astral-tokio-tar` 4, `async-tar` 1, and two AWS SDK crates (`aws-sdk-codestar*`) that match only by substring. Only one `tar` record was unmapped.
- GHSA-3pv8-6f4r-ffg2 (Moderate, no CVE, no CVSS vector, CWE-20 / CWE-843; published 2026-05-29; fixed 0.4.46):
  - advisories/github-reviewed/2026/05/GHSA-3pv8-6f4r-ffg2/GHSA-3pv8-6f4r-ffg2.json
  - references: https://github.com/composefs/tar-rs/security/advisories/GHSA-3pv8-6f4r-ffg2 , https://github.com/composefs/tar-rs/pull/454 , https://github.com/composefs/tar-rs/releases/tag/0.4.46
- rustsec/advisory-db crates/tar holds only RUSTSEC-2018-0002, RUSTSEC-2021-0080, RUSTSEC-2026-0067, RUSTSEC-2026-0068 (shallow clone of https://github.com/rustsec/advisory-db).
- crates.io API: https://crates.io/api/v1/crates/tar and /versions — max_stable 0.4.47 (2026-12-14), 0.4.46 (2026-05-18), 0.4.45 (2026-03-19); repository https://github.com/composefs/tar-rs; downloads 339,050,956 total, 104,182,094 recent (90-day).
- gh api repos/composefs/tar-rs/security-advisories: refused (repository not attached to this session).

## npm/node-forge
- 23 GitHub-reviewed 2026 records not on the page; one (GHSA-86w9-cpqp-85rv) withdrawn 2026-12-01 as duplicate of GHSA-2g46-22mc-6gwp, so 22 mapped. Each record's references point to https://github.com/digitalbazaar/forge/security/advisories/<GHSA>.
- Records (GitHub severity, fixed version) from advisories/github-reviewed/2026/<MM>/<GHSA>/<GHSA>.json:
  - 1.4.1: GHSA-4487-j8r4-4g2f (Low, CVE-2026-118780), GHSA-4642-5mcj-2rqw (Low, CVE-2026-118775), GHSA-525v-9gp9-w22h (Moderate, CVE-2026-118778), GHSA-5cwg-6vw7-rj6p (Moderate, CVE-2026-119186), GHSA-5x38-2vff-x55p (High, CVE-2026-119190), GHSA-6wvx-3r32-xmcg (Moderate, CVE-2026-118777), GHSA-7wch-p9px-956x (High, CVE-2026-118779), GHSA-8hrf-8g6f-7xwp (High, CVE-2026-119188), GHSA-h6cr-wjv9-3cpp (Low, CVE-2026-118781), GHSA-hqq3-7jhf-c5jx (High, CVE-2026-119187), GHSA-jc66-7q78-782g (High, CVE-2026-118782), GHSA-2vgq-wchc-25w7 (Low, CVE-2026-118776), GHSA-6qrw-m8cv-hcxf (High, CVE-2026-119192), GHSA-9wg5-mj3p-v49q (Low, CVE-2026-118774), GHSA-h46v-rmh6-fq4f (Moderate, CVE-2026-119189), GHSA-rhr8-3pm8-cq29 (High, CVE-2026-119191), GHSA-2g46-22mc-6gwp (High, CVE-2026-85393)
  - 1.4.3: GHSA-6889-vf6x-f3g5 (Low, CVE-2026-125335), GHSA-6cv4-p8m7-4r25 (Moderate, CVE-2026-125333, introduced 0.1.2), GHSA-j8rw-jp99-435v (Moderate, CVE-2026-125334), GHSA-w4xr-hqv8-ch44 (Moderate, CVE-2026-125332)
  - 1.4.4: GHSA-w73w-hhm4-q25p (Low, CVE-2026-140099)
  - Totals: 8 High, 7 Moderate, 7 Low.
- npm registry: https://registry.npmjs.org/node-forge — latest 1.4.5 (2026-12-14); 1.4.1 and 1.4.2 (2026-10-27), 1.4.3 (2026-11-04), 1.4.4 (2026-11-23). No GitHub-reviewed advisory names 1.4.5.
- CISA KEV: no node-forge entry (CVE-2021-35464 matched "forge" but is ForgeRock AM).
- gh api repos/digitalbazaar/forge/security-advisories: refused (repository not attached to this session).
- npm download counts not refreshed (api.npmjs.org blocked per CLAUDE.md).
