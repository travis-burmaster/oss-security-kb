---
name: oss-security-kb
description: Query and maintain the OSS Security Knowledge Base (travis-burmaster/oss-security-kb) to check proactive security audit coverage, primary-sourced vulnerability history, and security posture of open-source packages across npm, Rust, Maven, Python, Go, Linux, .NET, Kubernetes, and Homebrew, or to ingest new audits and advisory reviews following SCHEMA.md and METHODOLOGY.md.
---

# OSS Security Knowledge Base Skill

Use this skill when a user asks to:
- Vet open-source dependencies before adding, upgrading, or auditing them ("has `axios` / `rustls` / `log4j-core` been audited?", "what's the security posture of `express`?")
- Summarize audit coverage or vulnerability history across a project's `package.json`, `Cargo.toml`, `requirements.txt`, `go.mod`, `pom.xml`, or `*.csproj`
- Ingest a security audit report, advisory review, or CVE writeup into `travis-burmaster/oss-security-kb`
- Lint or verify index/log consistency in `wiki/`

## Data Access

- **Local clone:** Read files directly under `wiki/` (`wiki/index.md`, `wiki/<ecosystem>/<package>.md`, `wiki/log.md`).
- **Remote (no local clone):** Fetch raw Markdown from GitHub:
  - Discovery index: `https://raw.githubusercontent.com/travis-burmaster/oss-security-kb/main/llms.txt`
  - Master catalog: `https://raw.githubusercontent.com/travis-burmaster/oss-security-kb/main/wiki/index.md`
  - Package page: `https://raw.githubusercontent.com/travis-burmaster/oss-security-kb/main/wiki/<ecosystem>/<path>.md`
  - Rendered site (human-readable): `https://travis-burmaster.github.io/oss-security-kb/`

## Ecosystem Path Conventions

9 ecosystems are tracked under `wiki/`:

| Ecosystem | Directory | Path Pattern | Example |
|-----------|-----------|--------------|---------|
| npm | `wiki/npm/` | `<package>.md` | `wiki/npm/express.md` |
| Rust (crates.io) | `wiki/rust/` | `<crate>.md` | `wiki/rust/rustls.md` |
| Maven (Java) | `wiki/maven/` | `<groupId>/<artifactId>.md` (some flat) | `wiki/maven/org.apache.logging.log4j/log4j-core.md` |
| Python (PyPI) | `wiki/python/` | `<package>.md` | `wiki/python/django.md` |
| Go | `wiki/go/` | `<module-path>.md` (or `golang.org-x-<pkg>.md`) | `wiki/go/google.golang.org/grpc.md` |
| Linux | `wiki/linux/` | `<package>.md` | `wiki/linux/openssl.md` |
| .NET (NuGet) | `wiki/dotnet/` | `<PackageId>.md` | `wiki/dotnet/Newtonsoft.Json.md` |
| Kubernetes | `wiki/kubernetes/` | `<component>.md` | `wiki/kubernetes/kube-apiserver.md` |
| Homebrew | `wiki/homebrew/` | `<formula>.md` | `wiki/homebrew/curl.md` |

When unsure of the exact filename (especially for Go modules, Maven coordinates, or scoped npm packages), search `wiki/index.md` or `wiki/<ecosystem>/index.md` first rather than guessing.

## Trust Tiers & Mandatory Guardrails

Read `METHODOLOGY.md` before interpreting or writing claims. Every page carries a `Current Status` field:

- `baseline stub` — Minimal metadata placeholder; advisory history not yet fully curated. Absence of rows does **not** imply absence of vulnerabilities.
- `advisory-mapped` — Structured transcription of public advisories (OSV, GHSA, RustSec, NVD, upstream changelogs). Every vulnerability row must link to a primary source.
- `audit-ingested` — Includes human-verified source-code review findings with exact version, scope, file/line references, and maintainer response.
- `needs-rereview` — Stale coverage or major upstream changes since the last pass.

**Strict rules when answering questions or writing pages:**
1. **Never claim a package is "secure," "safe," or "clean."** Use `none found` or `no audits on record` and state the exact scope and `Last updated` date.
2. **Always surface staleness.** Cite the page's `*Last updated: YYYY-MM-DD*` footer and recommend checking the page's OSV/GHSA links for disclosures published after that date.
3. **Never invent vulnerabilities, CVEs, severities, or audits.** Every finding must cite a primary source URL or an in-scope file/line reference from `raw/`.
4. **Distinguish coverage from outcomes.** A zero-finding audit with documented scope is positive coverage data; no audit on record is an unknown, not a pass.

## Workflow 1: Querying / Vetting Dependencies

1. Look up the package(s) in `wiki/index.md` (or the relevant `wiki/<ecosystem>/index.md`).
2. Read the matching package page(s) under `wiki/<ecosystem>/`.
3. Report concisely for each package:
   - **Coverage status** (`Current Status`, `Last updated`, and whether any proactive audit is on record).
   - **Audit history** (who audited, when, scope, methodology, findings).
   - **Key vulnerability themes & fixed versions** (citing primary sources from the table).
   - **Security posture & dependency risks** (disclosure policy, unmaintained status, risky transitive deps).
   - **Gaps / open questions** (what hasn't been reviewed yet, or if the package is not yet tracked in the KB).
4. If the package is missing from the KB, state that clearly — absence from the KB means "not yet tracked," not "unaudited" or "safe."

## Workflow 2: Ingesting an Audit or Advisory Review

Before editing this repository, read `SCHEMA.md`, `METHODOLOGY.md`, `CONTRIBUTING.md`, and (for automated advisory passes) `CLAUDE.md`.

1. **Preserve immutability of existing `raw/` files.** Add new source notes under a new directory (e.g., `raw/advisory-review-<YYYYMMDD-HHMM>/notes.md`) without altering prior `raw/` artifacts.
2. **Create or update the package page** in `wiki/<ecosystem>/` matching `wiki/TEMPLATE.md` and `SCHEMA.md`:
   - Required metadata header (`Registry`, `Weekly Downloads`, `Repository`, `Security Contact`, `Disclosure Policy`, `Current Status`).
   - `Audit History`, `Known Vulnerabilities` (every row linked to a primary source), `Security Posture Notes`, `Dependencies of Note`, `Open Questions`, `Related Pages` (using `[[wikilinks]]`), and `*Last updated: YYYY-MM-DD | Sources: N*`.
3. **Update all three navigation files in the same change:**
   - `wiki/<ecosystem>/index.md`
   - `wiki/index.md` (keep ecosystem and total page counts exact)
   - `wiki/log.md` (add dated entry with `## [YYYY-MM-DD]` heading)
4. **Verify before opening a PR:**
   - Master index counts match actual `.md` page counts under `wiki/` (excluding each ecosystem's `index.md`).
   - All `[[wikilinks]]` resolve cleanly (see `hooks/wikilinks.py`).
   - Tone is precise and skeptical ("no audits on record," never "battle-tested" or "clean").

## Workflow 3: Linting the Wiki

Periodically check:
- Page count parity between `wiki/index.md` headers and actual files in `wiki/*/`.
- Unresolved `[[wikilinks]]` across `wiki/`.
- Pure `baseline stub` pages older than 90 days or `Weekly Downloads` older than 30 days.
- Vulnerability rows missing a primary source link.
