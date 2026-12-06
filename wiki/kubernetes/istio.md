# Istio (Kubernetes)

**Registry:** k8s (Helm charts / container images; Go module `istio.io/istio`)
**Weekly Downloads:** unknown (as of 2026-12-06)
**Repository:** https://github.com/istio/istio
**Security Contact:** private reporting per https://istio.io/about/security-vulnerabilities/ (linked from the repository's `.github/SECURITY.md`)
**Disclosure Policy:** https://istio.io/about/security-vulnerabilities/ (bulletins at https://istio.io/news/security/)
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|

*No audits on record.*

## Known Vulnerabilities

All rows come from GitHub-reviewed advisories for the Go module `istio.io/istio`. Istio does not tag Go semver releases, so the GHSA ranges use pseudo-versions; the "Fixed in" column uses the Istio patch releases each advisory names. Severity is the GHSA rating with its CVSS v3.1 vector where the record gives one.

### 2026-12-04 batch (17 advisories)

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-145364 / GHSA-rr2c-p22p-6r9r | High (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N) | **Ambient mode mTLS bypass.** An operator-precedence bug in `convertPeerAuthentication()` drops per-port `STRICT` mTLS when a workload `PeerAuthentication` is `PERMISSIVE` / `DISABLE` and only the mesh-wide policy is `STRICT`; ztunnel then accepts plaintext on that port. Sidecar mode is not affected. | 1.30.8 / 1.31.4 | [GHSA-rr2c-p22p-6r9r](https://github.com/advisories/GHSA-rr2c-p22p-6r9r) |
| CVE-2026-145240 / GHSA-cxwg-46mx-q8hf | High (AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N) | **Sidecar TPROXY mTLS / AuthorizationPolicy bypass** through a stale conntrack ESTABLISHED entry when ephemeral ports are reused. | 1.30.8 / 1.31.4 | [GHSA-cxwg-46mx-q8hf](https://github.com/advisories/GHSA-cxwg-46mx-q8hf) |
| CVE-2026-145366 / GHSA-jjv7-h974-mjch | High (AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N) | **Workload identity impersonation with an external certificate signer.** `ExtractIDsFromSAN` matched SAN entries on tag number alone, so a mis-encoded SAN (wrong ASN.1 class or a `spiffe://` value in a DNS / email slot) was returned as an identity. Fix covers istiod and ztunnel. | 1.30.9 / 1.31.5 / 1.32.1 | [GHSA-jjv7-h974-mjch](https://github.com/advisories/GHSA-jjv7-h974-mjch) |
| CVE-2026-145368 / GHSA-r567-vfff-9c27 | High (AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H) | **Unauthenticated istiod crash** on an xDS NACK for a resource type the stream never subscribed to. The plaintext xDS port 15010 needs no authentication, so any workload that can reach istiod can keep the control plane down. | 1.30.9 / 1.31.5 / 1.32.1 | [GHSA-r567-vfff-9c27](https://github.com/advisories/GHSA-r567-vfff-9c27) |
| CVE-2026-145370 / GHSA-7vw6-2xxx-fch6 | High (AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H) | **Control-plane DoS via unbounded JWKS fetch.** A user who can create a `RequestAuthentication` can point `jwksUri` or `issuer` at a huge response; istiod is OOM-killed and the background refresher re-fetches after every restart. | 1.30.9 / 1.31.5 / 1.32.1 | [GHSA-7vw6-2xxx-fch6](https://github.com/advisories/GHSA-7vw6-2xxx-fch6) |
| CVE-2026-145371 / GHSA-g435-phf9-7g5m | High (AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H) | **istiod crash (ambient)** via a DNS ServiceEntry enrolled in a waypoint that resolves to no endpoints; needs only namespace-scoped permissions. | 1.30.9 / 1.31.5 / 1.32.1 | [GHSA-g435-phf9-7g5m](https://github.com/advisories/GHSA-g435-phf9-7g5m) |
| CVE-2026-145372 / GHSA-vwc3-94w5-r373 | High (AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H) | **istiod crash loop when Gateway API is disabled** (`PILOT_ENABLE_GATEWAY_API=false`), through the `gateway-name` pod label or a cross-namespace gateway credential reference. | 1.30.9 / 1.31.5 / 1.32.1 (per release references) | [GHSA-vwc3-94w5-r373](https://github.com/advisories/GHSA-vwc3-94w5-r373) |
| CVE-2026-145238 / GHSA-635j-qv98-9275 | High (AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H) | **istiod crash** from one `istio.io/debug` xDS request with a malformed resource name, sent by any workload with a mesh identity. | 1.30.8 / 1.31.4 | [GHSA-635j-qv98-9275](https://github.com/advisories/GHSA-635j-qv98-9275) |
| CVE-2026-144420 / GHSA-7p2q-4xvg-vxc6 | High (AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H) | **Mesh-wide istiod crash (ambient)** when a ServiceEntry claims an IP-addressed waypoint's address. | 1.29.9 / 1.30.6 / 1.31.2 | [GHSA-7p2q-4xvg-vxc6](https://github.com/advisories/GHSA-7p2q-4xvg-vxc6) |
| CVE-2026-144419 / GHSA-w44g-8m76-8gc5 | High (AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N) | **AuthorizationPolicy method bypass over HTTP/2.** `methods` / `notMethods` compile to a case-sensitive matcher, so `post` instead of `POST` skips a DENY rule. HTTP/1.1 is not affected. | 1.29.9 / 1.30.6 / 1.31.2 | [GHSA-w44g-8m76-8gc5](https://github.com/advisories/GHSA-w44g-8m76-8gc5) |
| CVE-2026-145367 / GHSA-2crx-44xc-8wq7 | Moderate (AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:N) | **ztunnel ignores AuthorizationPolicy trust-domain fields** (`trustDomains`, `notTrustDomains`, `source.trustDomain`) in ambient mode, so DENY rules on them have no effect. | 1.30.9 / 1.31.5 / 1.32.1 | [GHSA-2crx-44xc-8wq7](https://github.com/advisories/GHSA-2crx-44xc-8wq7) |
| CVE-2026-145236 / GHSA-7m6f-j3gp-2r53 | Moderate (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N) | **AuthorizationPolicy `:authority` / `host` conditions bypassed** by changing the host's letter case. | 1.30.8 / 1.31.4 | [GHSA-7m6f-j3gp-2r53](https://github.com/advisories/GHSA-7m6f-j3gp-2r53) |
| CVE-2026-145239 / GHSA-9gqj-583v-mpqp | Moderate (AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L/A:L) | **`ipBlocks` / `notIpBlocks` / `source.ip` not enforced** on ambient waypoints and sidecar HBONE inbound; rules match Envoy's internal listener address, so DENY rules fail open. | 1.30.8 / 1.31.4 | [GHSA-9gqj-583v-mpqp](https://github.com/advisories/GHSA-9gqj-583v-mpqp) |
| CVE-2026-145237 / GHSA-gf6w-6mxv-5fj4 | Moderate (AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:N/A:N) | **Cross-cluster secret disclosure** in multicluster installs: a proxy can claim a different `CLUSTER_ID` than its token was validated against and receive that cluster's secrets. | 1.30.8 / 1.31.4 | [GHSA-gf6w-6mxv-5fj4](https://github.com/advisories/GHSA-gf6w-6mxv-5fj4) |
| CVE-2026-145369 / GHSA-94hp-7c48-x2x3 | Moderate (AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:L) | **Strict gateway merging bypass.** Validation does not reject the internal annotations `internal.istio.io/gateway-semantics` and `service-account-name`, so a namespace user's `Gateway` can be merged into a managed Gateway API gateway. | 1.30.9 / 1.31.5 / 1.32.1 | [GHSA-94hp-7c48-x2x3](https://github.com/advisories/GHSA-94hp-7c48-x2x3) |
| CVE-2026-144421 / GHSA-8jw7-82jp-wr2c | Moderate (AV:N/AC:H/PR:L/UI:N/S:C/C:N/I:N/A:H) | **istiod crash (ambient)** from an AuthorizationPolicy with an empty `to` or `from` entry. | 1.30.8 / 1.31.4 | [GHSA-8jw7-82jp-wr2c](https://github.com/advisories/GHSA-8jw7-82jp-wr2c) |
| CVE-2026-144418 / GHSA-qm8v-g4f9-qhjx | Moderate (AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:N) | **BackendTLSPolicy fails open to plaintext on sidecars** when `caCertificateRefs` cannot be resolved; gateways fail closed. | 1.29.7 / 1.30.4 (1.31.1 per release references) | [GHSA-qm8v-g4f9-qhjx](https://github.com/advisories/GHSA-qm8v-g4f9-qhjx) |

### Earlier advisories

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-41413 / GHSA-fgw5-hp8f-xfhc | Moderate (AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:N/A:N) | SSRF via `RequestAuthentication` `jwksUri`: istiod fetched internal / link-local URLs and could distribute the response through xDS. 1.29.1 / 1.28.5 / 1.27.8 held an incomplete fix. | 1.28.6 / 1.29.2 | [GHSA-fgw5-hp8f-xfhc](https://github.com/advisories/GHSA-fgw5-hp8f-xfhc) |
| CVE-2026-39350 / GHSA-9gcg-w975-3rjh | Moderate (AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:N) | AuthorizationPolicy `serviceAccounts` / `notServiceAccounts` treated `.` as a regex wildcard, so ALLOW rules over-matched and DENY rules missed variants. | 1.27.9 / 1.28.6 / 1.29.2 | [GHSA-9gcg-w975-3rjh](https://github.com/advisories/GHSA-9gcg-w975-3rjh) |
| CVE-2022-31045 / GHSA-xwx5-5c9g-x68x | Moderate | Ill-formed headers may lead to unexpected behavior. | 1.12.18 / 1.13.5 / 1.14.1 | [GHSA-xwx5-5c9g-x68x](https://github.com/advisories/GHSA-xwx5-5c9g-x68x) |
| CVE-2022-23635 / GHSA-856q-xv3c-7f2f | High | Unauthenticated control-plane denial of service. | 1.11.7 / 1.12.4 / 1.13.1 | [GHSA-856q-xv3c-7f2f](https://github.com/advisories/GHSA-856q-xv3c-7f2f) |
| CVE-2021-39155 / GHSA-7774-7vr3-cc8j | High | Authorization policy bypass through case-insensitive host comparison. | 1.9.8 / 1.10.4 / 1.11.1 | [GHSA-7774-7vr3-cc8j](https://github.com/advisories/GHSA-7774-7vr3-cc8j) |
| CVE-2021-39156 / GHSA-hqxw-mm44-gc4r | High | Fragments in the request path can bypass authorization policy. | 1.9.8 / 1.10.4 / 1.11.1 | [GHSA-hqxw-mm44-gc4r](https://github.com/advisories/GHSA-hqxw-mm44-gc4r) |
| CVE-2021-31920 / GHSA-6q5m-22mq-q2xv | Moderate | Authorization bypass. | 1.8.6 / 1.9.5 | [GHSA-6q5m-22mq-q2xv](https://github.com/advisories/GHSA-6q5m-22mq-q2xv) |
| CVE-2020-16844 / GHSA-82mm-ffjr-h86c | Moderate | Authorization bypass. | 1.5.9 / 1.6.8 | [GHSA-82mm-ffjr-h86c](https://github.com/advisories/GHSA-82mm-ffjr-h86c) |
| CVE-2019-18817 / GHSA-vc7h-cmp3-4hw5 | High | Denial of service (1.3.x). | 1.3.5 | [GHSA-vc7h-cmp3-4hw5](https://github.com/advisories/GHSA-vc7h-cmp3-4hw5) |
| CVE-2019-14993 / GHSA-qcvw-82hh-gq38 | High | ReDoS. | 1.1.13 / 1.2.4 | [GHSA-qcvw-82hh-gq38](https://github.com/advisories/GHSA-qcvw-82hh-gq38) |
| CVE-2019-12243 / GHSA-6g5f-f5pm-mjrg | High | Inbound TCP connections not checked against istio-policy (1.1.x). | 1.1.7 | [GHSA-6g5f-f5pm-mjrg](https://github.com/advisories/GHSA-6g5f-f5pm-mjrg) |

Live record: https://osv.dev/list?ecosystem=Go&q=istio.io/istio

## Security Posture Notes

Istio is a CNCF-graduated service mesh. The 2026-12-04 batch (published as GitHub repository advisories and reviewed into the GitHub Advisory Database the same day) is the largest single Istio disclosure in the database: 17 advisories, 10 High and 7 Moderate. They cluster into three themes:

- **Policy enforcement gaps.** Seven advisories let traffic skip mTLS or AuthorizationPolicy: ambient per-port STRICT mTLS (CVE-2026-145364), TPROXY conntrack reuse (CVE-2026-145240), case-sensitive method and host matching (CVE-2026-144419, CVE-2026-145236, repeating the 2021 CVE-2021-39155 pattern), IP-block rules on waypoints (CVE-2026-145239), trust-domain rules in ztunnel (CVE-2026-145367), and BackendTLSPolicy plaintext fallback (CVE-2026-144418). Several are ambient-mode-only divergences from sidecar behavior.
- **Control-plane DoS.** Seven advisories crash or OOM istiod. CVE-2026-145368 needs no authentication: any workload that can reach the plaintext xDS port 15010 can crash istiod. The rest need a mesh identity or namespace-scoped write access to ServiceEntry, AuthorizationPolicy, RequestAuthentication or pod labels. A crashed istiod stops pushing configuration to the whole mesh.
- **Identity and multitenancy.** SAN parsing with external signers (CVE-2026-145366), multicluster `CLUSTER_ID` spoofing (CVE-2026-145237) and Gateway merge annotations (CVE-2026-145369).

To cover every 2026-12-04 advisory, run 1.30.9, 1.31.5 or 1.32.1 or later (latest tags at this pass: 1.30.9, 1.31.5, 1.32.1). The 1.29 line's last fixes in this batch are 1.29.9 (two advisories) and 1.29.7; the other advisories name no 1.29 release. None of the Istio CVEs is in CISA KEV (catalog 2026.12.04).

Istio's own security bulletins (ISTIO-SECURITY-YYYY-NNN on istio.io, blocked from this environment) also cover Envoy CVEs fixed through Istio's proxy image. Those are not GHSA records for `istio.io/istio` and are not mapped here.

## Dependencies of Note

- Envoy proxy (data plane): Envoy CVEs reach Istio through `istio/proxy` builds and Istio bulletins; not mapped on this page.
- `golang.org/x/net`: see [[go/golang.org-x-net]]
- `google.golang.org/grpc` (xDS server): see [[go/google.golang.org/grpc]]

## Open Questions

- Map Istio's own bulletins (ISTIO-SECURITY-2019 to 2026), especially Envoy-sourced CVEs, when istio.io or the `istio/istio.io` repository content is reachable.
- Release dates for 1.30.8 / 1.31.4 / 1.32.0 and 1.30.9 / 1.31.5 / 1.32.1 were not verified; fix commits in the GHSA ranges date from 2026-11-04 to 2026-12-03.
- Confirm whether 1.29.x received fixes for the 1.30.8 / 1.30.9 rows or is out of support.

## Related Pages

- [[kubernetes/cilium]]
- [[kubernetes/ingress-nginx]]
- [[kubernetes/kube-apiserver]]
- [[kubernetes/index]]

---
*Last updated: 2026-12-06 | Sources: 29*
