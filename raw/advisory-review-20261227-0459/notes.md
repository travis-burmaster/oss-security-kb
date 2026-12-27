# Advisory review 2026-12-27 04:59 UTC — evidence

## Triage
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.23; no additions since the 2026-12-26 pass; no labstack/echo or golang.org/x/crypto entries)
- github/advisory-database sparse clone (git clone --depth 1 --filter=blob:none --sparse https://github.com/github/advisory-database), HEAD 2026-12-27 03:37 UTC. GitHub-reviewed records published 2026-12-23 to 12-27: GHSA-f37j-mqhm-fvh9 (@novu/application-generic), GHSA-wm65-64rq-rh8r (wsgidav), GHSA-wppr-qmp4-w627 (@line/liff). None for KB pages or high-download packages.
- WebSearch "open source security advisory CVE December 2026": undated IBM bulletins only.
- Decision: priority (b), stale-page backlog: go echo-v4 (15 unmapped) and golang.org/x/crypto (13 unmapped).

## github.com/labstack/echo/v4
GHSA records (advisories/github-reviewed/...), each via https://github.com/advisories/<id>:
- GHSA-crxj-hrmp-4rwf (CVE-2022-40083, now CRITICAL), GHSA-j453-hm5x-c46w (CVE-2020-36565)
- GHSA-vfp3-v2gw-7wfq (CVE-2026-55677), GHSA-xwq5-6cqp-vx96 (CVE-2026-118655), GHSA-23wf-92cp-8pcj (CVE-2026-118658), GHSA-375p-5qhx-8wq4 (CVE-2026-118650), GHSA-3pmx-cf9f-34xr (CVE-2026-118654), GHSA-2ffq-g2xg-c22p (CVE-2026-118657), GHSA-h9g5-28mm-hx3g (CVE-2026-118652), GHSA-r7w9-592q-9vg4 (CVE-2026-118266), GHSA-v753-g4cw-jm48 (CVE-2026-118656), GHSA-cxf3-9h37-7rr8 (CVE-2026-118264), GHSA-9969-6676-49h5 (CVE-2026-118262), GHSA-f48p-c9v4-h7xv (CVE-2026-118260), GHSA-h7wr-284f-5qvc (CVE-2026-118261), GHSA-246p-cpwv-v3jq (CVE-2026-118653), GHSA-99jh-6h7p-pp36 (CVE-2026-118651)
- v5-only: GHSA-pgvm-wxw2-hrv9 (CVE-2026-25766), GHSA-h53f-rm2w-w7rg (CVE-2026-118265), GHSA-x9ff-22gv-65f4 (CVE-2026-118263)
- Upstream SECURITY.md: https://raw.githubusercontent.com/labstack/echo/master/SECURITY.md (v4 bug fixes until 2026-12-31, security fixes until 2027-12-31; X-Real-IP / rate-limiter fixes in v4.16.3)
- Versions: https://proxy.golang.org/github.com/labstack/echo/v4/@v/list, @latest (v4.16.6, 2026-11-20), @v/v4.15.2.info, v4.15.3.info, v4.16.0.info, v4.16.1.info, v4.16.3.info; https://proxy.golang.org/github.com/labstack/echo/v5/@latest (v5.5.0, 2026-12-12), @v/v5.4.1.info

## golang.org/x/crypto
- GHSA records: GHSA-5cgq-3rg8-m6cv, GHSA-x527-x647-q7gg, GHSA-89gr-r52h-f8rx, GHSA-f5wc-c3c7-36mc, GHSA-jppx-rxg9-jmrx, GHSA-rm3j-f69w-wqmq, GHSA-vgwf-h737-ff37, GHSA-q4h4-gmj2-qvw2, GHSA-w879-237q-wc7r, GHSA-45gg-vh54-h5m9, GHSA-qpw4-5x99-6vjp, GHSA-78mq-xcr3-xm33, GHSA-9m57-25v3-79x9 (all published 2026-06-25, fixed 0.52.0)
- Severity checks: GHSA-56w8-48fp-6mgv (CVE-2025-47913) HIGH; GHSA-j5w8-q4qc-rx2x (CVE-2025-58181) MODERATE
- Go announcement: https://groups.google.com/g/golang-announce/c/a082jnz-LvI ; Go vuln IDs https://pkg.go.dev/vuln/GO-2026-5005 ... GO-2026-5033 (cited from GHSA references, not fetched)
- Versions: https://proxy.golang.org/golang.org/x/crypto/@v/v0.52.0.info (2026-05-22), @latest (v0.62.0, 2026-12-15)
