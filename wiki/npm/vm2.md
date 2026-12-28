# vm2 (npm)

**Registry:** npm
**Weekly Downloads:** unknown (as of 2026-12-28; api.npmjs.org is blocked from the review environment)
**Repository:** https://github.com/patriksimek/vm2
**Security Contact:** GitHub private vulnerability reporting on patriksimek/vm2 (per SECURITY.md)
**Disclosure Policy:** https://github.com/patriksimek/vm2/blob/main/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-28 | Claude Code nightly advisory review | package advisory mapping | public-source curation (GitHub Advisory Database sparse clone, CISA KEV, npm registry metadata, upstream SECURITY.md) | Mapped all 80 non-withdrawn GitHub-reviewed records (53 Critical, 14 High, 12 Moderate, 1 Low); 3.12.2 clears every record with a listed fix. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |

*No public proactive audits on record.*

## Known Vulnerabilities

Rows are newest first by GitHub publish date. Descriptions are GitHub's advisory summaries with the affected range from each record. Each linked record names the upstream patriksimek/vm2 repository advisory.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-93603 / GHSA-j89j-5m6r-cr2q | Critical | vm2: Sandbox escape to host RCE via nullish this-receiver on non-strict host function. Affects versions before 3.12.1. CWE-913, CWE-94. | 3.12.1 | [GHSA](https://github.com/advisories/GHSA-j89j-5m6r-cr2q) (published 2026-12-22) |
| CVE-2026-93606 / GHSA-6454-5x88-m6jw | Critical | vm2 host Promise species handling allows sandbox escape. Affects versions before 3.12.1. CWE-693, CWE-913. | 3.12.1 | [GHSA](https://github.com/advisories/GHSA-6454-5x88-m6jw) (published 2026-12-22) |
| CVE-2026-93605 / GHSA-pq68-rvw4-xp4r | Critical | vm2 contains a sandbox escape vulnerability. Affects versions before 3.12.1. CWE-693, CWE-913. | 3.12.1 | [GHSA](https://github.com/advisories/GHSA-pq68-rvw4-xp4r) (published 2026-10-07) |
| CVE-2026-92954 / GHSA-gjq8-xm47-88rc | Critical | vm2: Host-returned Promise rejection can bypass vm2's unhandled-rejection hardening and terminate the host process. Affects 3.10.0 before 3.11.8. CWE-248, CWE-703. | 3.11.8 | [GHSA](https://github.com/advisories/GHSA-gjq8-xm47-88rc) (published 2026-10-05) |
| CVE-2026-92942 / GHSA-r4fx-v8hh-22mv | High | vm2: timeout Option Bypass via FinalizationRegistry Cleanup Callback (Unbounded Host Event-Loop Block). Affects versions before 3.11.7. CWE-400, CWE-841. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-r4fx-v8hh-22mv) (published 2026-10-05) |
| CVE-2026-92955 / GHSA-88hf-g992-jg85 | Critical | vm2: Sandbox Escape (NodeVM). Affects versions before 3.11.8. CWE-913. | 3.11.8 | [GHSA](https://github.com/advisories/GHSA-88hf-g992-jg85) (published 2026-10-05) |
| CVE-2026-100723 / GHSA-489w-w794-jq94 | Moderate | vm2: NodeVM zlib Buffers expose pooled host memory across the VM boundary. Affects versions before 3.12.2. CWE-200, CWE-787. | 3.12.2 | [GHSA](https://github.com/advisories/GHSA-489w-w794-jq94) (published 2026-10-05) |
| CVE-2026-92953 / GHSA-3vgf-8m4q-q4qr | Critical | vm2: Default VM can mutate host TypedArray and ArrayBuffer intrinsics after the host-prototype pollution fix. Affects 3.11.0 before 3.11.8. CWE-1321, CWE-913. | 3.11.8 | [GHSA](https://github.com/advisories/GHSA-3vgf-8m4q-q4qr) (published 2026-10-05) |
| CVE-2026-92934 / GHSA-x965-fc75-jpqh | Critical | vm2 sandbox escape to host RCE via revisited host-wrapped AggregateError bypassing Error sanitization cycle short-circuit. Affects versions before 3.11.8. CWE-693. | 3.11.8 | [GHSA](https://github.com/advisories/GHSA-x965-fc75-jpqh) (published 2026-10-05) |
| CVE-2026-92936 / GHSA-x6m4-chr9-cg97 | Moderate | vm2 leaks absolute host filesystem paths to sandbox code via error stack formatting. Affects 3.11.0 before 3.11.7. CWE-209, CWE-497. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-x6m4-chr9-cg97) (published 2026-10-05) |
| CVE-2026-92947 / GHSA-fcqc-726x-5wfc | Critical | vm2: Sandboxed code can read and write host-realm memory via Node's shared Buffer pool. Affects versions before 3.11.7. CWE-200, CWE-653, CWE-668. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-fcqc-726x-5wfc) (published 2026-10-05) |
| CVE-2026-100721 / GHSA-5h3f-q97h-ccvc | Critical | vm2: NodeVM custom resolution bypasses external path boundaries. Affects versions before 3.12.2. CWE-863. | 3.12.2 | [GHSA](https://github.com/advisories/GHSA-5h3f-q97h-ccvc) (published 2026-10-05) |
| CVE-2026-100722 / GHSA-2v2p-6j97-cjg9 | High | vm2: Host Promise rejection from an exposed constructor can terminate the vm2 host process. Affects versions before 3.12.2. CWE-248, CWE-703. | 3.12.2 | [GHSA](https://github.com/advisories/GHSA-2v2p-6j97-cjg9) (published 2026-10-05) |
| CVE-2026-92933 / GHSA-r273-hxvj-fxhp | Moderate | vm2: util.getCallSites() bypasses GHSA-v27g-jcqj-v8rw host-frame redaction, leaks host call stack. Affects versions before 3.11.8. CWE-200, CWE-693. | 3.11.8 | [GHSA](https://github.com/advisories/GHSA-r273-hxvj-fxhp) (published 2026-10-05) |
| CVE-2026-92959 / GHSA-f8gf-w286-fmq2 | High | vm2: `allowAsync: false` can be bypassed through Promise thenable assimilation in VM and NodeVM. Affects versions before 3.11.8. CWE-693. | 3.11.8 | [GHSA](https://github.com/advisories/GHSA-f8gf-w286-fmq2) (published 2026-10-05) |
| CVE-2026-92946 / GHSA-j3hm-6rg5-mchv | Critical | vm2: NodeVM `require.external` without an explicit `require.root` grants unrestricted host filesystem access and full RCE. Affects versions before 3.11.7. CWE-913. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-j3hm-6rg5-mchv) (published 2026-10-05) |
| CVE-2026-92956 / GHSA-wjwh-qqvp-g4p4 | Critical | vm2 sandbox escape via WebAssembly.compileStreaming Promise species bypass. Affects 3.10.1 before 3.11.7. CWE-693, CWE-913. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-wjwh-qqvp-g4p4) (published 2026-10-05) |
| CVE-2026-92948 / GHSA-qhwx-74w5-xhxq | Critical | vm2: NodeVM builtin allowlist bypass via node:test.run() execArgv allows sandbox escape. Affects 3.9.6 before 3.11.7. CWE-693. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-qhwx-74w5-xhxq) (published 2026-10-01) |
| CVE-2026-92958 / GHSA-6rh5-qq4q-97xh | High | vm2: NodeVM builtin denylist bypass via fs/promises despite -fs, allowing host filesystem writes. Affects versions before 3.11.7. CWE-269, CWE-284. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-6rh5-qq4q-97xh) (published 2026-10-01) |
| CVE-2026-92944 / GHSA-27g9-p43v-cw3v | Critical | vm2 sandbox escape on Node.js 26 through a stale PromiseThenLookupChain protector. Affects 3.10.2 before 3.11.7. CWE-693, CWE-913. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-27g9-p43v-cw3v) (published 2026-10-01) |
| CVE-2026-92938 / GHSA-6w8r-xxw2-g3hx | Critical | vm2 allows a sandboxed plugin to execute native code through `node:sqlite`. Affects 3.11.3 before 3.11.7. CWE-693. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-6w8r-xxw2-g3hx) (published 2026-10-01) |
| CVE-2026-92951 / GHSA-c48m-32m9-vx93 | Critical | vm2 Custom Module Resolver Can Bypass the External Package Allowlist by Loading a Colliding Host Package. Affects versions before 3.11.7. CWE-706, CWE-829, CWE-863. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-c48m-32m9-vx93) (published 2026-10-01) |
| CVE-2026-92940 / GHSA-h85j-hv3c-qfgq | Critical | vm2 exposes host HTTPS credentials and TLS traffic through globalAgent. Affects 3.11.3 before 3.11.7. CWE-668. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-h85j-hv3c-qfgq) (published 2026-10-01) |
| CVE-2026-92957 / GHSA-8686-vhfx-7r3j | Critical | vm2: NodeVM node:-prefixed negative builtin deny bypass exposes child_process. Affects versions before 3.11.7. CWE-269, CWE-284. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-8686-vhfx-7r3j) (published 2026-10-01) |
| CVE-2026-92950 / GHSA-jxxv-8r27-vm4p | High | vm2 CLI provides no sandbox isolation - host-realm require() is reachable from sandboxed scripts. Affects versions before 3.11.7. CWE-1188, CWE-453, CWE-829. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-jxxv-8r27-vm4p) (published 2026-10-01) |
| CVE-2026-92935 / GHSA-8hr7-r645-pc6w | Critical | vm2: NodeVM nesting guard accepts array-shaped require and permits host RCE. Affects 3.11.4 before 3.11.7. CWE-913. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-8hr7-r645-pc6w) (published 2026-10-01) |
| CVE-2026-92952 / GHSA-jf8q-945g-9q4c | Moderate | vm2: Incomplete nodejs.* symbol filtering lets sandbox override host WebStream state checks. Affects 3.11.4 before 3.11.7. CWE-669. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-jf8q-945g-9q4c) (published 2026-10-01) |
| CVE-2026-92945 / GHSA-7q3f-wx44-378m | Moderate | vm2: External module allowlist uses a raw prefix test, so a prefix-sharing sibling package is treated as allowlisted. Affects versions before 3.11.7. CWE-22, CWE-863. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-7q3f-wx44-378m) (published 2026-10-01) |
| CVE-2026-92939 / GHSA-46pr-c5wc-xffx | Critical | vm2 crypto builtin loads attacker native code through setEngine. Affects 3.11.3 before 3.11.7. CWE-114. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-46pr-c5wc-xffx) (published 2026-10-01) |
| CVE-2026-92949 / GHSA-633r-hq9m-c4ff | Moderate | vm2: vm.freeze()/vm.readonly() bypass via accessor descriptor. Affects 3.9.6 before 3.11.7. CWE-471, CWE-693. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-633r-hq9m-c4ff) (published 2026-10-01) |
| CVE-2026-92937 / GHSA-647f-g98j-qq25 | Critical | vm2: GHSA-m283-3h24-438v fix bypass leads to host RCE via call/apply indirection. Affects 3.11.6 before 3.11.7. CWE-693, CWE-94. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-647f-g98j-qq25) (published 2026-10-01) |
| CVE-2026-92941 / GHSA-98xx-8mx4-x7cm | Critical | vm2 NodeVM can replace the host process TLS trust store. Affects 3.11.3 before 3.11.7. CWE-732. | 3.11.7 | [GHSA](https://github.com/advisories/GHSA-98xx-8mx4-x7cm) (published 2026-10-01) |
| GHSA-m5w8-4gq2-6f8x | Critical | vm2: NodeVM `builtin: ['*']` exposes `os` and `dns` — process-wide observability reads AND writes that hijack the host (sibling class of GHSA-9g8x-92q2-p28f). Affects versions before 3.11.6. CWE-200, CWE-285, CWE-732. | 3.11.6 | [GHSA](https://github.com/advisories/GHSA-m5w8-4gq2-6f8x) (published 2026-08-17) |
| CVE-2026-47683 / GHSA-gmc2-2x9w-cgh9 | High | vm2's bufferAllocLimit cap bypassed by Buffer.concat and Buffer.from arrayLike. Affects versions before 3.11.6. CWE-770. | 3.11.6 | [GHSA](https://github.com/advisories/GHSA-gmc2-2x9w-cgh9) (published 2026-08-17) |
| GHSA-v836-6xw4-9cx3 | High | vm2 has Memory Exhaustion DoS via bufferAllocLimit Bypass. Affects versions before 3.11.6. CWE-770. | 3.11.6 | [GHSA](https://github.com/advisories/GHSA-v836-6xw4-9cx3) (published 2026-08-17) |
| CVE-2026-47686 / GHSA-m283-3h24-438v | Critical | VM2 has Missing Error.cause Sanitization that Enables Sandbox Escape to RCE. Affects versions before 3.11.6. CWE-693. | 3.11.6 | [GHSA](https://github.com/advisories/GHSA-m283-3h24-438v) (published 2026-08-17) |
| CVE-2026-47698 / GHSA-cfcw-xp6x-25gj | Critical | vm2: Sandbox Breakout Using Dangerous Host Proto Mutators. Affects versions before 3.11.6. CWE-913. | 3.11.6 | [GHSA](https://github.com/advisories/GHSA-cfcw-xp6x-25gj) (published 2026-08-17) |
| CVE-2026-47210 / GHSA-6j2x-vhqr-qr7q | Critical | vm2 sandbox escape via JSPI-backed Promise `.finally()` species bypass. Affects versions before 3.11.4. CWE-913. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-6j2x-vhqr-qr7q) (published 2026-05-29) |
| CVE-2026-47137 / GHSA-m4wx-m65x-ghrr | Critical | vm2 has a CVE-2023-37903 patch bypass: nesting:true without explicit require still allows full RCE. Affects versions before 3.11.4. CWE-913. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-m4wx-m65x-ghrr) (published 2026-05-29) |
| CVE-2026-47141 / GHSA-9g8x-92q2-p28f | Moderate | NodeVM observability builtins leak host process and HTTP request data. Affects versions before 3.11.4. CWE-668. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-9g8x-92q2-p28f) (published 2026-05-29) |
| CVE-2026-47135 / GHSA-m5q2-4fm3-vfqp | High | vm2 has a sandbox escape via unblocked cross-realm Symbol.for keys + missing bridge write-trap symbol checks. Affects versions before 3.11.4. CWE-693. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-m5q2-4fm3-vfqp) (published 2026-05-29) |
| CVE-2026-47131 / GHSA-v6mx-mf47-r5wg | Critical | vm2 has a Sandbox Escape issue. Affects versions before 3.11.4. CWE-913. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-v6mx-mf47-r5wg) (published 2026-05-29) |
| CVE-2026-47139 / GHSA-r9pm-gxmw-wv6p | High | NodeVM network builtin exclusions bypass via internal _http_client and _http_server. Affects versions before 3.11.4. CWE-693. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-r9pm-gxmw-wv6p) (published 2026-05-29) |
| CVE-2026-47140 / GHSA-rp36-8xq3-r6c4 | Critical | NodeVM builtin denylist bypass via process and inspector/promises allows host code execution. Affects versions before 3.11.4. CWE-693. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-rp36-8xq3-r6c4) (published 2026-05-29) |
| CVE-2026-47208 / GHSA-76w7-j9cq-rx2j | Critical | vm2 is Vulnerable to Sandbox Breakout Through Promise Species. Affects versions before 3.11.4. CWE-913. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-76w7-j9cq-rx2j) (published 2026-05-29) |
| GHSA-q3fm-4wcw-g57x | Low | vm2 setup-sandbox.js violates Defense Invariant #11 in stack-trace formatter. Affects versions before 3.11.4. CWE-693. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-q3fm-4wcw-g57x) (published 2026-05-29) |
| CVE-2026-47209 / GHSA-c4cf-2hgv-2qv6 | High | vm2's Bridge Proxy set trap ignores receiver parameter, enabling host object property injection via prototype chain. Affects versions before 3.11.4. CWE-693. | 3.11.4 | [GHSA](https://github.com/advisories/GHSA-c4cf-2hgv-2qv6) (published 2026-05-29) |
| CVE-2026-45411 / GHSA-248r-7h7q-cr24 | Critical | vm2 Has a Sandbox Breakout Using Async Generator. Affects versions before 3.11.3. CWE-668. | 3.11.3 | [GHSA](https://github.com/advisories/GHSA-248r-7h7q-cr24) (published 2026-05-14) |
| GHSA-2cm2-m3w5-gp2f | Moderate | vm2 has access to `VM2_INTERNAL_STATE_DO_NOT_USE_OR_PROGRAM_WILL_FAIL`. Affects versions before 3.11.2. CWE-693. | 3.11.2 | [GHSA](https://github.com/advisories/GHSA-2cm2-m3w5-gp2f) (published 2026-05-08) |
| CVE-2026-44009 / GHSA-9vg3-4rfj-wgcm | Critical | vm2 has Sandbox Breakout Through Null Proto Exception. Affects versions before 3.11.2. CWE-653, CWE-668. | 3.11.2 | [GHSA](https://github.com/advisories/GHSA-9vg3-4rfj-wgcm) (published 2026-05-08) |
| CVE-2026-44008 / GHSA-9qj6-qjgg-37qq | Critical | vm2 has sandbox breakout via `neutralizeArraySpeciesBatch`. Affects versions before 3.11.2. CWE-1100, CWE-668. | 3.11.2 | [GHSA](https://github.com/advisories/GHSA-9qj6-qjgg-37qq) (published 2026-05-08) |
| CVE-2026-44001 / GHSA-hw58-p9xv-2mjh | High | vm2 has a Sandbox Escape via Promise Constructor Unhandled Rejection (Process Crash DoS). Affects versions before 3.11.0. CWE-248. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-hw58-p9xv-2mjh) (published 2026-05-07) |
| CVE-2026-44000 / GHSA-mpf8-4hx2-7cjg | Moderate | vm2 Host Promise Resolution Preserves Object Identity Across Sandbox Boundary. Affects versions before 3.11.0. CWE-668, CWE-693. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-mpf8-4hx2-7cjg) (published 2026-05-07) |
| CVE-2026-44005 / GHSA-vwrp-x96c-mhwq | Critical | vm2: Mutable Proxies for Host Intrinsic Prototypes Allows Sandbox Escape. Affects 3.9.6 before 3.11.0. CWE-1321, CWE-94. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-vwrp-x96c-mhwq) (published 2026-05-07) |
| CVE-2026-44004 / GHSA-6785-pvv7-mvg7 | High | vm2 Sandbox Access to Host Buffer.alloc Allows timeout Bypass Resulting in Memory Exhaustion. Affects versions before 3.11.0. CWE-770. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-6785-pvv7-mvg7) (published 2026-05-07) |
| CVE-2026-44003 / GHSA-wp5r-2gw5-m7q7 | Moderate | vm2's Transformer Fast-Path Bypass Exposes Internal State Variable. Affects versions before 3.11.0. CWE-693. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-wp5r-2gw5-m7q7) (published 2026-05-07) |
| CVE-2026-44007 / GHSA-8hg8-63c5-gwmx | Critical | vm2 NodeVM `nesting: true` bypasses `require: false` allowing sandbox escape and arbitrary OS command execution. Affects versions before 3.11.1. CWE-1100, CWE-284, CWE-693. | 3.11.1 | [GHSA](https://github.com/advisories/GHSA-8hg8-63c5-gwmx) (published 2026-05-07) |
| CVE-2026-44006 / GHSA-qcp4-v2jj-fjx8 | Critical | vm2 has a Sandbox Escape Vulnerability. Affects versions before 3.11.0. CWE-94. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-qcp4-v2jj-fjx8) (published 2026-05-07) |
| CVE-2026-44002 / GHSA-v27g-jcqj-v8rw | Moderate | vm2 is Vulnerable to Host File Path Disclosure via Stack Trace Information Leak. Affects versions before 3.11.0. CWE-209. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-v27g-jcqj-v8rw) (published 2026-05-07) |
| CVE-2026-43999 / GHSA-947f-4v7f-x2v8 | Critical | vm2 has a NodeVM builtin allowlist bypass via `module` builtin's `Module._load` that allows sandbox escape. Affects 3.10.5 before 3.11.0. CWE-863. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-947f-4v7f-x2v8) (published 2026-05-07) |
| CVE-2026-43997 / GHSA-47x8-96vw-5wg6 | Critical | vm2 Access to Host Object Enables Sandbox Escape. Affects versions before 3.11.0. CWE-94. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-47x8-96vw-5wg6) (published 2026-05-07) |
| CVE-2026-43998 / GHSA-cp6g-6699-wx9c | High | vm2 has a NodeVM require.root bypass via symlink traversal that allows sandbox escape. Affects 3.10.5 before 3.11.0. CWE-59. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-cp6g-6699-wx9c) (published 2026-05-07) |
| CVE-2026-26956 / GHSA-ffh4-j6h5-pg66 | Critical | VM2 Has a WASM Sandbox Escape. Affects versions before 3.10.5. CWE-693, CWE-94. | 3.10.5 | [GHSA](https://github.com/advisories/GHSA-ffh4-j6h5-pg66) (published 2026-05-05) |
| CVE-2026-24120 / GHSA-qvjj-29qf-hp7p | Critical | VM2 Has Sandbox Breakout Through Promise Species. Affects versions before 3.10.5. CWE-693, CWE-94. | 3.10.5 | [GHSA](https://github.com/advisories/GHSA-qvjj-29qf-hp7p) (published 2026-05-05) |
| CVE-2026-26332 / GHSA-55hx-c926-fr95 | Critical | VM2 Has a Sandbox Escape Issue via SuppressedError. Affects versions before 3.11.0. CWE-653, CWE-693, CWE-94. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-55hx-c926-fr95) (published 2026-05-05) |
| CVE-2026-24781 / GHSA-v37h-5mfm-c47c | Critical | VM2 Has Sandbox Breakout Through Inspect Function. Affects versions before 3.11.0. CWE-653, CWE-693, CWE-94. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-v37h-5mfm-c47c) (published 2026-05-05) |
| CVE-2026-24118 / GHSA-grj5-jjm8-h35p | Critical | VM2 Sandbox Breakout Through __lookupGetter__. Affects versions before 3.11.0. CWE-693, CWE-749, CWE-94. | 3.11.0 | [GHSA](https://github.com/advisories/GHSA-grj5-jjm8-h35p) (published 2026-05-04) |
| CVE-2026-22709 / GHSA-99p7-6v5w-7xg8 | Critical | vm2 has a Sandbox Escape. Affects versions before 3.10.2. CWE-693, CWE-913, CWE-94. | 3.10.2 | [GHSA](https://github.com/advisories/GHSA-99p7-6v5w-7xg8) (published 2026-01-26) |
| CVE-2023-37466 / GHSA-cchq-frgv-rjh5 | Critical | vm2 Sandbox Escape vulnerability. Affects versions before 3.10.0. CWE-94. | 3.10.0 | [GHSA](https://github.com/advisories/GHSA-cchq-frgv-rjh5) (published 2023-07-13) |
| CVE-2023-37903 / GHSA-g644-9gfx-q4q4 | Critical | vm2 Sandbox Escape vulnerability. Affects versions through 3.9.19. CWE-78. | none listed (last affected 3.9.19) | [GHSA](https://github.com/advisories/GHSA-g644-9gfx-q4q4) (published 2023-07-13) |
| CVE-2023-32313 / GHSA-p5gc-c584-jj6v | Moderate | vm2 vulnerable to Inspect Manipulation. Affects versions before 3.9.18. CWE-74. | 3.9.18 | [GHSA](https://github.com/advisories/GHSA-p5gc-c584-jj6v) (published 2023-05-17) |
| CVE-2023-32314 / GHSA-whpj-8f3w-67p5 | Critical | vm2 Sandbox Escape vulnerability. Affects versions before 3.9.18. CWE-74. | 3.9.18 | [GHSA](https://github.com/advisories/GHSA-whpj-8f3w-67p5) (published 2023-05-15) |
| CVE-2023-30547 / GHSA-ch3r-j5x3-6q2m | Critical | vm2 Sandbox Escape vulnerability. Affects versions before 3.9.17. CWE-74. | 3.9.17 | [GHSA](https://github.com/advisories/GHSA-ch3r-j5x3-6q2m) (published 2023-04-20) |
| CVE-2023-29199 / GHSA-xj72-wvfv-8985 | Critical | vm2 Sandbox Escape vulnerability. Affects versions before 3.9.16. CWE-913. | 3.9.16 | [GHSA](https://github.com/advisories/GHSA-xj72-wvfv-8985) (published 2023-04-12) |
| CVE-2023-29017 / GHSA-7jxr-cg7f-gpgv | Critical | vm2 vulnerable to sandbox escape. Affects versions before 3.9.15. CWE-913. | 3.9.15 | [GHSA](https://github.com/advisories/GHSA-7jxr-cg7f-gpgv) (published 2023-04-07) |
| CVE-2022-25893 / GHSA-4w2j-2rg4-5mjw | Critical | vm2 vulnerable to Arbitrary Code Execution. Affects versions before 3.9.10. CWE-94. | 3.9.10 | [GHSA](https://github.com/advisories/GHSA-4w2j-2rg4-5mjw) (published 2022-12-21) |
| CVE-2022-36067 / GHSA-mrgp-mrhc-5jrq | Critical | vm2 vulnerable to Sandbox Escape resulting in Remote Code Execution on host. Affects versions before 3.9.11. CWE-913. | 3.9.11 | [GHSA](https://github.com/advisories/GHSA-mrgp-mrhc-5jrq) (published 2022-09-28) |
| CVE-2019-10761 / GHSA-wf5x-cr3r-xr77 | High | vm2 before 3.6.11 vulnerable to sandbox escape. Affects versions before 3.6.11. CWE-674. | 3.6.11 | [GHSA](https://github.com/advisories/GHSA-wf5x-cr3r-xr77) (published 2022-07-14) |
| CVE-2021-23555 / GHSA-6pw2-5hjv-9pf7 | Critical | Sandbox bypass in vm2. Affects versions before 3.9.6. CWE-1321. | 3.9.6 | [GHSA](https://github.com/advisories/GHSA-6pw2-5hjv-9pf7) (published 2022-02-12) |
| CVE-2021-23449 / GHSA-rjf2-j2r6-q8gr | Critical | Prototype Pollution in vm2. Affects versions before 3.9.4. CWE-1321, CWE-915. | 3.9.4 | [GHSA](https://github.com/advisories/GHSA-rjf2-j2r6-q8gr) (published 2021-10-19) |

## Security Posture Notes

- vm2 runs untrusted JavaScript inside Node.js by proxying host objects across a `vm` context boundary. Nearly every record is a break in that bridge: 53 of 80 are rated Critical, and most Critical records give sandboxed code host code execution. Treat vm2 as a defense-in-depth layer, not an isolation boundary for hostile code.
- **Maintenance history.** The maintainers announced the end of maintenance in 2023; npm still marks 3.9.17 to 3.9.19 deprecated with "The library contains critical security issues and should not be used for production! The maintenance of the project has been discontinued. Consider migrating your code to isolated-vm." Releases resumed with 3.10.0 (2025-10-24), and the current SECURITY.md lists 3.x as "Actively maintained". 21 releases shipped from 3.10.0 to 3.12.2 (2026-09-08), most of them security fixes.
- **2026 volume.** 68 of the 80 records were published in 2026 (2026-01-26 to 2026-12-22), in batches tied to releases 3.10.2, 3.10.5, 3.11.0 to 3.11.8, 3.12.1 and 3.12.2. Several are fixes of earlier fixes (for example CVE-2026-92937 bypasses the GHSA-m283-3h24-438v fix, CVE-2026-47137 bypasses the CVE-2023-37903 patch, and CVE-2026-92933 bypasses GHSA-v27g-jcqj-v8rw redaction).
- **NodeVM configuration matters.** Many High and Critical records need `NodeVM` with `require`, `builtin`, `nesting` or `require.external` options (for example `builtin: ['*']`, `nesting: true`, or `require.external` without `require.root`). Others, such as Promise species, `Error.cause` and host-prototype mutation escapes, work in the default `VM`.
- **Minimum safe version: 3.12.2**, which is npm `latest` (2026-12-28) and clears all 79 records that list a fix. CVE-2023-37903 / GHSA-g644-9gfx-q4q4 still lists no patched version (last affected 3.9.19); GitHub's record was not updated when releases resumed.
- GitHub published 32 duplicate records on 2026-09-17 to 2026-09-27 and withdrew them between 2026-10-01 and 2026-12-22, two on 2026-12-22 when CVE-2026-93603 and CVE-2026-93606 were published. They are excluded here.
- No vm2 CVE is on CISA KEV (catalog 2026.12.23).

## Dependencies of Note

- The 3.12.2 manifest depends only on `acorn` ^8.15.0 and `acorn-walk` ^8.3.4; neither has a KB page or a flagged advisory here. Most risk comes from the Node.js `vm` module and V8 behavior it relies on (one record, CVE-2026-92944, is specific to Node.js 26).

## Open Questions

- Does upstream plan to update GHSA-g644-9gfx-q4q4 (CVE-2023-37903) with a fixed version now that 3.10.0+ exists?
- Current weekly downloads (blocked this pass).
- Which widely used parents still pin vm2 below 3.12.2?

## Related Pages

- [[homebrew/node]] (vm2 depends on Node.js `vm` and V8 behavior)
- [[npm/index]]

---
*Last updated: 2026-12-28 | Sources: 4 (GitHub Advisory Database sparse clone 2026-12-28, patriksimek/vm2 SECURITY.md and repository advisories linked from those records, CISA KEV catalog 2026.12.23, npm registry metadata for vm2)*
