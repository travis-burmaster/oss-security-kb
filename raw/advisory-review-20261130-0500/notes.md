# Advisory review 2026-11-30 (UTC 05:00)

## Target selection
- CISA KEV catalog: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalogVersion 2026.11.27, unchanged since the 2026-11-29 pass; newest entries already covered or outside scope).
- Web search for this week's open source advisories (2026-11-28/29): no new in-scope lead.
- Chosen: stale pages `homebrew/git` (last 2026-07-07, stopped at 2024-05-14) and `homebrew/curl` (last 2026-07-11, stopped at CVE-2025-0167), both carried as leads in the 2026-11-26 and 2026-11-29 log entries.
- Not taken: OpenSSL fixed releases (scheduled 2026-12-01) and Django 2026-12-02 security release; map after those dates.

## Homebrew formulae (homebrew-core master, read 2026-11-30)
- https://raw.githubusercontent.com/Homebrew/homebrew-core/master/Formula/g/git.rb (2.56.1; no patch blocks; NO_TCLTK=1, GUIs in git-gui; openssl@4 on Linux for imap-send)
- https://raw.githubusercontent.com/Homebrew/homebrew-core/master/Formula/g/git-gui.rb (2.56.1)
- https://raw.githubusercontent.com/Homebrew/homebrew-core/master/Formula/c/curl.rb (8.23.0; no patch blocks; keg_only :provided_by_macos; --with-ssl openssl@4, --with-default-ssl-backend=openssl, --with-libssh2, --with-ngtcp2, --with-nghttp3, --with-gssapi, macOS --with-apple-sectrust)
- https://formulae.brew.sh/api/formula/git.json — HTTP 403 (blocked)

## git sources
- Upstream rows reused from wiki/linux/git.md (2026-11-29 pass): git/git Documentation/RelNotes, CVEProject/cvelistV5 records, GitHub advisories. Sources listed in raw/advisory-review-20261129-0459/notes.md.
- https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2025/48xxx/CVE-2025-48384.json (re-read; description has no platform statement)

## curl sources
- https://raw.githubusercontent.com/curl/curl-www/master/docs/vuln.pm (78 advisories announced 2025-02-05 to 2026-10-14; none newer; 1 high, 17 medium, 60 low). Rows generated from this file; output matched wiki/linux/curl.md exactly.
- `git ls-remote --tags https://github.com/curl/curl` (release tags for first fixed version)
- https://raw.githubusercontent.com/curl/curl-www/master/docs/CVE-2024-2004.md (not affected >= 8.7.0)
- https://raw.githubusercontent.com/curl/curl-www/master/docs/CVE-2024-7264.md (affected to 8.9.0; not affected >= 8.9.1; vuln.pm: low, "ASN.1 date parser overread")
- https://raw.githubusercontent.com/curl/curl-www/master/docs/CVE-2023-38546.md
- https://raw.githubusercontent.com/curl/curl-www/master/docs/CVE-2025-0167.md

## Corrections
- homebrew/curl and linux/curl: CVE-2024-7264 Medium/UAF/8.9.0 -> Low/ASN.1 date parser overread/8.9.1; CVE-2024-2004 8.7.1 -> 8.7.0 (upstream first unaffected).
- homebrew/curl: CVE-2025-0167 Medium "WHOIS" -> Low netrc and default credential leak (linux/curl was already corrected 2026-11-26).
- homebrew/git: CVE-2024-32002 score 9.0 -> 9.1 (matches linux/git).
