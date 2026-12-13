# vite (npm)

**Registry:** npm
**Weekly Downloads:** ~110,057,895 (2026-04-16 to 2026-04-22; not refreshed 2026-12-13, api.npmjs.org blocked)
**Repository:** https://github.com/vitejs/vite
**Security Contact:** GitHub Security Advisories / repository security policy page
**Disclosure Policy:** https://github.com/vitejs/vite/security/policy
**Current Status:** advisory-mapped · **CISA KEV:** CVE-2026-140097 (added 2026-12-11, due 2026-12-14)

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-13 | nightly advisory review | KEV-driven update: CVE-2026-140097 plus every GitHub-reviewed advisory naming npm `vite` published 2026-04-24 to 2026-12-13 | public-source curation (CISA KEV catalog 2026.12.11, CVEProject/cvelistV5 record with CISA ADP container, github/advisory-database clone current to 2026-12-13 03:35 UTC, npm registry metadata, upstream CHANGELOG at tags v8.2.5 / v8.2.6) | Added 12 advisories (1 Critical on CISA KEV, 2 High, 8 Moderate, 1 Low); the page now maps 31. CVE-2026-140097 is a dev-server code-injection flaw leading to remote code execution, fixed 2026-11-09 and added to KEV 2026-12-11 | [raw/advisory-review-20261213-0459/notes.md](../../raw/advisory-review-20261213-0459/notes.md) |
| 2026-04-23 | OpenClaw recurring review | package advisory mapping | public-source curation (OSV.dev package query, GitHub Advisory Database / public GHSA pages, public CVE records, upstream GitHub security policy page, upstream release notes, npm registry metadata, npm downloads API) | Added a new advisory-mapped baseline page for `vite` covering a dense public dev-server advisory history. The strongest recurring theme is repeated `server.fs` / file-serving boundary bypasses, with smaller but still important clusters around dev-server cross-origin exposure and XSS in Vite-controlled HTML / injected bundle code. | [oss-security-kb](https://github.com/travis-burmaster/oss-security-kb) |
| *No public proactive full-source audit on record yet.* | — | — | — | — | — |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 | **Critical** (CVSS 4.0 9.1, AV:N/AT:P/PR:N/UI:N); **CISA KEV** | A network-exposed dev server embeds request-derived module identifiers from the `__vite-browser-external:<suffix>` and `__vite-optional-peer-dep:<suffix>` virtual modules into generated JavaScript without escaping. An unauthenticated remote attacker can inject an import that adds an outside file to the `server.fs` allow list and reach server-side evaluation through `new Worker` or `import.meta.glob`, giving local file disclosure and arbitrary code execution in the dev-server process. Affects 4.0.0 to <6.4.6, 7.0.0 to <7.3.8, 8.0.0 to <8.1.7, 8.2.0 to <8.2.5, 8.3.0 to <8.3.7, and vite-plus <1.5.1. CVE published 2026-11-30. CISA added it to KEV on 2026-12-11 (due 2026-12-14); CISA's SSVC entry says Exploitation: active, Automatable: yes, Technical Impact: total. The repository advisory had not reached the GitHub Advisory Database as of 2026-12-13 03:35 UTC. | 6.4.6, 7.3.8, 8.1.7, 8.2.5 (never published to npm; use 8.2.6), 8.3.7 (all released 2026-11-09) | [GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7), [CVE record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/140xxx/CVE-2026-140097.json), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-140097) |
| CVE-2026-140098 / GHSA-qppr-rxr4-jjq2 | Moderate (CVSS 4.0, VC:L/SC:H) | Beta only: in 8.4.0-beta.1, two unauthenticated GET requests using `?worker` can make a network-exposed dev server return files outside `server.fs.allow` that `server.fs.deny` does not match. Published 2026-12-01. | 8.4.0-beta.2 | [GHSA-qppr-rxr4-jjq2](https://github.com/advisories/GHSA-qppr-rxr4-jjq2) |
| CVE-2026-118662 / GHSA-8g5g-mxqh-grgj | Moderate (CVSS 4.0, VC:L/SC:H) | Regression in 6.4.4 only: `server.fs.deny` bypass with queries, the same flaw as CVE-2026-39364, returns denied files (for example `.env`, `*.crt`) from a network-exposed dev server. Published 2026-10-29. | 6.4.5 | [GHSA-8g5g-mxqh-grgj](https://github.com/advisories/GHSA-8g5g-mxqh-grgj) |
| CVE-2026-112942 / GHSA-587h-7wmj-h5pm | High (CVSS 4.0, VC:H/VI:H/VA:H, UI:A) | Bundled `launch-editor` (open-in-editor middleware): on Windows a path ending in `\..:line:column` bypasses the `fs.existsSync()` check, so an attacker no longer needs to plant a file; combined with CVE-2026-112943 this can lead to OS command injection. Windows only. Published 2026-10-20. | 6.4.4, 7.3.7, 8.1.6, 8.2.4, 8.3.3 | [GHSA-587h-7wmj-h5pm](https://github.com/advisories/GHSA-587h-7wmj-h5pm) |
| CVE-2026-112943 / GHSA-698v-4r3x-3vcv | Moderate (CVSS 4.0, VC:L/VI:L/VA:L) | Bundled `launch-editor` did not escape `%` when passing arguments to `cmd.exe` on Windows, so a malicious environment-variable value or NTFS alternate data stream could be executed. Windows only. Published 2026-10-20. | 6.4.4, 7.3.7, 8.1.6, 8.2.4, 8.3.3 | [GHSA-698v-4r3x-3vcv](https://github.com/advisories/GHSA-698v-4r3x-3vcv) |
| CVE-2026-112944 / GHSA-r825-w8mm-5pxw | Moderate (CVSS 4.0, VC:L/VI:L/VA:L) | Bundled `launch-editor` passed paths starting with `+` or `-` to editors unsanitized, so Vim, MacVim, Emacs and some Notepad++ setups could treat them as CLI flags (file overwrite or command execution). Published 2026-10-20. | 6.4.4, 7.3.7, 8.1.6, 8.2.4, 8.3.3 | [GHSA-r825-w8mm-5pxw](https://github.com/advisories/GHSA-r825-w8mm-5pxw) |
| CVE-2026-112946 / GHSA-rq7h-c2jc-7f22 | Moderate (CVSS 4.0, VC:L) | On non-Windows hosts, files outside `server.fs.allow` could be served when a project imports a root-relative path that is also an absolute host path (for example `<root>/etc/hosts` returning `/etc/hosts`). Needs a network-exposed dev server. Published 2026-10-21. | 6.4.4, 7.3.7, 8.1.6, 8.2.4, 8.3.3 | [GHSA-rq7h-c2jc-7f22](https://github.com/advisories/GHSA-rq7h-c2jc-7f22) |
| CVE-2026-112947 / GHSA-vfpm-58rq-9qcg | Moderate (CVSS 4.0, VC:L) | `?vite-wasm-instance` skipped `server.fs` checks; the WebAssembly parse error under Node.js or Deno leaked the first 4 bytes of any readable file. 8.2.x and 8.3.x only. Published 2026-10-21. | 8.2.4, 8.3.3 | [GHSA-vfpm-58rq-9qcg](https://github.com/advisories/GHSA-vfpm-58rq-9qcg) |
| CVE-2026-112945 / GHSA-9jrq-w75r-8gcw | Low (CVSS 4.0, VC:L/VI:L, UI:A) | A malicious site could load scripts into a dev-server page when the app passes the unchanged request URL to `server.transformIndexHtml` (middleware mode or `appType: 'custom'`) and the page has an inline module script. Published 2026-10-21. | 6.4.4, 7.3.7, 8.1.6, 8.2.4, 8.3.3 | [GHSA-9jrq-w75r-8gcw](https://github.com/advisories/GHSA-9jrq-w75r-8gcw) |
| CVE-2026-53571 / GHSA-fx2h-pf6j-xcff | Moderate (CVSS 4.0, VC:L/SC:H) | `server.fs.deny` bypass on Windows through NTFS alternate paths and 8.3 short names; needs a network-exposed dev server. Published 2026-06-15. | 6.4.3, 7.3.5, 8.0.16 | [GHSA-fx2h-pf6j-xcff](https://github.com/advisories/GHSA-fx2h-pf6j-xcff) |
| CVE-2026-53632 / GHSA-v6wh-96g9-6wx3 | Moderate (CVSS 4.0, AC:H, UI:A) | Bundled `launch-editor` opened Windows UNC paths, so a site sending requests to the open-in-editor middleware could leak the developer's NTLMv2 hash to an attacker SMB server. Windows only. Published 2026-06-15. | 6.4.3, 7.3.5, 8.0.16 | [GHSA-v6wh-96g9-6wx3](https://github.com/advisories/GHSA-v6wh-96g9-6wx3) |
| CVE-2024-52011 / GHSA-c27g-q93r-2cwf | High (CVSS 4.0, VC:H/VI:H/VA:H, UI:A) | `launch-editor` command injection on Windows through a crafted filename (fixed upstream in launch-editor 2.9.0); GitHub added the `vite` mapping on 2026-06-03. | 5.4.9 | [GHSA-c27g-q93r-2cwf](https://github.com/advisories/GHSA-c27g-q93r-2cwf) |
| CVE-2026-39363 / GHSA-p9ff-h696-f583 | High | The Vite dev-server WebSocket exposed `fetchModule` without enforcing the normal `server.fs` boundary, allowing arbitrary file reads via `file://...` combined with `?raw` / `?inline` when the dev server was network-accessible. | 6.4.2, 7.3.2, 8.0.5 | https://github.com/advisories/GHSA-p9ff-h696-f583 |
| CVE-2026-39364 / GHSA-v2wj-q39q-566r | High | Another 2026 `server.fs.deny` bypass let attackers reach restricted files through crafted query handling on affected 7.x and 8.x releases. | 7.3.2, 8.0.5 | https://github.com/advisories/GHSA-v2wj-q39q-566r |
| CVE-2026-39365 / GHSA-4w7w-66w2-5vf9 | Moderate | Optimized-dependency `.map` handling in the dev server allowed path traversal to source-map files outside the intended project boundary. | 6.4.2, 7.3.2, 8.0.5 | https://github.com/advisories/GHSA-4w7w-66w2-5vf9 |
| CVE-2025-24010 / GHSA-vg6x-rcgg-rjx6 | Moderate | Default dev-server CORS behavior plus missing Origin / Host validation let malicious sites read dev-server responses and abuse WebSocket connections; the advisory explicitly says this could matter even for local-only development setups. | 4.5.6, 5.4.12, 6.0.9 | https://github.com/advisories/GHSA-vg6x-rcgg-rjx6 |
| CVE-2025-32395 / GHSA-356w-63v5-8wf4 | Moderate | An invalid `request-target` could bypass `server.fs.deny` protections on multiple maintained release lines. | 4.5.13, 5.4.18, 6.0.15, 6.1.5, 6.2.6 | https://github.com/advisories/GHSA-356w-63v5-8wf4 |
| CVE-2025-31125 / GHSA-4r4m-qw57-chr8 | Moderate | `server.fs.deny` could be bypassed for `inline` and `raw` handling through crafted `?import` query usage. | 4.5.11, 5.4.16, 6.0.13, 6.1.3, 6.2.4 | https://github.com/advisories/GHSA-4r4m-qw57-chr8 |
| CVE-2025-30208 / GHSA-x574-m823-4x7w | Moderate | Another 2025 `server.fs.deny` bypass allowed restricted file access through `?raw??` query parsing. | 4.5.10, 5.4.15, 6.0.12, 6.1.2, 6.2.3 | https://github.com/advisories/GHSA-x574-m823-4x7w |
| CVE-2025-31486 / GHSA-xcj6-pq6g-qj4x | Moderate | `server.fs.deny` could also be bypassed with crafted `.svg` or relative-path inputs on multiple maintained branches. | 4.5.12, 5.4.17, 6.0.14, 6.1.4, 6.2.5 | https://github.com/advisories/GHSA-xcj6-pq6g-qj4x |
| CVE-2025-46565 / GHSA-859w-5945-r5v3 | Moderate | A `/.` path trick bypassed `server.fs.deny` for files under the project root. | 4.5.14, 5.4.19, 6.1.6, 6.2.7, 6.3.4 | https://github.com/advisories/GHSA-859w-5945-r5v3 |
| CVE-2025-62522 / GHSA-93m4-6634-74q7 | Moderate | On Windows, backslash handling could bypass `server.fs.deny` protections. | 5.4.21, 6.4.1, 7.0.8, 7.1.11 | https://github.com/advisories/GHSA-93m4-6634-74q7 |
| CVE-2025-58751 / GHSA-g4jq-h2w9-997c | Low | Middleware file-serving could return files whose names shared a prefix with files inside the public directory. | 5.4.20, 6.3.6, 7.0.7, 7.1.5 | https://github.com/advisories/GHSA-g4jq-h2w9-997c |
| CVE-2025-58752 / GHSA-jqfw-vq24-v9c3 | Low | `server.fs` settings were not applied to HTML files on affected versions. | 5.4.20, 6.3.6, 7.0.7, 7.1.5 | https://github.com/advisories/GHSA-jqfw-vq24-v9c3 |
| CVE-2024-45812 / GHSA-64vr-g452-qvp3 | Moderate | A DOM-clobbering gadget in Vite-injected bundled scripts could lead to XSS in production bundles that used the affected injected code path. | 3.2.11, 4.5.4, 5.1.8, 5.2.14, 5.3.6, 5.4.6 | https://github.com/advisories/GHSA-64vr-g452-qvp3 |
| CVE-2024-45811 / GHSA-9cwx-2883-4wfx | Moderate | `server.fs.deny` could be bypassed with `?import&raw` handling. | 3.2.11, 4.5.4, 5.1.8, 5.2.14, 5.3.6, 5.4.6 | https://github.com/advisories/GHSA-9cwx-2883-4wfx |
| CVE-2024-31207 / GHSA-8jhw-289h-jh2g | Moderate | `server.fs.deny` did not correctly deny patterns with directories, creating another dev-server file-boundary bypass. | 2.9.18, 3.2.10, 4.5.3, 5.0.13, 5.1.7, 5.2.6 | https://github.com/advisories/GHSA-8jhw-289h-jh2g |
| CVE-2024-23331 / GHSA-c24v-8rfc-w8vw | High | On case-insensitive filesystems, dev-server `server.fs.deny` protections could be bypassed. | 2.9.17, 3.2.8, 4.5.2, 5.0.12 | https://github.com/advisories/GHSA-c24v-8rfc-w8vw |
| CVE-2023-49293 / GHSA-92r3-m2mg-pj97 | Moderate | `server.transformIndexHtml` could be abused for XSS through a crafted URL payload on affected 4.x and 5.x releases. | 4.4.12, 4.5.1, 5.0.5 | https://github.com/advisories/GHSA-92r3-m2mg-pj97 |
| CVE-2023-34092 / GHSA-353f-5xf4-qw67 | High | A double-forward-slash path trick bypassed `server.fs.deny`, starting the now-visible public pattern of repeated file-boundary bypasses in Vite's dev server. | 2.9.16, 3.2.7, 4.0.5, 4.1.5, 4.2.3, 4.3.9 | https://github.com/advisories/GHSA-353f-5xf4-qw67 |
| CVE-2022-35204 / GHSA-mv48-hcvh-8jj8 | High | Older Vite versions were vulnerable to directory traversal through a crafted URL to the dev server. | 2.9.13, 3.0.0-beta.4 | https://github.com/advisories/GHSA-mv48-hcvh-8jj8 |

## Security Posture Notes

- **Known exploited (2026-12-11).** CVE-2026-140097 is the first Vite advisory on CISA KEV. CISA lists it with BOD 26-04 forensic triage required and a 2026-12-14 due date. Exposure requires a dev server reachable over the network (`--host`, `server.host`, container port publishing, cloud IDEs, tunnels). The fix shipped on 2026-11-09, three weeks before the CVE was published, and the upstream CHANGELOG for those releases lists only a Rolldown update, so a changelog scan would not have flagged it.
- **8.2.5 is not on npm.** The CVE record names 8.2.5 as the 8.2.x fix, but the npm registry has no 8.2.5; 8.2.6 was published the same day (2026-11-09) and is the installable 8.2.x fix.
- `vite` has a **large, clearly real package-level advisory history**. The page maps 31 records spanning 2022 through 2026 (12 added 2026-12-13).
- The dominant recurring theme is **dev-server file-boundary enforcement**. Most public advisories gathered here are variants of arbitrary file read, path traversal, or `server.fs.deny` / file-serving bypass behavior rather than classic production-runtime bugs.
- A second clear theme is **dev-server trust boundaries**. `GHSA-vg6x-rcgg-rjx6` shows that permissive CORS plus missing Origin / Host validation could expose dev-server responses and HMR-related behavior to malicious sites, including in some local-development scenarios.
- Vite also has a smaller but important **XSS lineage** in Vite-controlled output paths: `GHSA-92r3-m2mg-pj97` affected `server.transformIndexHtml`, while `GHSA-64vr-g452-qvp3` affected Vite-injected bundled scripts via DOM clobbering.
- The upstream repository security policy is unusually explicit about threat modeling. It says inbound network requests to the dev and preview servers must be treated as hostile, explicitly treats plugins/config/project files as trusted, and notes that some availability-only issues fall outside the vulnerability bar even if they are still fixed.
- Release tags `v4.5.6`, `v5.4.12`, and `v6.0.9` explicitly say they contain **breaking changes due to security fixes** for `GHSA-vg6x-rcgg-rjx6`, which is a useful public signal that upstream was willing to change defaults or compatibility for dev-server hardening.
- **Bundled `launch-editor` is now a recurring source.** Five advisories (CVE-2024-52011, CVE-2026-53632, CVE-2026-112942, -112943, -112944) come from the open-in-editor middleware Vite ships, mostly Windows command injection or NTLM hash leakage reachable from a malicious web page while the dev server runs.
- Vite keeps backporting security fixes to 6.4.x, 7.3.x and each 8.x minor line (fix trains 2026-04-06, 2026-06-15, 2026-10-06 and 2026-11-09).
- npm metadata on 2026-12-13: `latest` 8.4.2 (2026-12-08), `previous` 6.4.6, `beta` 8.4.0-beta.2.

## Recommendations for Developers

1. **Upgrade now because of CISA KEV CVE-2026-140097.** Minimum safe versions: 6.4.6, 7.3.8, 8.1.7, 8.2.6, 8.3.7, or 8.4.0 and later (8.4.2 is `latest`); vite-plus 1.5.1 or later. These also clear every other advisory on this page except the 8.4.0-beta.1-only CVE-2026-140098 (avoid that beta). Versions below 4.0.0 are outside CVE-2026-140097's range but carry older unfixed advisories.
2. **If a dev server was reachable from an untrusted network before upgrading, treat the host as possibly compromised**: CISA reports active exploitation and the flaw gives code execution as the developer's user. Rotate credentials readable from that account (for example `.env` files, cloud and npm tokens).
3. **Do not assume the dev server is harmless because it is "just development."** Vite's public record shows repeated confidentiality-boundary failures that matter in shared workstations, containers, remote dev environments, CI, port-forwarded setups, and accidentally exposed local services.
4. **Review any custom use of `server.fs`, `server.host`, reverse proxies, and HMR/WebSocket exposure** during upgrades, especially around the security-driven release lines that introduced behavioral changes.
5. **Be careful with Vite-controlled HTML and injected script paths** if you generate pages from untrusted data; public XSS records exist even though the package's dominant theme is file access.
6. **Treat plugins and proxy targets as separate trust boundaries**, because the upstream policy explicitly considers them trusted-by-developer inputs rather than Vite-core vulnerabilities.

## Dependencies of Note

- Vite is both a **build tool and a network-facing dev server**, so its risk profile is different from parser-only or utility-only npm packages in this KB.
- The public advisory set gathered here is mostly about Vite core request handling and file serving, not a single transitive dependency chain.
- Vite bundles `launch-editor` for its open-in-editor middleware; five of the advisories mapped here originate there and are fixed by upgrading Vite, not by a separate install.
- `vite-plus` (the Vite+ toolchain) embeds Vite and is named in CVE-2026-140097 and several 2026 GHSA records; fixed for the KEV flaw in 1.5.1 (latest 1.10.0).
- Downstream projects that expose Vite over a LAN, reverse proxy, container port, cloud IDE, or shared dev platform deserve extra attention because that repeatedly appears in advisory preconditions.

## Open Questions

- Which campaign or actor is exploiting CVE-2026-140097? CISA's KEV entry gives no detail, and the vendor advisory page (github.com HTML) was not reachable from this environment.
- When will GHSA-p4f5-76q4-ffq7 reach the GitHub Advisory Database, and will its affected range include the 8.4.0 betas?
- Has anyone published a dedicated full-source security review of modern Vite dev-server surfaces beyond the individual advisory disclosures?
- Which hosted development environments or starter templates still pin Vite below the 2026 fix train on active branches?
- Should the KB eventually build a comparison cluster for development-server trust boundaries across `vite`, `webpack-dev-server`, and `esbuild`?

## Related Pages

- [[npm/esbuild]]
- [[npm/webpack-dev-server]]
- [[npm/index]]

---
*Last updated: 2026-12-13 | Sources: 26 from 2026-04-23 plus 16 from 2026-12-13 (CISA KEV catalog 2026.12.11, CVE-2026-140097 cvelistV5 record with CISA ADP, 12 GHSA records from the github/advisory-database clone, npm registry metadata for vite and vite-plus, upstream CHANGELOG at v8.2.5 / v8.2.6). Earlier sources: OSV.dev package query for npm/vite, 19 OSV / GHSA vulnerability records, public CVE records, upstream GitHub security policy page, upstream release notes for v4.5.6, v5.4.12, v6.0.9, v6.4.2, v7.3.2, and v8.0.5, npm registry metadata, npm downloads API, plus a successful local proxy drafting pass used only as a synthesis aid)*
