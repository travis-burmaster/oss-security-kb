# git (Linux)

**Registry:** distro (upstream: git-scm.com)
**Weekly Downloads:** N/A — pre-installed on virtually all Linux distributions
**Repository:** https://github.com/git/git
**Security Contact:** security@git-scm.com
**Disclosure Policy:** https://github.com/git/git/blob/master/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-11-29 | OSS Security KB | git/git `Documentation/RelNotes` maintenance releases 2.39.4 through 2.56.1, CVEProject/cvelistV5 records, github/advisory-database, CISA KEV catalog 2026.11.27 | automated (advisory mapping, not an audit) | 18 CVEs added for 2024-05 to 2026-11 (8 High, 3 Medium, 7 Low by CNA score) plus CVE-2023-25652; 1 CISA KEV (CVE-2025-48384) | [2.50.2 release notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc) |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-111760 / GHSA-vp2w-7xxj-jvxr | High (CVSS 3.1 8.0) | `git clone --recurse-submodules` from an attacker-hosted repository can be made to overwrite a submodule gitfile with a symlink to a directory holding attacker config or hooks, giving code execution. The CNA record notes the repository must be hosted by the attacker rather than on a normal forge | ≥ 2.50.2 / 2.51.3 / 2.52.1 / 2.53.1 / 2.54.1 / 2.55.1 / 2.56.1 (records published 2026-11-10 to 2026-11-16); no fix for 2.49.x or older | [GHSA-vp2w-7xxj-jvxr](https://github.com/git/git/security/advisories/GHSA-vp2w-7xxj-jvxr), [CVE-2026-111760 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/111xxx/CVE-2026-111760.json), [2.50.2 notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc) |
| CVE-2026-105437 / GHSA-m7r7-8v36-j77r | High (CVSS 3.1 7.5, GitLab CNA) | Heap overflow in the xdiff three-way merge: the merged-output size is a 32-bit signed integer, and a committed `.gitattributes` with a huge `conflict-marker-size` plus many conflicts wraps it. Any textual three-way merge triggers it (`git merge`, `rebase`, `cherry-pick`, `merge-tree`); forges that run `git merge-tree` server-side with tree attributes are the likely target. The CNA record lists all versions before 2.49.1 as affected with no 2.49.x fix | ≥ 2.50.2 / 2.51.3 / 2.52.1 / 2.53.1 / 2.54.1 / 2.55.1 / 2.56.1 (records published 2026-11-10 to 2026-11-16); no fix for 2.49.x or older | [GHSA-m7r7-8v36-j77r](https://github.com/advisories/GHSA-m7r7-8v36-j77r), [CVE-2026-105437 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/105xxx/CVE-2026-105437.json), [gitlab-org/git#814](https://gitlab.com/gitlab-org/git/-/work_items/814) |
| CVE-2026-114466 / GHSA-pppp-mqpq-44j6 | Medium (CVSS 3.1 4.4) | `git fast-import` options `rewrite-submodules-to`, `rewrite-submodules-from` and `export-pack-edges` can read or write arbitrary paths; they are now disallowed by default, like `export-marks` after CVE-2019-1348 | ≥ 2.50.2 / 2.51.3 / 2.52.1 / 2.53.1 / 2.54.1 / 2.55.1 / 2.56.1 (records published 2026-11-10 to 2026-11-16); no fix for 2.49.x or older | [GHSA-pppp-mqpq-44j6](https://github.com/advisories/GHSA-pppp-mqpq-44j6), [CVE-2026-114466 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/114xxx/CVE-2026-114466.json), [2.50.2 notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc) |
| CVE-2026-114469 / GHSA-g587-3qh4-ghrx | Medium (CVSS 3.1 4.4) | `git apply` size limit (~1 GiB) checked only the encoded size of binary patches, so a binary patch that inflates past the limit crashes Git with an out-of-bounds read | ≥ 2.50.2 / 2.51.3 / 2.52.1 / 2.53.1 / 2.54.1 / 2.55.1 / 2.56.1 (records published 2026-11-10 to 2026-11-16); no fix for 2.49.x or older | [GHSA-g587-3qh4-ghrx](https://github.com/advisories/GHSA-g587-3qh4-ghrx), [CVE-2026-114469 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/114xxx/CVE-2026-114469.json), [2.50.2 notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc) |
| CVE-2026-113408 / GHSA-64xm-x3j2-5g2g | Low (CVSS 3.1 3.3) | A server can advertise an unborn HEAD containing path traversal (`refs/heads/../../../TARGET`); with the files ref backend, ref updates can then write to unintended files | ≥ 2.50.2 / 2.51.3 / 2.52.1 / 2.53.1 / 2.54.1 / 2.55.1 / 2.56.1 (records published 2026-11-10 to 2026-11-16); no fix for 2.49.x or older | [GHSA-64xm-x3j2-5g2g](https://github.com/advisories/GHSA-64xm-x3j2-5g2g), [CVE-2026-113408 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/113xxx/CVE-2026-113408.json), [2.50.2 notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc) |
| CVE-2026-114467 / GHSA-mmcj-rqpx-mw52 | Low (CVSS 3.1 3.3) | Stripping GPG signatures from a commit message handled only two signatures; `git merge` of a tag with more than two signatures corrupts stack memory (DoS, also reachable on forges that merge pushed tags) | ≥ 2.50.2 / 2.51.3 / 2.52.1 / 2.53.1 / 2.54.1 / 2.55.1 / 2.56.1 (records published 2026-11-10 to 2026-11-16); no fix for 2.49.x or older | [GHSA-mmcj-rqpx-mw52](https://github.com/advisories/GHSA-mmcj-rqpx-mw52), [CVE-2026-114467 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/114xxx/CVE-2026-114467.json), [2.50.2 notes](https://github.com/git/git/blob/master/Documentation/RelNotes/2.50.2.adoc) |
| CVE-2025-48384 / GHSA-vwqx-4fm8-6qc9 **CISA KEV** | High (CVSS 3.1 8.1) | Config values with a trailing CR are written unquoted and the CR is lost on read; a submodule path ending in CR is checked out to the wrong location, and with a symlink to the hooks directory a `post-checkout` hook from the submodule runs. Added to CISA KEV 2025-08-25 | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-vwqx-4fm8-6qc9](https://github.com/git/git/security/advisories/GHSA-vwqx-4fm8-6qc9), [CVE-2025-48384 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/48xxx/CVE-2025-48384.json), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-48384) |
| CVE-2025-48385 / GHSA-m98c-vgpc-9655 | High (CVSS 4.0 8.6) | Insufficient validation of server-advertised bundle URIs during clone allows protocol injection and arbitrary file writes | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-m98c-vgpc-9655](https://github.com/git/git/security/advisories/GHSA-m98c-vgpc-9655), [CVE-2025-48385 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/48xxx/CVE-2025-48385.json) |
| CVE-2025-48386 / GHSA-4v56-3xvj-xvfr | Medium (CVSS 3.1 6.3) | Buffer overflow in the `wincred` credential helper (Windows): missing bounds check before `wcsncat()` on a static key buffer | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-4v56-3xvj-xvfr](https://github.com/git/git/security/advisories/GHSA-4v56-3xvj-xvfr), [CVE-2025-48386 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/48xxx/CVE-2025-48386.json) |
| CVE-2025-27614 (gitk GHSA-g4v5-fjv9-mhhc) | High (CVSS 3.1 8.6) | gitk (2.41.0 and later): a crafted repository plus social engineering makes `gitk <filename>` run an attacker-supplied script | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-g4v5-fjv9-mhhc](https://github.com/j6t/gitk/security/advisories/GHSA-g4v5-fjv9-mhhc), [CVE-2025-27614 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/27xxx/CVE-2025-27614.json) |
| CVE-2025-27613 (gitk GHSA-f3cw-xrj3-wr2v) | Low (CVSS 3.1 3.6) | gitk (1.7.0 and later) can create and truncate user-writable files when run in an untrusted clone (per-file encoding option, or "Show origin of this line") | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-f3cw-xrj3-wr2v](https://github.com/j6t/gitk/security/advisories/GHSA-f3cw-xrj3-wr2v), [CVE-2025-27613 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/27xxx/CVE-2025-27613.json) |
| CVE-2025-46334 (git-gui GHSA-7px4-9hg2-fvhx) | High (CVSS 3.1 8.6) | Git GUI on Windows: Tcl searches the current directory for executables, so a repository can ship its own `sh.exe` or textconv program that runs from the Git Bash or Browse Files menu items | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-7px4-9hg2-fvhx](https://github.com/j6t/git-gui/security/advisories/GHSA-7px4-9hg2-fvhx), [CVE-2025-46334 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/46xxx/CVE-2025-46334.json) |
| CVE-2025-46835 (git-gui GHSA-xfx7-68v4-v8fg) | High (CVSS 3.1 8.5) | Git GUI can create and overwrite user-writable files when the user edits a file in a maliciously named directory of an untrusted clone | ≥ 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 (2025-07-08) | [GHSA-xfx7-68v4-v8fg](https://github.com/j6t/git-gui/security/advisories/GHSA-xfx7-68v4-v8fg), [CVE-2025-46835 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/46xxx/CVE-2025-46835.json) |
| CVE-2024-50349 / GHSA-hmg8-h7qf-7cxr | Low (CVSS 4.0 2.1) | Interactive credential prompt prints the decoded host name verbatim, so ANSI escape sequences in a crafted URL can mislead users into entering credentials for the wrong host | ≥ 2.40.4 / 2.41.3 / 2.42.4 / 2.43.6 / 2.44.3 / 2.45.3 / 2.46.3 / 2.47.2 / 2.48.1 (2025-01-14) | [GHSA-hmg8-h7qf-7cxr](https://github.com/git/git/security/advisories/GHSA-hmg8-h7qf-7cxr), [CVE-2024-50349 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2024/50xxx/CVE-2024-50349.json) |
| CVE-2024-52006 / GHSA-r5ph-xg7q-xfrp | Low (CVSS 4.0 2.1) | Credential helper protocol: lone carriage returns are treated as newlines by some helpers (.NET, Node.js), making the CVE-2020-5260 fix incomplete and allowing credential exfiltration | ≥ 2.40.4 / 2.41.3 / 2.42.4 / 2.43.6 / 2.44.3 / 2.45.3 / 2.46.3 / 2.47.2 / 2.48.1 (2025-01-14) | [GHSA-r5ph-xg7q-xfrp](https://github.com/git/git/security/advisories/GHSA-r5ph-xg7q-xfrp), [CVE-2024-52006 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2024/52xxx/CVE-2024-52006.json) |
| CVE-2024-32465 / GHSA-vm9j-46j9-qvq4 | High (CVSS 3.1 7.4) | Protections that make `git clone --no-local` of an untrusted repository safe can be bypassed in circumstances beyond those covered by CVE-2024-32004 (for example, repositories obtained as archives) | ≥ 2.39.4 / 2.40.2 / 2.41.1 / 2.42.2 / 2.43.4 / 2.44.1 / 2.45.1 (2024-05-14) | [GHSA-vm9j-46j9-qvq4](https://github.com/git/git/security/advisories/GHSA-vm9j-46j9-qvq4), [CVE-2024-32465 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2024/32xxx/CVE-2024-32465.json) |
| CVE-2024-32020 / GHSA-5rfh-556j-fhgj | Low (CVSS 3.1 3.9) | Local clones on the same disk may hardlink object files from a source repository owned by another user, who can later rewrite them | ≥ 2.39.4 / 2.40.2 / 2.41.1 / 2.42.2 / 2.43.4 / 2.44.1 / 2.45.1 (2024-05-14) | [GHSA-5rfh-556j-fhgj](https://github.com/git/git/security/advisories/GHSA-5rfh-556j-fhgj), [CVE-2024-32020 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2024/32xxx/CVE-2024-32020.json) |
| CVE-2024-32021 / GHSA-mvxm-9j2h-qjx7 | Low (CVSS 3.1 3.9) | Local clone of a repository containing symlinks may hardlink arbitrary user-readable files into the new repository's `objects/` directory | ≥ 2.39.4 / 2.40.2 / 2.41.1 / 2.42.2 / 2.43.4 / 2.44.1 / 2.45.1 (2024-05-14) | [GHSA-mvxm-9j2h-qjx7](https://github.com/git/git/security/advisories/GHSA-mvxm-9j2h-qjx7), [CVE-2024-32021 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2024/32xxx/CVE-2024-32021.json) |
| CVE-2023-25652 / GHSA-2hvf-7c8p-28fx | High (CVSS 3.1 7.5) | `git apply --reject` with crafted input overwrites a path outside the working tree with partially controlled contents (the rejected hunks) | ≥ 2.30.9 / 2.31.8 / 2.32.7 / 2.33.8 / 2.34.8 / 2.35.8 / 2.36.6 / 2.37.7 / 2.38.5 / 2.39.3 / 2.40.1 (2023-04-25) | [GHSA-2hvf-7c8p-28fx](https://github.com/git/git/security/advisories/GHSA-2hvf-7c8p-28fx), [CVE-2023-25652 record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2023/25xxx/CVE-2023-25652.json) |
| CVE-2022-23521 / GHSA-c738-c5qq-xg89 | Critical (CVSS 9.8) | Integer overflow parsing `.gitattributes` — attacker-controlled heap reads and writes, potential RCE when processing a crafted repo | ≥ 2.30.7 / 2.31.6 / 2.32.5 / 2.33.6 / 2.34.6 / 2.35.6 / 2.36.4 / 2.37.5 / 2.38.3 / 2.39.1 (2023-01-17) | [GHSA-c738-c5qq-xg89](https://github.com/git/git/security/advisories/GHSA-c738-c5qq-xg89) |
| CVE-2022-41903 / GHSA-475x-2q3q-hvwq | Critical (CVSS 9.8) | Heap overflow in `git archive` and `git log --format` — RCE via crafted format string / archive operation | ≥ 2.30.7 (same batch, 2023-01-17) | [GHSA-475x-2q3q-hvwq](https://github.com/git/git/security/advisories/GHSA-475x-2q3q-hvwq) |
| CVE-2023-22490 / GHSA-gw92-x3fm-3g3q | Medium (CVSS 5.5) | Local clone optimisation triggered with non-local transport — `objects/` symlink enables filesystem data exfiltration from victim machine | ≥ 2.30.8 / 2.31.7 / 2.32.6 / 2.33.7 / 2.34.7 / 2.35.7 / 2.36.5 / 2.37.6 / 2.38.4 / 2.39.2 (2023-02-14) | [GHSA-gw92-x3fm-3g3q](https://github.com/git/git/security/advisories/GHSA-gw92-x3fm-3g3q) |
| CVE-2023-23946 / GHSA-r87m-v37r-cwfh | Medium | Path traversal via crafted patch in `git apply` — overwrites files outside the working tree | ≥ 2.30.8 (same batch as CVE-2023-22490, 2023-02-14) | [GHSA-r87m-v37r-cwfh](https://github.com/git/git/security/advisories/GHSA-r87m-v37r-cwfh) |
| CVE-2023-29007 / GHSA-v48j-4xgg-4844 | High | `.gitmodules` URL > 1024 chars exploits `config.c` bug — injects arbitrary config into `$GIT_DIR/config` on `git submodule deinit`, enabling RCE via `core.pager` / `core.sshCommand` | ≥ 2.30.9 / 2.31.8 / 2.32.7 / 2.33.8 / 2.34.8 / 2.35.8 / 2.36.6 / 2.37.7 / 2.38.5 / 2.39.3 / 2.40.1 (2023-04-25) | [GHSA-v48j-4xgg-4844](https://github.com/git/git/security/advisories/GHSA-v48j-4xgg-4844) |
| CVE-2024-32002 / GHSA-8h77-4q3w-gfgv | Critical (CVSS 3.1 9.1) | Submodule + symlink combination causes hooks to execute during `git clone --recurse-submodules` on case-insensitive filesystems (macOS, Windows) | ≥ 2.39.4 / 2.40.2 / 2.41.1 / 2.42.2 / 2.43.4 / 2.44.1 / 2.45.1 (2024-05-14) | [GHSA-8h77-4q3w-gfgv](https://github.com/git/git/security/advisories/GHSA-8h77-4q3w-gfgv) |
| CVE-2024-32004 / GHSA-xfc6-vwr8-r389 | High | RCE when cloning a locally crafted repository — attacker-prepared local repo triggers hook execution during clone | ≥ 2.39.4 (same batch as CVE-2024-32002, 2024-05-14) | [GHSA-xfc6-vwr8-r389](https://github.com/git/git/security/advisories/GHSA-xfc6-vwr8-r389) |

*OSV reference: https://osv.dev/list?ecosystem=GIT&q=git*

## Security Posture Notes

Git is developed by an open community coordinated through the git-security@googlegroups.com list. The project maintains a documented security policy at `SECURITY.md`. Security releases are announced on the Git mailing list and mirrored to git-scm.com/downloads, distro security trackers, and GitHub's security advisory feed.

**Distro patch lag:** Major distros (Debian, Ubuntu, RHEL/Fedora, SUSE) typically ship security backports within days of upstream release for stable branches. The January 2023 batch (CVE-2022-23521, CVE-2022-41903) and May 2024 batch (CVE-2024-32002, CVE-2024-32004) received broad distro coverage within 1–2 weeks.

**Attack surface context:** Git is a privileged tool that reads untrusted repository data. The primary threat model is: a developer clones or processes a malicious repository. CI/CD pipelines that clone untrusted repos (e.g. for dependency checking or fork testing) are a high-exposure surface. Hooks executing on `git clone --recurse-submodules` (CVE-2024-32002) represent a supply-chain vector on macOS/Windows.

**Current upstream version:** 2.56.1 (tag listed by `git ls-remote` on 2026-11-29). Security releases since the last update of this page: 2024-05-14 (5 CVEs), 2025-01-14 (2), 2025-07-08 (7, including gitk and Git GUI fixes shipped with Git), and the November 2026 batch (6 CVEs, fixed in 2.50.2 through 2.56.1). Four of the six November 2026 CVEs were assigned by the GitLab CNA, and their details live in GitLab's `gitlab-org/git` tracker rather than in git/git GitHub advisories.

**Act now:** CVE-2025-48384 is on CISA KEV (added 2025-08-25); anything older than 2.43.7 / 2.44.4 / 2.45.4 / 2.46.4 / 2.47.3 / 2.48.2 / 2.49.1 / 2.50.1 is exposed to code execution through `git clone --recursive`. For the November 2026 batch the oldest fixed branch is 2.50.x; the CNA record for CVE-2026-105437 lists every version before 2.49.1 as affected with no 2.49.x or older release, so 2.49 and older need distro backports or an upgrade. Forges that run `git merge-tree` on user-pushed branches should prioritize CVE-2026-105437.

## Dependencies of Note

- **libpcre2** — regex support; no directly inherited CVEs flagged
- **libcurl** — used for HTTPS transport (see [[linux/curl]] for curl's own advisory history)
- **OpenSSL / GnuTLS / Secure Transport** — TLS for HTTPS remotes (see [[linux/openssl]])
- **OpenSSH** — used via `git+ssh://`; SSH agent forwarding through compromised remotes could compound credential exposure

## Open Questions

- Resolved 2026-11-29: CVE-2023-25652 maps to GHSA-2hvf-7c8p-28fx (from its CVE record); row added.
- CVE-2026-111760 (GHSA-vp2w-7xxj-jvxr) has no GitHub Advisory Database record yet; check that it gets imported.
- Confirm the public release date of the November 2026 batch (tags are dated 2026-11-03; CVE records were published 2026-11-10 to 2026-11-16).
- Map Git for Windows-only advisories (for example Git LFS and Git Credential Manager) separately; not covered here.
- Has any distro shipped a git version containing unfixed Critical/High advisories as of 2026? Check Ubuntu 20.04 LTS (git 2.25.x) patch backport status for CVE-2024-32002.
- Credential helper implementations (git-credential-libsecret, osxkeychain) — separate attack surface not covered here; consider a dedicated review.

## Related Pages

- [[linux/openssh]]
- [[linux/curl]]
- [[linux/openssl]]
- [[homebrew/git]]

---
*Last updated: 2026-11-29 | Sources: git/git `Documentation/RelNotes` (2.39.4 to 2.56.1), 26 CVE records from CVEProject/cvelistV5, git/git, j6t/gitk and j6t/git-gui GitHub advisories, 5 unreviewed GHSA records (github/advisory-database), CISA KEV catalog 2026.11.27; earlier rows: trickest/cve, git-for-windows/build-extra ReleaseNotes, opencve-kb*

---

## CVE-2026-85706 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing authentication enforcement in the repository commits API. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: git, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-60004 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

Gitea contains a code injection vulnerability that allows an attacker with repository write access to send a malicious patch to the diffpatch API endpoint to plant an executable Git hook and run shell commands as the Gitea service account. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: git, ARTEX-relevant type: CODE_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-22205 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

GitHub Community and Enterprise Editions that utilize the ability to upload images through GitLab Workhorse are vulnerable to remote code execution. Workhorse passes image file extensions through ExifTool, which improperly validates the image files. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: git, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-32975 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

Quest KACE Systems Management Appliance (SMA) contains an improper authentication vulnerability that could allow attackers to impersonate legitimate users without valid credentials. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-30154 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

reviewdog action-setup GitHub Action contains an embedded malicious code vulnerability that dumps exposed secrets to Github Actions Workflow Logs. — Apply mitigations as set forth in the CISA instructions linked below. Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-30066 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

tj-actions/changed-files GitHub Action contains an embedded malicious code vulnerability that allows a remote attacker to discover secrets by reading Github Actions Workflow Logs. These secrets may include, but are not limited to, valid AWS access keys, GitHub personal access tokens (PATs), npm tokens, and private RSA keys. — Apply mitigations as set forth in the CISA instructions linked below. Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-48384 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

Git contains a link following vulnerability that stems from Git’s inconsistent handling of carriage return characters in configuration files. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-7028 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

GitLab Community and Enterprise Editions contain an improper access control vulnerability. This allows an attacker to trigger password reset emails to be sent to an unverified email address to ultimately facilitate an account takeover. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-85706 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing authentication enforcement in the repository commits API. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: git, ARTEX-relevant type: PATH_TRAVERSAL, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2026-60004 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

Gitea contains a code injection vulnerability that allows an attacker with repository write access to send a malicious patch to the diffpatch API endpoint to plant an executable Git hook and run shell commands as the Gitea service account. — Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: git, ARTEX-relevant type: CODE_INJECTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2021-22205 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

GitHub Community and Enterprise Editions that utilize the ability to upload images through GitLab Workhorse are vulnerable to remote code execution. Workhorse passes image file extensions through ExifTool, which improperly validates the image files. — Apply updates per vendor instructions.

**ARTEX relevance score:** 100/100
**Reasons:** High-priority package: git, ARTEX-relevant type: REMOTE_CODE_EXECUTION, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2025-32975 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

Quest KACE Systems Management Appliance (SMA) contains an improper authentication vulnerability that could allow attackers to impersonate legitimate users without valid credentials. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-30154 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

reviewdog action-setup GitHub Action contains an embedded malicious code vulnerability that dumps exposed secrets to Github Actions Workflow Logs. — Apply mitigations as set forth in the CISA instructions linked below. Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-30066 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

tj-actions/changed-files GitHub Action contains an embedded malicious code vulnerability that allows a remote attacker to discover secrets by reading Github Actions Workflow Logs. These secrets may include, but are not limited to, valid AWS access keys, GitHub personal access tokens (PATs), npm tokens, and private RSA keys. — Apply mitigations as set forth in the CISA instructions linked below. Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 95/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild, Credential/secret exposure

**References:** 

**Patch status:** None

---

## CVE-2025-48384 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

Git contains a link following vulnerability that stems from Git’s inconsistent handling of carriage return characters in configuration files. — Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None

---

## CVE-2023-7028 (2026-12-17) 🤖 ARTEX-RELEVANT
**CVSS:** 0.0 | **Package:** git | **Ecosystem:** Linux

GitLab Community and Enterprise Editions contain an improper access control vulnerability. This allows an attacker to trigger password reset emails to be sent to an unverified email address to ultimately facilitate an account takeover. — Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.

**ARTEX relevance score:** 80/100
**Reasons:** High-priority package: git, CISA KEV — actively exploited in the wild

**References:** 

**Patch status:** None
