# Advisory review 20261210-0502 (UTC)

Packages: dotnet/System.Text.Json (update), python/django-cms (new).

## Sources consulted
- CISA KEV: https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json (catalog 2026.12.08; additions since 2026-12-03: Microsoft Exchange, Azure APIM, PingIDM x2, Acronis; none in KB scope)
- WebSearch "open source security advisory December 2026 vulnerability fixed release" (returned undated IBM bulletins only)
- github/advisory-database sparse clone (git clone --depth 1 --filter=blob:none --sparse https://github.com/github/advisory-database), HEAD 2026-12-10T03:37:06Z, advisories/github-reviewed/2017-2026
- System.Text.Json GHSA records:
  - https://github.com/advisories/GHSA-hh2w-p6rv-4g7w
  - https://github.com/advisories/GHSA-8g4q-xg66-9fp4
  - https://github.com/advisories/GHSA-cpw3-h88j-9f6x (CVE-2026-120796; announcement https://github.com/dotnet/announcements/issues/499)
  - https://github.com/advisories/GHSA-jhxf-6qff-p2jg (CVE-2026-128145; https://github.com/dotnet/runtime/security/advisories/GHSA-jhxf-6qff-p2jg, https://github.com/dotnet/announcements/issues/527, https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128145)
  - Other 2026-12-10 .NET records reviewed but not naming System.Text.Json: GHSA-f3q6-ghr7-mw27 (CVE-2026-133293), GHSA-7r29-2rcm-vc52, GHSA-c35g-x539-955v, GHSA-ffhp-5cmr-mj35, GHSA-rqwp-67g9-2w53, GHSA-v6gj-8rrw-2vg5, GHSA-xvjv-g278-r2pg, GHSA-8r59-977p-9r4v, GHSA-8965-ccpx-x224, GHSA-33rp-vg57-m8mm, GHSA-47j5-f64q-w7xc, GHSA-47mj-p88x-hjwc, GHSA-r8j6-g85r-97q8, GHSA-vq9m-jrff-ch65
- https://api.nuget.org/v3-flatcontainer/system.text.json/index.json (10.0.16 and 11.0.1 published)
- django-cms GHSA records (21): GHSA-2pqc-gv8q-pvqv, GHSA-hx7c-qpfq-xcrp, GHSA-gv5h-5655-h4mv, GHSA-4xfr-4p46-gc6p, GHSA-vgxm-h9gx-h9w7, GHSA-8jj7-4v57-frf5, GHSA-fwjf-m4qw-9f2x, GHSA-6x92-6vx4-5fwr, GHSA-8qj2-c6q4-f399, GHSA-hvq6-2r72-p2x7, GHSA-vwcw-r26r-22cc, GHSA-x6qc-fv74-f8r2, GHSA-8rrx-5c4m-whxc, GHSA-79vf-xh44-8cpm, GHSA-cx9c-3cc5-gg94, GHSA-g52p-phr3-hvx9, GHSA-976q-w6ch-6w82, GHSA-ppqv-h89f-6q9p, GHSA-7fqg-chmv-c89g, GHSA-mgv8-5r6j-2gjq, GHSA-m7hp-ffpv-6jhv (each at https://github.com/advisories/<id>, read from the clone)
- https://pypi.org/pypi/django-cms/json (latest 5.1.3 2026-09-23; 5.0.13 2026-09-24; 4.1.11 and 3.11.11 2026-05-05)
- https://raw.githubusercontent.com/django-cms/django-cms/main/SECURITY.md

## Not fetched
- pypistats.org and NuGet download stats (not attempted / blocked per CLAUDE.md)
