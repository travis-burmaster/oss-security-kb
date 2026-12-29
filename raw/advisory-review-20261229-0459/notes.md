# Advisory review 2026-12-29 (UTC 04:59 run)

Public-information-only pass. Targets: npm/node-forge (update, priority a) and npm/pnpm (new page, carried lead with a Critical record and no page).

## Setup checks
- `git push --dry-run origin HEAD:refs/heads/access-check`: succeeded.
- `gh api` REST used for the PR and merge.

## Sources consulted
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.28). Additions 2026-12-22 to 2026-12-28: CVE-2026-152654 (SonicWall SMA1000), CVE-2026-139968, CVE-2026-125615, CVE-2026-144980 (Six Apart Movable Type), CVE-2026-155261 (Rocket Terminal Emulator), CVE-2026-156441 / -156442 (Quantum CatDV), CVE-2026-138442 (ServiceNow), CVE-2026-145459 (Apple iOS). None in KB ecosystems. No pnpm or node-forge CVE on KEV.
- GitHub Advisory Database sparse clone: https://github.com/github/advisory-database (`advisories/github-reviewed`, HEAD commit 2026-12-29 03:36 UTC). Records published 2026-12-23 to 2026-12-28: 7 node-forge, plus vnu-jar / nu.validator, tapflow, mantisbt, typo3/cms-form, python-arango-async, wsgidav, @line/liff, @novu/application-generic (no KB pages; low download counts or non-KB ecosystems).
- node-forge records (all link https://github.com/digitalbazaar/forge/security/advisories/<id>):
  - https://github.com/advisories/GHSA-q5xr-2c22-5qfr (CVE-2026-161164, High, fixed 1.4.6)
  - https://github.com/advisories/GHSA-9qhm-wq3j-j774 (CVE-2026-159117, High, 1.4.3 to before 1.5.0)
  - https://github.com/advisories/GHSA-j9p8-jr9h-jf4f (CVE-2026-159116, Moderate, fixed 1.5.0)
  - https://github.com/advisories/GHSA-v27q-xm59-5w47 (CVE-2026-159119, Moderate, fixed 1.4.6)
  - https://github.com/advisories/GHSA-cr65-7wx4-q5vw (CVE-2026-159118, Low, 1.4.3 to before 1.4.6)
  - https://github.com/advisories/GHSA-8vcw-c7rf-mfwq (CVE-2026-159084, Low, 1.4.3 to before 1.5.0)
  - https://github.com/advisories/GHSA-4f24-j528-49r3 (CVE-2026-159115, Low, fixed 1.5.0)
- npm registry: https://registry.npmjs.org/node-forge (1.4.6 2026-12-27T03:01Z, 1.5.0 2026-12-27T18:29Z, 1.6.0 2026-12-29T00:21Z, `latest` 1.6.0).
- pnpm: 34 GitHub-reviewed records naming npm package `pnpm` (33 active, 1 withdrawn duplicate GHSA-385w-h9pq-mg7q). Each GHSA ID below is at https://github.com/advisories/<id> and, except GHSA-9m87-6fj3-c5xh, https://github.com/pnpm/pnpm/security/advisories/<id>:
  GHSA-jg5c-8mvg-5wph, GHSA-vq4v-j7r6-jq4m, GHSA-c59q-g84q-2gj5, GHSA-vx52-2968-3vc6, GHSA-2rx9-3g3h-c2jv, GHSA-72r4-9c5j-mj57, GHSA-fr4h-3cph-29xv, GHSA-qrv3-253h-g69c, GHSA-3qhv-2rgh-x77r, GHSA-4gxm-v5v7-fqc4, GHSA-54hh-g5mx-jqcp, GHSA-5wx6-mg75-v57r, GHSA-cjhr-43r9-cfmw, GHSA-gj8w-mvpf-x27x, GHSA-hg3w-7f8c-63hp, GHSA-hwx4-2j3j-g496, GHSA-p4xf-rf54-rj3x, GHSA-q6j5-fjx5-2mc3, GHSA-rxhj-4m44-96r4, GHSA-v23m-ccfg-pq9h, GHSA-w466-c33r-3gjp, GHSA-2phv-j68v-wwqx, GHSA-379q-355j-w6rj, GHSA-7vhp-vf5g-r2fw, GHSA-6pfh-p556-v868, GHSA-6x96-7vc8-cm3p, GHSA-m733-5w8f-5ggw, GHSA-v253-rj99-jwpq, GHSA-xpqm-wm3m-f34h, GHSA-8cc4-rfj6-fhg4, GHSA-vm32-9rqf-rh3r, GHSA-5r98-f33j-g8h7, GHSA-9m87-6fj3-c5xh.
- npm registry: https://registry.npmjs.org/pnpm (dist-tags `latest` 12.31.0, `latest-11` 11.29.1, `latest-10` 10.34.10, `latest-9` 9.15.9; 12.0.0 published 2026-08-26, 12.10.0 2026-10-06, 11.11.0 2026-07-09, 10.34.5 2026-07-10).

## Not done
- Weekly download counts (api.npmjs.org blocked, per CLAUDE.md).
- Web search for this week's advisories was not needed: the KEV catalog and advisory-database clone gave a priority (a) target.
