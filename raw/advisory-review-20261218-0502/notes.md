# Advisory review 20261218-0502 (UTC)

## Target selection
- CISA KEV catalog 2026.12.17 (released 2026-12-17T20:04Z): 3 entries added 2026-12-17, none in KB ecosystems. Drupal Core CVE-2026-154269 (JSON:API missing authorization, due 2026-12-20) is PHP / Packagist; Barracuda ESG CVE-2026-151754 and Ping Identity PingAM CVE-2026-133146 are proprietary. Recorded as out-of-scope leads.
- Web search for this week's open source advisories returned only undated IBM bulletins.
- GitHub-reviewed advisories published 2026-12-15 to 2026-12-17 (sparse clone, current to 2026-12-18 03:37 UTC): only monailabel (GHSA-qc22-rmgc-vg94, re-review of a KEV CVE already on the KB) touched an existing page; vllm (2 records) has no page (66 GitHub-reviewed records total, left as a lead).
- Stale backlog: python/aiohttp had 31 unmapped 2026 GitHub-reviewed records (top of backlog after rust/tar, whose count includes fork crates).

## URLs consulted
- https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json
- https://github.com/github/advisory-database (git clone --depth 1 --filter=blob:none --sparse; advisories/github-reviewed/2026), 31 aiohttp records under advisories/github-reviewed/2026/{06,08,10,11}/
- https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/12/GHSA-qc22-rmgc-vg94/GHSA-qc22-rmgc-vg94.json
- https://raw.githubusercontent.com/github/advisory-database/main/advisories/github-reviewed/2026/11/GHSA-2f43-rwqm-6h67/GHSA-2f43-rwqm-6h67.json (withdrawn 2026-12-16 as duplicate)
- https://raw.githubusercontent.com/aio-libs/aiohttp/master/CHANGES.rst (3.14.0 2026-06-01 through 3.14.5 2026-10-10; 3.14.5 has no security entries)
- https://pypi.org/pypi/aiohttp/json (latest 3.14.5, uploaded 2026-10-11)
- WebSearch: "open source security advisory December 2026 vulnerability patch"

## aiohttp records added (31; fixed version from GHSA ranges)
- GHSA-3rp8-rxj8-mvjw / CVE-2026-128128 | High
- GHSA-jm3w-gw2p-xjfj / CVE-2026-128124 | High
- GHSA-xgw8-8ccx-rmqh / CVE-2026-128126 | High
- GHSA-pw86-h8fm-j323 / CVE-2026-128129 | High
- GHSA-24c4-3p7v-29cm / CVE-2026-128127 | High
- GHSA-h4cc-hm5h-fmm9 / CVE-2026-128131 | High
- GHSA-5rmc-48h2-hvcm / CVE-2026-128132 | High
- GHSA-28qf-cpwq-vmc2 / CVE-2026-128130 | High
- GHSA-5pv8-vvhc-h7jv / CVE-2026-128125 | Moderate
- GHSA-gx76-c99x-2c96 / CVE-2026-111749 | Low
- GHSA-9xw5-w5jj-pvcg / CVE-2026-111066 | High
- GHSA-f9xw-jh8m-3mwq / CVE-2026-111748 | Moderate
- GHSA-6cjc-53gc-5rqm / CVE-2026-111065 | Moderate
- GHSA-pqxq-w44r-73xw / CVE-2026-111750 | Moderate
- GHSA-2g87-pp6c-29x5 / CVE-2026-123817 | High
- GHSA-494j-54xm-rwp3 / CVE-2026-111063 | Moderate
- GHSA-5wr8-gcqf-gqf3 / CVE-2026-111064 | High
- GHSA-cq5v-8q36-5273 / CVE-2026-69244 | High
- GHSA-mfx4-hv73-q22v / CVE-2026-69243 | Moderate
- GHSA-mq44-7p77-q5h7 / CVE-2026-59881 | Moderate
- GHSA-4m7w-qmgq-4wj5 / CVE-2026-54275 | Low
- GHSA-xcgm-r5h9-7989 / CVE-2026-54274 | Moderate
- GHSA-g3cq-j2xw-wf74 / CVE-2026-54278 | Moderate
- GHSA-9x8q-7h8h-wcw9 / CVE-2026-54280 | Low
- GHSA-2fqr-mr3j-6wp8 / CVE-2026-54279 | Low
- GHSA-hpj7-wq8m-9hgp / CVE-2026-54276 | Moderate
- GHSA-63hw-fmq6-xxg2 / CVE-2026-54277 | Moderate
- GHSA-4fvr-rgm6-gqmc / CVE-2026-54273 | Moderate
- GHSA-m6qw-4cw2-hm4m / CVE-2026-50269 | Low
- GHSA-hg6j-4rv6-33pg / CVE-2026-47265 | Moderate
- GHSA-jg22-mg44-37j8 / CVE-2026-34993 | Moderate

## Not done
- Weekly downloads not refreshed (pypistats.org unreachable).
- CVSS numeric scores not computed; rows give GitHub severity plus the record's vector.
