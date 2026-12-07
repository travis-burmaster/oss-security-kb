# filelock (Python)

**Registry:** PyPI
**Weekly Downloads:** unknown (pypistats.org is blocked in this environment; not fetched 2026-12-07)
**Repository:** https://github.com/tox-dev/filelock
**Security Contact:** GitHub private vulnerability reporting (https://github.com/tox-dev/filelock/security/advisories/new), Tidelift security contact, or the maintainer email listed in SECURITY.md
**Disclosure Policy:** https://github.com/tox-dev/filelock/blob/main/.github/SECURITY.md
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-07 | nightly advisory review | All GitHub-reviewed advisories for PyPI `filelock` (2025-12 to 2026-12-04) | public-source curation (GitHub Advisory Database clone, PyPI JSON metadata, upstream SECURITY.md) | 51 advisories mapped (1 High, 20 Moderate, 30 Low); every one has a local attack vector | [GitHub Advisory Database](https://github.com/advisories?query=filelock) |

*No independent source audits on record.*

## Known Vulnerabilities

All 51 records are local-only (CVSS `AV:L`): the attacker is another local user who can write to the directory that holds the lock file. Severities are GitHub's ratings; descriptions are the advisory titles. Upstream says only the latest release receives fixes.

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2025-68146 / GHSA-w853-jp5j-5j7f | Moderate (CVSS 3.1, AV:L) | Filelock has a TOCTOU race condition which allows symlink attacks during lock file creation. Affects all versions; published 2025-12-16. | 3.20.1 | [GHSA-w853-jp5j-5j7f](https://github.com/advisories/GHSA-w853-jp5j-5j7f) |
| CVE-2026-22701 / GHSA-qmgc-5h2g-mvrw | Moderate (CVSS 3.1, AV:L) | Filelock Time-of-Check-Time-of-Use (TOCTOU) Symlink Vulnerability in SoftFileLock. Affects all versions; published 2026-01-13. | 3.20.3 | [GHSA-qmgc-5h2g-mvrw](https://github.com/advisories/GHSA-qmgc-5h2g-mvrw) |
| CVE-2026-112906 / GHSA-2g95-wg33-c5x2 | Moderate (CVSS 3.1, AV:L) | SoftFileLock evicts a fresh lock file whose watched age another local user's pre-dated file passed on through inode reuse. Affects 4.1.0+; published 2026-10-23. | 4.2.1 | [GHSA-2g95-wg33-c5x2](https://github.com/advisories/GHSA-2g95-wg33-c5x2) |
| CVE-2026-112907 / GHSA-567q-5qvw-pf92 | Low (CVSS 3.1, AV:L) | On Windows an oplock on a soft lock's marker holds SoftFileLock.acquire() past its timeout and blocks the stale break. Affects 3.22.0+; published 2026-10-23. | 4.2.1 | [GHSA-567q-5qvw-pf92](https://github.com/advisories/GHSA-567q-5qvw-pf92) |
| CVE-2026-112913 / GHSA-9vhv-jxww-xfm5 | Low (CVSS 3.1, AV:L) | ReadWriteLock on Windows acts on SQLite side files another local user places beside its database. Affects 3.20.4+; published 2026-10-23. | 4.2.1 | [GHSA-9vhv-jxww-xfm5](https://github.com/advisories/GHSA-9vhv-jxww-xfm5) |
| CVE-2026-112914 / GHSA-crv4-6mhj-j5jh | Moderate (CVSS 3.1, AV:L) | SoftFileLock stale-break restore follows a swapped-in symbolic link and hard-links a file of the user running the lock into the lock directory. Affects 4.1.0+; published 2026-10-23. | 4.2.1 | [GHSA-crv4-6mhj-j5jh](https://github.com/advisories/GHSA-crv4-6mhj-j5jh) |
| CVE-2026-112937 / GHSA-jqc4-5cvw-7w85 | Moderate (CVSS 3.1, AV:L) | ReadWriteLock on the hard-link route deletes any directory another user renames onto its .filelock-* link directory name. Affects 4.1.0+; published 2026-10-23. | 4.2.1 | [GHSA-jqc4-5cvw-7w85](https://github.com/advisories/GHSA-jqc4-5cvw-7w85) |
| CVE-2026-112940 / GHSA-v4x8-3wr5-3wq8 | High (CVSS 3.1, AV:L) | Filelock ReadWriteLock: SQLite reopens the lock database by name, so a planted symlink or journal file makes the lock user's process overwrite or unlink its own files. Affects 3.20.4+; published 2026-10-23. | 4.2.1 | [GHSA-v4x8-3wr5-3wq8](https://github.com/advisories/GHSA-v4x8-3wr5-3wq8) |
| CVE-2026-112908 / GHSA-6627-m3xw-93mp | Moderate (CVSS 3.1, AV:L) | StrictSoftFileLock creates its claim directories without the lock mode, so another local user with a write bit on them can end a live hold. Affects 3.30.0+; published 2026-10-28. | 4.2.1 | [GHSA-6627-m3xw-93mp](https://github.com/advisories/GHSA-6627-m3xw-93mp) |
| CVE-2026-112909 / GHSA-69hj-f68j-2879 | Moderate (CVSS 3.1, AV:L) | UnixFileLock truncates and chmods any regular file another user renames or hard-links onto the lock path. Affects all versions; published 2026-10-28. | 4.2.1 | [GHSA-69hj-f68j-2879](https://github.com/advisories/GHSA-69hj-f68j-2879) |
| CVE-2026-112910 / GHSA-8mx5-7m5m-r77g | Moderate (CVSS 3.1, AV:L) | WindowsFileLock ignores mode: a 0o600 lock file and the ReadWriteLock database inherit the directory ACL. Affects 3.10.0+; published 2026-10-28. | 4.2.1 | [GHSA-8mx5-7m5m-r77g](https://github.com/advisories/GHSA-8mx5-7m5m-r77g) |
| CVE-2026-112911 / GHSA-9c4x-gm8v-wgc4 | Moderate (CVSS 3.1, AV:L) | StrictSoftFileLock and SoftReadWriteLock adopt a protocol directory another user created first, losing mutual exclusion. Affects 3.30.0+; published 2026-10-28. | 4.2.1 | [GHSA-9c4x-gm8v-wgc4](https://github.com/advisories/GHSA-9c4x-gm8v-wgc4) |
| CVE-2026-112912 / GHSA-9j6q-wvj5-jgjg | Low (CVSS 3.1, AV:L) | Symlink swap during SoftFileLock's writability check leaks whether a path exists and is writable by the lock taker. Affects 3.32.6+; published 2026-10-28. | 4.2.1 | [GHSA-9j6q-wvj5-jgjg](https://github.com/advisories/GHSA-9j6q-wvj5-jgjg) |
| CVE-2026-112915 / GHSA-cwqr-hh33-gh44 | Moderate (CVSS 3.1, AV:L) | Filelock ReadWriteLock: a crafted lock database makes every acquire stall or hang regardless of timeout. Affects 3.20.4+; published 2026-10-28. | 4.2.1 | [GHSA-cwqr-hh33-gh44](https://github.com/advisories/GHSA-cwqr-hh33-gh44) |
| CVE-2026-112934 / GHSA-fj95-fr6c-h845 | Moderate (CVSS 3.1, AV:L) | SoftReadWriteLock holder refresh writes through a hard link and hangs on a named pipe that another local user renames over its record. Affects 4.0.0+; published 2026-10-28. | 4.2.1 | [GHSA-fj95-fr6c-h845](https://github.com/advisories/GHSA-fj95-fr6c-h845) |
| CVE-2026-112935 / GHSA-fq56-3cx3-fjxp | Moderate (CVSS 3.1, AV:L) | SoftFileLock stale-lock break removes a live lock file on a reused inode number and admits two holders. Affects 3.22.0+; published 2026-10-28. | 4.2.1 | [GHSA-fq56-3cx3-fjxp](https://github.com/advisories/GHSA-fq56-3cx3-fjxp) |
| CVE-2026-112936 / GHSA-j8f7-rjxc-mr56 | Moderate (CVSS 3.1, AV:L) | ReadWriteLock follows a symlink at the lock path into SQLite. Affects 3.20.4+; published 2026-10-28. | 4.0.9 | [GHSA-j8f7-rjxc-mr56](https://github.com/advisories/GHSA-j8f7-rjxc-mr56) |
| CVE-2026-112938 / GHSA-m462-7rxw-wvpg | Moderate (CVSS 3.1, AV:L) | StrictSoftFileLock follows a symbolic link swapped in at <path>.filelock and creates claim files in a directory another local user chooses. Affects 3.30.0+; published 2026-10-28. | 4.2.1 | [GHSA-m462-7rxw-wvpg](https://github.com/advisories/GHSA-m462-7rxw-wvpg) |
| CVE-2026-112939 / GHSA-rfpc-qcw5-3pc4 | Moderate (CVSS 3.1, AV:L) | SoftFileLock removes a live holder's marker when another user forges the PID in a writable marker. Affects 3.22.0+; published 2026-10-28. | 4.2.1 | [GHSA-rfpc-qcw5-3pc4](https://github.com/advisories/GHSA-rfpc-qcw5-3pc4) |
| CVE-2026-112941 / GHSA-wfhq-q4j2-c37m | Low (CVSS 3.1, AV:L) | SoftReadWriteLock follows a lock tree swapped in after its first acquire and writes lock records into directories of the user running the lock. Affects 4.1.0+; published 2026-10-28. | 4.2.1 | [GHSA-wfhq-q4j2-c37m](https://github.com/advisories/GHSA-wfhq-q4j2-c37m) |
| CVE-2026-144333 / GHSA-f65c-c2qh-wf3m | Low (CVSS 3.1, AV:L) | Planted claims delay bounded StrictSoftFileLock acquires. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-f65c-c2qh-wf3m](https://github.com/advisories/GHSA-f65c-c2qh-wf3m) |
| CVE-2026-144334 / GHSA-fmp2-7mgr-gp5h | Moderate (CVSS 3.1, AV:L) | Planted Windows path prevents private soft-lock recovery. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-fmp2-7mgr-gp5h](https://github.com/advisories/GHSA-fmp2-7mgr-gp5h) |
| CVE-2026-144335 / GHSA-cx2x-xp53-fq3w | Moderate (CVSS 3.1, AV:L) | Failed async lock construction disables fork resets for other locks. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-cx2x-xp53-fq3w](https://github.com/advisories/GHSA-cx2x-xp53-fq3w) |
| CVE-2026-144336 / GHSA-qg3h-xpfc-449f | Low (CVSS 3.1, AV:L) | Crafted lock database delays free ReadWriteLock acquisition. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-qg3h-xpfc-449f](https://github.com/advisories/GHSA-qg3h-xpfc-449f) |
| CVE-2026-144338 / GHSA-5qxg-3g64-7g62 | Low (CVSS 3.1, AV:L) | Shared-directory entries delay read-write locks beyond timeout. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-5qxg-3g64-7g62](https://github.com/advisories/GHSA-5qxg-3g64-7g62) |
| CVE-2026-144339 / GHSA-57mc-wxv7-332q | Low (CVSS 3.1, AV:L) | Read-handle oplock stalls unrelated async tasks on Windows. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-57mc-wxv7-332q](https://github.com/advisories/GHSA-57mc-wxv7-332q) |
| CVE-2026-144340 / GHSA-c7vg-7rqj-fjhq | Moderate (CVSS 3.1, AV:L) | Untrusted lock waits can stall release of private async locks. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-c7vg-7rqj-fjhq](https://github.com/advisories/GHSA-c7vg-7rqj-fjhq) |
| CVE-2026-144341 / GHSA-x9cq-qqfm-8972 | Low (CVSS 3.1, AV:L) | Readable database oplock delays async cancellation on Windows. Affects 4.2.12+; published 2026-12-04. | 4.3.0 | [GHSA-x9cq-qqfm-8972](https://github.com/advisories/GHSA-x9cq-qqfm-8972) |
| CVE-2026-144342 / GHSA-jcqr-c9r9-vgjh | Low (CVSS 3.1, AV:L) | Read-only local account can stall strict lock acquisition on Windows. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-jcqr-c9r9-vgjh](https://github.com/advisories/GHSA-jcqr-c9r9-vgjh) |
| CVE-2026-144349 / GHSA-jcf5-mpj4-xfg8 | Moderate (CVSS 3.1, AV:L) | ReadWriteLock can remove unrelated empty directories. Affects 4.2.1+; published 2026-12-04. | 4.3.0 | [GHSA-jcf5-mpj4-xfg8](https://github.com/advisories/GHSA-jcf5-mpj4-xfg8) |
| CVE-2026-144350 / GHSA-gvhc-qmqx-22pq | Low (CVSS 3.1, AV:L) | SoftFileLock recovery can admit two holders through a live break name. Affects 4.2.1+; published 2026-12-04. | 4.3.0 | [GHSA-gvhc-qmqx-22pq](https://github.com/advisories/GHSA-gvhc-qmqx-22pq) |
| CVE-2026-144351 / GHSA-69rv-9gxw-r2jh | Low (CVSS 3.1, AV:L) | SoftFileLock recovery can admit two holders through a foreign-owned record. Affects 4.2.1+; published 2026-12-04. | 4.3.0 | [GHSA-69rv-9gxw-r2jh](https://github.com/advisories/GHSA-69rv-9gxw-r2jh) |
| CVE-2026-144352 / GHSA-v72p-9mx4-gh3c | Low (CVSS 3.1, AV:L) | ReadWriteLock write holds overlap on read-only SQLite header. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-v72p-9mx4-gh3c](https://github.com/advisories/GHSA-v72p-9mx4-gh3c) |
| CVE-2026-144353 / GHSA-hjx8-83j4-9x3q | Low (CVSS 3.1, AV:L) | ReadWriteLock can delete a private file from a leftover SQLite journal. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-hjx8-83j4-9x3q](https://github.com/advisories/GHSA-hjx8-83j4-9x3q) |
| CVE-2026-144381 / GHSA-gqj6-5294-r46r | Low (CVSS 3.1, AV:L) | Strict soft lock can chmod unrelated directory. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-gqj6-5294-r46r](https://github.com/advisories/GHSA-gqj6-5294-r46r) |
| CVE-2026-144382 / GHSA-7mx6-8qvh-pvc4 | Low (CVSS 3.1, AV:L) | Linux overflow UID can admit attacker-owned lock trees. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-7mx6-8qvh-pvc4](https://github.com/advisories/GHSA-7mx6-8qvh-pvc4) |
| CVE-2026-144383 / GHSA-8gxc-gmm5-cjc4 | Low (CVSS 3.1, AV:L) | Failed async release can unlock under a later holder. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-8gxc-gmm5-cjc4](https://github.com/advisories/GHSA-8gxc-gmm5-cjc4) |
| CVE-2026-144384 / GHSA-h4mc-mqxc-5vrm | Low (CVSS 3.1, AV:L) | Soft locks admit overlapping holders with a foreign procfs mount. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-h4mc-mqxc-5vrm](https://github.com/advisories/GHSA-h4mc-mqxc-5vrm) |
| CVE-2026-144385 / GHSA-vggp-mrgc-7g8j | Low (CVSS 3.1, AV:L) | ReadWriteLock write holds overlap after WAL header race. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-vggp-mrgc-7g8j](https://github.com/advisories/GHSA-vggp-mrgc-7g8j) |
| CVE-2026-144386 / GHSA-x3f4-g3q6-f985 | Low (CVSS 3.1, AV:L) | SoftReadWriteLock heartbeat overwrites victim-owned files after inode reuse. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-x3f4-g3q6-f985](https://github.com/advisories/GHSA-x3f4-g3q6-f985) |
| CVE-2026-144387 / GHSA-j77v-qg7h-37qr | Low (CVSS 3.1, AV:L) | SoftReadWriteLock timeout overrun on growing generation log. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-j77v-qg7h-37qr](https://github.com/advisories/GHSA-j77v-qg7h-37qr) |
| CVE-2026-144388 / GHSA-8f2v-28m2-26xx | Low (CVSS 3.1, AV:L) | Temporary-directory exhaustion can expose files through strict lock publication. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-8f2v-28m2-26xx](https://github.com/advisories/GHSA-8f2v-28m2-26xx) |
| CVE-2026-144389 / GHSA-6hxh-7x44-pwfg | Low (CVSS 3.1, AV:L) | Windows read-handle oplock holds stale soft-lock recovery past timeout. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-6hxh-7x44-pwfg](https://github.com/advisories/GHSA-6hxh-7x44-pwfg) |
| CVE-2026-144391 / GHSA-q5j8-xrw5-8mhf | Low (CVSS 3.1, AV:L) | Writable strict sentinel can admit a soft lock beside its holder. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-q5j8-xrw5-8mhf](https://github.com/advisories/GHSA-q5j8-xrw5-8mhf) |
| CVE-2026-144392 / GHSA-f37p-fqrx-f498 | Low (CVSS 3.1, AV:L) | Read-only oplock can hold strict lock acquisition past its timeout. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-f37p-fqrx-f498](https://github.com/advisories/GHSA-f37p-fqrx-f498) |
| CVE-2026-144393 / GHSA-jw9g-h6rh-jp8v | Low (CVSS 3.1, AV:L) | SoftReadWriteLock admits overlapping writers through a moved writable tree. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-jw9g-h6rh-jp8v](https://github.com/advisories/GHSA-jw9g-h6rh-jp8v) |
| CVE-2026-144394 / GHSA-fff3-xpx8-wvvv | Low (CVSS 3.1, AV:L) | SoftReadWriteLock admits overlapping writers after directory inode reuse. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-fff3-xpx8-wvvv](https://github.com/advisories/GHSA-fff3-xpx8-wvvv) |
| CVE-2026-144395 / GHSA-22wc-j8c9-7gxg | Moderate (CVSS 3.1, AV:L) | ReadWriteLock can overwrite victim-owned files through a directory swap. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-22wc-j8c9-7gxg](https://github.com/advisories/GHSA-22wc-j8c9-7gxg) |
| CVE-2026-144403 / GHSA-6w8w-m5rc-xhvp | Low (CVSS 3.1, AV:L) | Mixed strict and soft locks can overlap after foreign sentinel removal. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-6w8w-m5rc-xhvp](https://github.com/advisories/GHSA-6w8w-m5rc-xhvp) |
| CVE-2026-144404 / GHSA-qhq2-c99f-cqjv | Low (CVSS 3.1, AV:L) | Read-only handles can strand strict lock claims on Windows. Affects all versions; published 2026-12-04. | 4.3.0 | [GHSA-qhq2-c99f-cqjv](https://github.com/advisories/GHSA-qhq2-c99f-cqjv) |
| CVE-2026-144405 / GHSA-386w-3w6q-9c53 | Low (CVSS 3.1, AV:L) | FileLock on Unix lets two processes hold one lock after another user removes the lock file. Affects 3.13.2+; published 2026-12-04. | 4.2.12 | [GHSA-386w-3w6q-9c53](https://github.com/advisories/GHSA-386w-3w6q-9c53) |

## Security Posture Notes

- filelock is maintained under the tox-dev organization and is a direct dependency of virtualenv 21.16.0 (`filelock<5,>=3.24.2`), tox 4.67.21 (`filelock>=3.25`) and huggingface-hub 2.6.0 (`filelock>=3.10.0`) per their PyPI metadata (2026-12-07). None of those ranges excludes affected releases, so the resolved version depends on the lockfile. Download counts were not verified for this pass.
- The advisory volume comes in three waves: two symlink TOCTOU fixes in 3.20.1 (2025-12-15) and 3.20.3 (2026-01-09); 18 advisories published 2026-10-23 / 10-28, all fixed by 4.2.1 (2026-10-17) except CVE-2026-112936 (fixed 4.0.9); and 31 advisories published 2026-12-04, fixed in 4.3.0 (2026-11-22) except CVE-2026-144405 (fixed 4.2.12). Every advisory was published after its fix release.
- The only High advisory is CVE-2026-112940 (GHSA-v4x8-3wr5-3wq8): `ReadWriteLock` lets SQLite reopen the lock database by name, so a planted symlink or journal file can make the lock user's process overwrite or unlink its own files. Most of the 2026-12-04 batch are Low-rated mutual-exclusion failures (two holders at once), timeout overruns, and Windows oplock stalls.
- Upstream's SECURITY.md (read 2026-12-07) and threat model define the boundary: another local user who can write to the lock directory is untrusted; anything running under the lock holder's user ID is trusted. Local denial of service by a user who holds or pre-creates the lock is rated Low by policy. Locks in a directory only the owning user can write to are outside most of these advisories' preconditions.
- Release cadence is very fast (4.0.0 on 2026-09-17 to 4.3.3 on 2026-12-04, more than 30 releases). Upstream fixes only the latest release.
- Python support: 4.1.1 and later require Python 3.11+. The last release installable on Python 3.10 is 4.1.0 (2026-10-09), which is affected by the advisories fixed in 4.2.1, 4.2.12 and 4.3.0. Projects still on Python 3.10 have no fixed filelock release for those advisories.
- No filelock CVE is in CISA KEV (catalog 2026.12.04).

## Recommendations for Developers

1. Upgrade to **4.3.0 or later** (current 4.3.3, 2026-12-04) on Python 3.11+.
2. Keep lock files in directories that other local users cannot write to; that removes the precondition for nearly all of these advisories.
3. On shared hosts or shared temp directories, treat `ReadWriteLock`, `SoftReadWriteLock` and `StrictSoftFileLock` as the most-affected classes and verify the installed version.

## Dependencies of Note

- `ReadWriteLock` is built on the standard-library `sqlite3` module; several advisories (CVE-2026-112940, CVE-2026-112936, CVE-2026-144353, CVE-2026-144352, CVE-2026-144385) involve how SQLite opens the lock database and its journal or WAL side files.

## Open Questions

- What are current weekly downloads? (pypistats.org blocked; retry from another source.)
- Will downstream tools that pin filelock below 4.x (or run on Python 3.10) get backports, given upstream fixes only the latest release?
- Does any distro package (Debian, Ubuntu, Fedora `python3-filelock`) carry backported fixes for the 2026-10 and 2026-12 batches?

## Related Pages

- [[python/pip]]
- [[python/setuptools]]
- [[python/index]]

---
*Last updated: 2026-12-07 | Sources: 56 (51 GitHub Advisory Database records via github/advisory-database clone, PyPI JSON metadata for filelock, virtualenv, tox and huggingface-hub, tox-dev/filelock .github/SECURITY.md)*
