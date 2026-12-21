# Advisory review 2026-12-21 04:59 UTC — evidence

## Triage
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.18; no entries added since the 2026-12-20 pass; no pyjwt or dompurify entries)
- github/advisory-database sparse shallow clone (https://github.com/github/advisory-database.git), HEAD commit 2026-12-21 00:35 UTC: no GitHub-reviewed records published 2026-12-19 to 2026-12-21; 2026-12-18 records were low-download packages (terriajs-server, Vaadin, plumber, openremote, pretalx, zserio-runtime)
- WebSearch 'open source security advisory December 2026 critical vulnerability patch': only undated IBM Support bulletins

## PyJWT
- https://pypi.org/pypi/pyjwt/json (latest 2.15.1; 2.13.0 2026-05-21, 2.14.0 2026-09-11, 2.15.0 2026-09-23, 2.15.1 2026-09-28)
- https://raw.githubusercontent.com/jpadilla/pyjwt/master/CHANGELOG.rst (2.14.0 / 2.15.0 Security sections; confirms GHSA-gvp8-978c-rx2q fixed in 2.14.0)
- advisory-database/advisories/github-reviewed/2022/05/GHSA-ffqj-6fqr-9h24/GHSA-ffqj-6fqr-9h24.json ; https://github.com/advisories/GHSA-ffqj-6fqr-9h24 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-ffqj-6fqr-9h24
- advisory-database/advisories/github-reviewed/2022/05/GHSA-r9jw-mwhq-wp62/GHSA-r9jw-mwhq-wp62.json ; https://github.com/advisories/GHSA-r9jw-mwhq-wp62 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-r9jw-mwhq-wp62
- advisory-database/advisories/github-reviewed/2024/12/GHSA-75c5-xw7c-p5pm/GHSA-75c5-xw7c-p5pm.json ; https://github.com/advisories/GHSA-75c5-xw7c-p5pm ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-75c5-xw7c-p5pm
- advisory-database/advisories/github-reviewed/2026/03/GHSA-752w-5fwx-jx9f/GHSA-752w-5fwx-jx9f.json ; https://github.com/advisories/GHSA-752w-5fwx-jx9f ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-752w-5fwx-jx9f
- advisory-database/advisories/github-reviewed/2026/06/GHSA-993g-76c3-p5m4/GHSA-993g-76c3-p5m4.json ; https://github.com/advisories/GHSA-993g-76c3-p5m4 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-993g-76c3-p5m4
- advisory-database/advisories/github-reviewed/2026/06/GHSA-fhv5-28vv-h8m8/GHSA-fhv5-28vv-h8m8.json ; https://github.com/advisories/GHSA-fhv5-28vv-h8m8 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-fhv5-28vv-h8m8
- advisory-database/advisories/github-reviewed/2026/06/GHSA-jq35-7prp-9v3f/GHSA-jq35-7prp-9v3f.json ; https://github.com/advisories/GHSA-jq35-7prp-9v3f ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-jq35-7prp-9v3f
- advisory-database/advisories/github-reviewed/2026/06/GHSA-w7vc-732c-9m39/GHSA-w7vc-732c-9m39.json ; https://github.com/advisories/GHSA-w7vc-732c-9m39 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-w7vc-732c-9m39
- advisory-database/advisories/github-reviewed/2026/06/GHSA-xgmm-8j9v-c9wx/GHSA-xgmm-8j9v-c9wx.json ; https://github.com/advisories/GHSA-xgmm-8j9v-c9wx ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-xgmm-8j9v-c9wx
- advisory-database/advisories/github-reviewed/2026/09/GHSA-2gx3-rcp4-g85q/GHSA-2gx3-rcp4-g85q.json ; https://github.com/advisories/GHSA-2gx3-rcp4-g85q ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-2gx3-rcp4-g85q
- advisory-database/advisories/github-reviewed/2026/09/GHSA-42vr-xj54-vc7v/GHSA-42vr-xj54-vc7v.json ; https://github.com/advisories/GHSA-42vr-xj54-vc7v ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-42vr-xj54-vc7v
- advisory-database/advisories/github-reviewed/2026/09/GHSA-8wjv-2p76-3863/GHSA-8wjv-2p76-3863.json ; https://github.com/advisories/GHSA-8wjv-2p76-3863 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-8wjv-2p76-3863
- advisory-database/advisories/github-reviewed/2026/09/GHSA-9j54-fg26-wv3r/GHSA-9j54-fg26-wv3r.json ; https://github.com/advisories/GHSA-9j54-fg26-wv3r ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-9j54-fg26-wv3r
- advisory-database/advisories/github-reviewed/2026/09/GHSA-9v7f-9g4p-ffgj/GHSA-9v7f-9g4p-ffgj.json ; https://github.com/advisories/GHSA-9v7f-9g4p-ffgj ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-9v7f-9g4p-ffgj
- advisory-database/advisories/github-reviewed/2026/09/GHSA-ffc3-869f-jxw9/GHSA-ffc3-869f-jxw9.json ; https://github.com/advisories/GHSA-ffc3-869f-jxw9 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-ffc3-869f-jxw9
- advisory-database/advisories/github-reviewed/2026/09/GHSA-gvp8-978c-rx2q/GHSA-gvp8-978c-rx2q.json ; https://github.com/advisories/GHSA-gvp8-978c-rx2q ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-gvp8-978c-rx2q
- advisory-database/advisories/github-reviewed/2026/09/GHSA-hxm8-2xgr-2p9m/GHSA-hxm8-2xgr-2p9m.json ; https://github.com/advisories/GHSA-hxm8-2xgr-2p9m ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-hxm8-2xgr-2p9m
- advisory-database/advisories/github-reviewed/2026/09/GHSA-jwrc-g2q2-pq5p/GHSA-jwrc-g2q2-pq5p.json ; https://github.com/advisories/GHSA-jwrc-g2q2-pq5p ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-jwrc-g2q2-pq5p
- advisory-database/advisories/github-reviewed/2026/09/GHSA-p4g4-x82p-q773/GHSA-p4g4-x82p-q773.json ; https://github.com/advisories/GHSA-p4g4-x82p-q773 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-p4g4-x82p-q773
- advisory-database/advisories/github-reviewed/2026/09/GHSA-r6x4-923q-g947/GHSA-r6x4-923q-g947.json ; https://github.com/advisories/GHSA-r6x4-923q-g947 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-r6x4-923q-g947
- advisory-database/advisories/github-reviewed/2026/09/GHSA-w2cx-738m-mc7w/GHSA-w2cx-738m-mc7w.json ; https://github.com/advisories/GHSA-w2cx-738m-mc7w ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-w2cx-738m-mc7w
- advisory-database/advisories/github-reviewed/2026/09/GHSA-w6j9-cwv2-h6wq/GHSA-w6j9-cwv2-h6wq.json ; https://github.com/advisories/GHSA-w6j9-cwv2-h6wq ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-w6j9-cwv2-h6wq
- advisory-database/advisories/github-reviewed/2026/10/GHSA-pxh4-856f-4h89/GHSA-pxh4-856f-4h89.json ; https://github.com/advisories/GHSA-pxh4-856f-4h89 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-pxh4-856f-4h89
- advisory-database/advisories/github-reviewed/2026/10/GHSA-x33g-cr3x-6449/GHSA-x33g-cr3x-6449.json ; https://github.com/advisories/GHSA-x33g-cr3x-6449 ; https://github.com/jpadilla/pyjwt/security/advisories/GHSA-x33g-cr3x-6449

## DOMPurify
- https://registry.npmjs.org/dompurify (latest 3.5.2 published 2026-12-20; 3.5.0 2026-11-22; newest 2.x is 2.5.9, 2026-03-05)
- advisory-database/advisories/github-reviewed/2020/08/GHSA-chqj-j4fh-rw7m/GHSA-chqj-j4fh-rw7m.json ; https://github.com/advisories/GHSA-chqj-j4fh-rw7m
- advisory-database/advisories/github-reviewed/2020/09/GHSA-mjjq-c88q-qhr6/GHSA-mjjq-c88q-qhr6.json ; https://github.com/advisories/GHSA-mjjq-c88q-qhr6
- advisory-database/advisories/github-reviewed/2020/12/GHSA-63q7-h895-m982/GHSA-63q7-h895-m982.json ; https://github.com/advisories/GHSA-63q7-h895-m982
- advisory-database/advisories/github-reviewed/2023/01/GHSA-h6p3-p4vx-wr8q/GHSA-h6p3-p4vx-wr8q.json ; https://github.com/advisories/GHSA-h6p3-p4vx-wr8q
- advisory-database/advisories/github-reviewed/2023/01/GHSA-pgjv-jrg2-gq3v/GHSA-pgjv-jrg2-gq3v.json ; https://github.com/advisories/GHSA-pgjv-jrg2-gq3v
- advisory-database/advisories/github-reviewed/2023/11/GHSA-8hgg-xxm5-3873/GHSA-8hgg-xxm5-3873.json ; https://github.com/advisories/GHSA-8hgg-xxm5-3873
- advisory-database/advisories/github-reviewed/2024/09/GHSA-mmhx-hmjr-r674/GHSA-mmhx-hmjr-r674.json ; https://github.com/advisories/GHSA-mmhx-hmjr-r674
- advisory-database/advisories/github-reviewed/2024/10/GHSA-gx9m-whjm-85jf/GHSA-gx9m-whjm-85jf.json ; https://github.com/advisories/GHSA-gx9m-whjm-85jf
- advisory-database/advisories/github-reviewed/2024/10/GHSA-p3vf-v8qc-cwcr/GHSA-p3vf-v8qc-cwcr.json ; https://github.com/advisories/GHSA-p3vf-v8qc-cwcr
- advisory-database/advisories/github-reviewed/2025/02/GHSA-vhxf-7vqr-mrjg/GHSA-vhxf-7vqr-mrjg.json ; https://github.com/advisories/GHSA-vhxf-7vqr-mrjg
- advisory-database/advisories/github-reviewed/2026/03/GHSA-h8r8-wccr-v5f2/GHSA-h8r8-wccr-v5f2.json ; https://github.com/advisories/GHSA-h8r8-wccr-v5f2
- advisory-database/advisories/github-reviewed/2026/03/GHSA-v2wj-7wpq-c8vv/GHSA-v2wj-7wpq-c8vv.json ; https://github.com/advisories/GHSA-v2wj-7wpq-c8vv
- advisory-database/advisories/github-reviewed/2026/03/GHSA-v8jm-5vwx-cfxm/GHSA-v8jm-5vwx-cfxm.json ; https://github.com/advisories/GHSA-v8jm-5vwx-cfxm
- advisory-database/advisories/github-reviewed/2026/04/GHSA-39q2-94rc-95cp/GHSA-39q2-94rc-95cp.json ; https://github.com/advisories/GHSA-39q2-94rc-95cp
- advisory-database/advisories/github-reviewed/2026/04/GHSA-cj63-jhhr-wcxv/GHSA-cj63-jhhr-wcxv.json ; https://github.com/advisories/GHSA-cj63-jhhr-wcxv
- advisory-database/advisories/github-reviewed/2026/04/GHSA-cjmm-f4jc-qw8r/GHSA-cjmm-f4jc-qw8r.json ; https://github.com/advisories/GHSA-cjmm-f4jc-qw8r
- advisory-database/advisories/github-reviewed/2026/04/GHSA-crv5-9vww-q3g8/GHSA-crv5-9vww-q3g8.json ; https://github.com/advisories/GHSA-crv5-9vww-q3g8
- advisory-database/advisories/github-reviewed/2026/04/GHSA-h7mw-gpvr-xq4m/GHSA-h7mw-gpvr-xq4m.json ; https://github.com/advisories/GHSA-h7mw-gpvr-xq4m
- advisory-database/advisories/github-reviewed/2026/04/GHSA-v9jr-rg53-9pgp/GHSA-v9jr-rg53-9pgp.json ; https://github.com/advisories/GHSA-v9jr-rg53-9pgp
- advisory-database/advisories/github-reviewed/2026/06/GHSA-76mc-f452-cxcm/GHSA-76mc-f452-cxcm.json ; https://github.com/advisories/GHSA-76mc-f452-cxcm
- advisory-database/advisories/github-reviewed/2026/06/GHSA-87xg-pxx2-7hvx/GHSA-87xg-pxx2-7hvx.json ; https://github.com/advisories/GHSA-87xg-pxx2-7hvx
- advisory-database/advisories/github-reviewed/2026/06/GHSA-cmwh-pvxp-8882/GHSA-cmwh-pvxp-8882.json ; https://github.com/advisories/GHSA-cmwh-pvxp-8882
- advisory-database/advisories/github-reviewed/2026/06/GHSA-gvmj-g25r-r7wr/GHSA-gvmj-g25r-r7wr.json ; https://github.com/advisories/GHSA-gvmj-g25r-r7wr
- advisory-database/advisories/github-reviewed/2026/06/GHSA-hpcv-96wg-7vj8/GHSA-hpcv-96wg-7vj8.json ; https://github.com/advisories/GHSA-hpcv-96wg-7vj8
- advisory-database/advisories/github-reviewed/2026/06/GHSA-r47g-fvhr-h676/GHSA-r47g-fvhr-h676.json ; https://github.com/advisories/GHSA-r47g-fvhr-h676
- advisory-database/advisories/github-reviewed/2026/06/GHSA-rp9w-3fw7-7cwq/GHSA-rp9w-3fw7-7cwq.json ; https://github.com/advisories/GHSA-rp9w-3fw7-7cwq
- advisory-database/advisories/github-reviewed/2026/06/GHSA-vxr8-fq34-vvx9/GHSA-vxr8-fq34-vvx9.json ; https://github.com/advisories/GHSA-vxr8-fq34-vvx9
- advisory-database/advisories/github-reviewed/2026/06/GHSA-x4vx-rjvf-j5p4/GHSA-x4vx-rjvf-j5p4.json ; https://github.com/advisories/GHSA-x4vx-rjvf-j5p4
- advisory-database/advisories/github-reviewed/2026/07/GHSA-c2j3-45gr-mqc4/GHSA-c2j3-45gr-mqc4.json ; https://github.com/advisories/GHSA-c2j3-45gr-mqc4
- advisory-database/advisories/github-reviewed/2026/07/GHSA-jxrp-r7gx-q4j8/GHSA-jxrp-r7gx-q4j8.json ; https://github.com/advisories/GHSA-jxrp-r7gx-q4j8
- advisory-database/advisories/github-reviewed/2026/08/GHSA-55q2-fjhq-7xh7/GHSA-55q2-fjhq-7xh7.json ; https://github.com/advisories/GHSA-55q2-fjhq-7xh7
- advisory-database/advisories/github-reviewed/2026/09/GHSA-p98j-92pf-mc4p/GHSA-p98j-92pf-mc4p.json ; https://github.com/advisories/GHSA-p98j-92pf-mc4p
- advisory-database/advisories/github-reviewed/2026/10/GHSA-6688-9rhm-gjv2/GHSA-6688-9rhm-gjv2.json ; https://github.com/advisories/GHSA-6688-9rhm-gjv2
- advisory-database/advisories/github-reviewed/2026/10/GHSA-c6gr-qvv4-5v3f/GHSA-c6gr-qvv4-5v3f.json ; https://github.com/advisories/GHSA-c6gr-qvv4-5v3f
- advisory-database/advisories/github-reviewed/2026/10/GHSA-cg2g-xh64-v4q7/GHSA-cg2g-xh64-v4q7.json ; https://github.com/advisories/GHSA-cg2g-xh64-v4q7
- advisory-database/advisories/github-reviewed/2026/10/GHSA-mrv2-3pqr-j5jr/GHSA-mrv2-3pqr-j5jr.json ; https://github.com/advisories/GHSA-mrv2-3pqr-j5jr
- advisory-database/advisories/github-reviewed/2026/12/GHSA-94h2-9755-qfgp/GHSA-94h2-9755-qfgp.json ; https://github.com/advisories/GHSA-94h2-9755-qfgp
- advisory-database/advisories/github-reviewed/2026/12/GHSA-hrxw-jjj6-2g2j/GHSA-hrxw-jjj6-2g2j.json ; https://github.com/advisories/GHSA-hrxw-jjj6-2g2j
- advisory-database/advisories/github-reviewed/2026/12/GHSA-qm7q-q8h9-jg8q/GHSA-qm7q-q8h9-jg8q.json ; https://github.com/advisories/GHSA-qm7q-q8h9-jg8q
- Upstream advisories: https://github.com/cure53/DOMPurify/security/advisories/<GHSA-id> for each 2026 record (linked from the GHSA references)
- Withdrawn duplicates excluded: GHSA-jxrp-r7gx-q4j8 (dup of GHSA-c2j3-45gr-mqc4), GHSA-94h2-9755-qfgp (dup of GHSA-qm7q-q8h9-jg8q)

## Not reachable / not used
- pypistats.org and api.npmjs.org (download counts not refreshed); api.osv.dev not tried (documented blocked)
- CVSS 3.1 base scores computed locally from GHSA vectors with the PyPI 'cvss' library
