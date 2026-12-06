# Advisory review 2026-12-06 04:59 UTC

Targets: kubernetes/istio (new page), go/github.com/pion/dtls (new page).

## Selection
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.04; no change since the 2026-12-05 pass; no Istio or pion/dtls entry)
- Web search "open source security advisory vulnerability December 2026": only undated IBM bulletins, no confirmed lead.
- Sparse clone of github/advisory-database (`advisories/github-reviewed`), HEAD commit 2026-12-06T03:35:55Z: listed every reviewed advisory published 2026-11-28 or later and matched against KB pages. Istio (17 advisories 2026-12-04) and pion/dtls (6 advisories 2026-11-30 to 12-03, carried as a lead since 2026-12-04) had no KB page.

## Istio
- GHSA records under advisories/github-reviewed/<YYYY>/<MM>/<GHSA-id>/ for package istio.io/istio (28 records):
  2026-12-04: GHSA-rr2c-p22p-6r9r, GHSA-cxwg-46mx-q8hf, GHSA-jjv7-h974-mjch, GHSA-r567-vfff-9c27, GHSA-7vw6-2xxx-fch6, GHSA-g435-phf9-7g5m, GHSA-vwc3-94w5-r373, GHSA-635j-qv98-9275, GHSA-7p2q-4xvg-vxc6, GHSA-w44g-8m76-8gc5, GHSA-2crx-44xc-8wq7, GHSA-7m6f-j3gp-2r53, GHSA-9gqj-583v-mpqp, GHSA-gf6w-6mxv-5fj4, GHSA-94hp-7c48-x2x3, GHSA-8jw7-82jp-wr2c, GHSA-qm8v-g4f9-qhjx
  2026-04-16: GHSA-fgw5-hp8f-xfhc, GHSA-9gcg-w975-3rjh
  2019-2022: GHSA-xwx5-5c9g-x68x, GHSA-856q-xv3c-7f2f, GHSA-7774-7vr3-cc8j, GHSA-hqxw-mm44-gc4r, GHSA-6q5m-22mq-q2xv, GHSA-82mm-ffjr-h86c, GHSA-vc7h-cmp3-4hw5, GHSA-qcvw-82hh-gq38, GHSA-6g5f-f5pm-mjrg
  Fixed releases taken from each record's "Fixes are available in ..." text and release-tag references (ranges use pseudo-versions).
- https://raw.githubusercontent.com/istio/istio/master/.github/SECURITY.md (reporting and bulletin links)
- `git ls-remote --tags https://github.com/istio/istio` (latest tags 1.30.9, 1.31.5, 1.32.1)
- Not reachable / not used: istio.io bulletins.

## pion/dtls
- GHSA records for github.com/pion/dtls, /v2, /v3, /v4: GHSA-hhpj-h56m-9f2p, GHSA-7c2r-jhm9-43vf, GHSA-cqhp-ggp7-58qj, GHSA-jm57-r6vj-mwg9, GHSA-jp25-wc3w-p9xp, GHSA-qpgj-64qg-5m4r, GHSA-wg4g-wm44-ch5j, GHSA-9f3f-wv7r-qc8r, GHSA-4xgv-j62q-h3rj, GHSA-hxp2-xqf3-v83h, GHSA-w45j-f832-hxvh, GHSA-cm8f-h6j3-p25c, GHSA-cx94-mrg9-rq4j, GHSA-7gfg-6934-mqq2
- https://proxy.golang.org/github.com/pion/dtls/v2/@latest (v2.2.12, 2024-07-20)
- https://proxy.golang.org/github.com/pion/dtls/v3/@latest (v3.1.16, 2026-11-14)
- https://proxy.golang.org/github.com/pion/dtls/v4/@latest (v4.0.2, 2026-11-12)
- https://proxy.golang.org/github.com/pion/dtls/v3/@v/v3.1.13.info and v3.1.14.info (both 2026-10-16)
- https://raw.githubusercontent.com/pion/.github/master/SECURITY.md (security contact)
