# Claude Code — Project Instructions

This file is read automatically at the start of every Claude Code session in this repository. It captures validated environment behaviour so each run doesn't have to rediscover it.

## Environment constraints (validated 2026-11-19)

### Git / push
As of 2026-11-19, `git push -u origin <branch>` works through the session's git proxy (`git push --dry-run origin HEAD:refs/heads/access-check` is a cheap check). The 2026-06-18 note that push returned HTTP 403 is no longer accurate. Commit locally and push the `nightly/oss-kb-<UTC YYYYMMDD-HHMM>` branch with git.

For PRs and merges, use `gh api` REST (updated 2026-12-02: the `mcp__github__*` tools are retired in this environment, and `gh pr` porcelain is refused because it needs GraphQL):
- **Open PR:** `gh api repos/travis-burmaster/oss-security-kb/pulls -f title=... -f head=<branch> -f base=main -f body=...`
- **Merge PR:** `gh api -X PUT repos/travis-burmaster/oss-security-kb/pulls/<n>/merge -f merge_method=squash`

### `gh` CLI
`gh` is installed; use `gh api` REST for PRs (above) and for search: `gh api -X GET search/code -f q='<terms> repo:github/advisory-database'` (a few searches per minute; sleep ~7s between calls). 
### Network reachability (2026-11-21)
- **Works:** raw.githubusercontent.com (advisory-database, rustsec/advisory-db, upstream project files such as `nginx/nginx/<branch>/docs/xml/nginx/changes.xml`, and `cisagov/kev-data/develop/known_exploited_vulnerabilities.json` for CISA KEV status, and `php/php-src/<PHP-8.x>/NEWS` changelogs, which name each CVE and php-src GHSA per release), GitHub code search via `gh api`, WebSearch.
- **Blocked:** api.osv.dev, nginx.org, services.nvd.nist.gov, www.cve.org, my.f5.com, www.php.net, cert.europa.eu, www.openssh.org, www.openssh.com, openjdk.org, www.openwall.com, github.com advisory HTML pages (HTTP 403), unauthenticated api.github.com REST.
- **Also works (2026-11-22):** repo1.maven.org (`maven-metadata.xml` for current versions) and raw files from Apache project repos such as `apache/axis-axis2-java-core` release notes. **Blocked/unresponsive:** axis.apache.org.
- **Also works (2026-11-23):** raw files from `apache/httpd` (`2.4.x/CHANGES` names every SECURITY CVE per release) and `apache/httpd-site` (`main/content/security/json/<CVE>.json`, Apache's per-CVE record with severity, affected range and release timeline). **Blocked/unresponsive:** httpd.apache.org.
- **Also works (2026-11-24):** Amazon Corretto changelogs (`corretto/corretto-<8|11|17|21|25|26|27>/HEAD/CHANGELOG.md`), which list every CVE per release with CVSS, OpenJDK component and the upstream OpenJDK build imported; use them for OpenJDK fixed versions. pypi.org JSON API works. **Blocked/unresponsive:** www.oracle.com security alerts (HTTP 403 to WebFetch), thehackernews.com (DNS), pypistats.org.
- **Also works (2026-11-25):** glibc upstream advisories and NEWS via the GitLab mirror (`https://gitlab.com/gnutools/glibc/-/raw/master/advisories/GLIBC-SA-<YYYY>-<NNNN>`); the github.com/bminor/glibc mirror is stale (stops at GLIBC-SA-2026-0003, NEWS at 2.43). Mandiant disclosures via `raw.githubusercontent.com/mandiant/Vulnerability-Disclosures/master/<YYYY>/MNDT-<YYYY>-<NNNN>.md`. api.nuget.org registration lookups work. **Blocked/unresponsive:** sourceware.org (gitweb), www.openwall.com.
- **Also works (2026-11-26):** curl's upstream advisory index `curl/curl-www/master/docs/vuln.pm` (every CVE with first/last affected version, announce date, curl severity) and per-CVE `docs/CVE-<id>.md`; `git ls-remote --tags https://github.com/curl/curl` for release tags. Django's `django/django/main/docs/releases/security.txt` plus per-release notes (`docs/releases/<x.y.z>.txt`, which give Django's severity per CVE); a sparse `git clone --filter=blob:none --sparse` of django/django works. **Blocked:** curl.se (HTTP 403).
- **Also works (2026-11-27):** full CVE JSON records (CNA plus CISA ADP/KEV containers) from `CVEProject/cvelistV5/main/cves/<YYYY>/<NNN>xxx/CVE-<id>.json` on raw.githubusercontent.com; this is the best primary source for Linux kernel CNA records (affected stable versions and fix commits). **Blocked:** opensec.in (DNS). repo1.maven.org can return HTTP 429 under load; retry once after a pause.
- **Also works (2026-11-28):** a sparse, shallow clone of github/advisory-database (`git clone --depth 1 --filter=blob:none --sparse`, then `git sparse-checkout set advisories/github-reviewed/2026 advisories/unreviewed/2026/<MM>`) is current to the hour and finds records that `gh api` code search misses; grep it by CVE ID. GeoServer's security posts and release notes via `geoserver/geoserver.github.io/main/_posts/<date>-<slug>.md`. **Blocked:** geoserver.org, repo.osgeo.org. **Caveat:** cvelistV5 returned 404 for CVEs published in the last week (for example CVE-2026-120705), and repository-level GHSA advisories can take weeks to reach the GitHub Advisory Database; cite the project's own advisory index in that case.
- **Also works (2026-11-29):** a sparse, shallow clone of git/git (`git sparse-checkout set Documentation/RelNotes`) gives every maintenance release's security notes (`<x.y.z>.adoc` names each CVE and its GHSA or GitLab tracker item); tag dates are set before embargo lifts, so use CVE record publish dates for release timing. Several 2026 git CVEs are assigned by the GitLab CNA and documented in `gitlab.com/gitlab-org/git` work items, not git/git GitHub advisories.
- **Also works (2026-11-30):** Homebrew formula files via `raw.githubusercontent.com/Homebrew/homebrew-core/master/Formula/<letter>/<name>.rb` give the current Homebrew version, patches and configure flags (for example which TLS and SSH backends curl is built with). **Blocked:** formulae.brew.sh (HTTP 403), so Homebrew install counts stay unknown.
- **Also works (2026-12-01):** OpenSSL's release-branch `CHANGES.md` files (`openssl/openssl/openssl-<x.y>/CHANGES.md`) name every CVE per release with the release date, and unreleased fixes appear under an `[xx XXX xxxx]` heading; OpenSSL's CNA records in cvelistV5 carry OpenSSL's own severity (`metrics.other`) and affected ranges. `gh pr` porcelain is refused (GraphQL); use `gh api repos/<owner>/<repo>/pulls` for PRs and `.../pulls/<n>/merge` with `merge_method=squash`. **Blocked:** openssl-library.org (HTTP 403).
- **Blocked (2026-12-05):** api.npmjs.org (downloads API, HTTP 403 from the egress proxy), so npm weekly download counts cannot be refreshed; registry.npmjs.org metadata (versions, dist-tags, publish times) works. Use `git pull --ff-only origin main` to update main; `git reset --hard` was refused by the session's auto-mode permission check.
- **Also works (2026-12-17):** Grafana's `grafana/grafana/main/CHANGELOG.md` (one "Security: Fix CVE-…" line per CVE per release, including `+security-NN` builds) and `git ls-remote --tags https://github.com/grafana/grafana`; most 2026 Grafana GHSA records give only Go pseudo-versions, so use the CHANGELOG for release-line fixes. The apache/httpd-site per-CVE JSON and httpd 2.4.x CHANGES still work. **Blocked:** grafana.com (HTTP 403), including the security advisory pages CISA KEV cites.
- **Also works (2026-12-19):** Node.js security-release posts as Markdown from `nodejs/nodejs.org/main/apps/site/pages/en/blog/vulnerability/<month>-<YYYY>-security-releases.md` (each CVE with Node.js severity and affected release lines), `git ls-remote --tags https://github.com/nodejs/node` for release tags, and OpenJS CNA records in cvelistV5 (published the same day, for example CVE-2026-143945). GitHub publishes a GHSA for Node.js core only rarely, so use the Node.js posts. nodejs.org itself was not tried.
- **Also works (2026-12-20):** the crates.io API (`https://crates.io/api/v1/crates/<name>` and `/versions`, with a User-Agent) for current versions, repository field and download counts, and a shallow clone of rustsec/advisory-db. **Refused:** `gh api` calls on repositories not attached to this session, including upstream `repos/<owner>/<repo>/security-advisories` listings (HTTP 403), so cite GitHub Advisory Database records instead.
- **Also works (2026-12-27):** the Go module proxy (`https://proxy.golang.org/<module>/@v/list`, `@latest`, `@v/<version>.info`) for current Go module versions and tag times, for example `github.com/labstack/echo/v4` and `golang.org/x/crypto`.
- **Caveat (2026-11-22):** many 2026 GHSA records under `advisories/unreviewed/` carry no package mapping, so search them by product name (for example `"Apache Axis" path:advisories/unreviewed/2026`), not only by Maven coordinate.
- **Caveat (2026-11-21):** `gh api` code search against github/advisory-database returned zero hits for recent PHP CVEs (for example CVE-2026-115560, CVE-2026-109618), so the index may lag new records; fall back to upstream changelogs.

### OSV.dev API
`https://api.osv.dev` returns **HTTP 403** (blocked by network policy). Use these fallbacks:
- **RustSec advisories:** fetch `https://raw.githubusercontent.com/rustsec/advisory-db/main/crates/<crate>/<ID>.md` with curl or WebFetch, found via `gh api` code search with `repo:rustsec/advisory-db`.
- **GHSA records:** fetch `https://raw.githubusercontent.com/github/advisory-database/main/advisories/.../<GHSA-id>/<GHSA-id>.json`, found via `gh api` code search with `repo:github/advisory-database`. Unreviewed (non-package) records for C projects such as nginx live under `advisories/unreviewed/<YYYY>/<MM>/`.

### Notification
After a successful nightly pass, send a push notification via PushNotification so the owner sees results on mobile / email. Always send one — either on success (pages added, PR merged) or on failure (what blocked the run).

## Advisory-review pass — working procedure

1. **Read state:** `wiki/index.md`, `wiki/log.md` (newest-first), and the relevant ecosystem index files to establish what is already covered.
2. **Select targets:** 1–3 packages from under-covered ecosystems; prefer those with no existing KB page and high download counts or CNCF/critical-infrastructure importance.
3. **Research advisories:** Use `gh api` code search + raw.githubusercontent.com for rustsec/advisory-db and github/advisory-database. Use crates.io API, pkg.go.dev, and registry metadata via WebFetch.
4. **Write pages** under `wiki/<ecosystem>/` following `SCHEMA.md`. Every vulnerability row must cite a primary source (GHSA, RUSTSEC, OSV, or upstream advisory). No invented findings.
5. **Update indexes:** ecosystem index file, `wiki/index.md` (page count), `wiki/log.md` (prepend entry, newest-first).
6. **Save evidence:** `raw/advisory-review-<YYYYMMDD-HHMM>/notes.md` with all URLs consulted.
7. **Ship:**
   a. Create branch `nightly/oss-kb-<UTC YYYYMMDD-HHMM>` from up-to-date main.
   b. Commit all changed/new files in one commit and `git push -u origin <branch>`.
   c. Open the PR with `gh api .../pulls` — base `main`, include self-review checklist in body.
   d. Merge with `gh api -X PUT .../pulls/<n>/merge` — `merge_method=squash`.
8. **Notify** via PushNotification with PR number, pages added, and advisory counts.

## Ground rules

- **Advisory mapping only.** Every vulnerability row must be backed by a named public source. Do not infer or fabricate findings.
- **Own wiki only.** Only write to `wiki/` and `raw/` in this repository. Do not attempt to push to `rustsec/advisory-db`, `github/advisory-database`, or any other repo.
- **SCHEMA.md and METHODOLOGY.md compliance.** Page structure must match the schema.
- **No OSV.dev dependency.** Treat OSV as a nice-to-have; the pass must complete without it.
