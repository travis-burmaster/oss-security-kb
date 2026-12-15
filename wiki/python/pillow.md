# pillow (python)

**Registry:** PyPI
**Weekly Downloads:** unknown (as of 2026-12-15; pypistats.org unreachable from this environment)
**Repository:** https://github.com/python-pillow/Pillow
**Security Contact:** https://github.com/python-pillow/Pillow/security/advisories
**Disclosure Policy:** https://github.com/python-pillow/Pillow/security/policy
**Current Status:** advisory-mapped

## Audit History

| Date | Auditor | Scope | Methodology | Findings | Source |
|------|---------|-------|-------------|----------|--------|
| 2026-12-15 | Claude Code advisory-review pass | 2026 GitHub-reviewed advisories not yet on this page | manual mapping of GHSA records and upstream Pillow advisories | 57 added: 1 fixed in 12.2.0, 13 fixed in 12.3.0 (2026-07-20 batch), 43 fixed in 13.0.0 (2026-10-20 to 2026-11-12); 5 Critical, 34 High, 18 Moderate | https://github.com/python-pillow/Pillow/security/advisories |
| 2026-05-08 | OpenClaw recurring review | package advisory history | manual | 66 unique-ish public Pillow vulnerability records normalized from 118 OSV rows, including duplicate GHSA / PYSEC / Bitnami aliases and OSS-Fuzz records; representative high-signal records mapped below | https://osv.dev/list?ecosystem=PyPI&q=pillow |

## Known Vulnerabilities

| CVE / Issue | Severity | Description | Fixed in | Source |
|-------------|----------|-------------|----------|--------|
| CVE-2026-112393 / GHSA-332p-7hrc-92wf | Critical | Heap buffer overflow in _tiffWriteProc when saving TIFF to BytesIO. Affects 2.0.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-332p-7hrc-92wf |
| CVE-2026-112398 / GHSA-5x8w-8jj5-q52h | Critical | Heap buffer overflow in FlashPix (FPX) JPEG decoding leads to code execution. GHSA published 2026-10-23. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-5x8w-8jj5-q52h |
| CVE-2026-112403 / GHSA-8g5g-8vmr-9782 | Critical | Heap buffer overflow in ImagingJpegDecode. GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-8g5g-8vmr-9782 |
| CVE-2026-96639 / GHSA-v9pv-5gc8-w2m6 | Critical | Multi-frame loaders can reuse stale native image storage after mode transitions. Affects 11.0.0 and later; GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-v9pv-5gc8-w2m6 |
| CVE-2026-112900 / GHSA-w889-685w-c8fh | Critical | Argument Injection in Ghostscript call, potentially leading into RCE. Affects 2.6.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-w889-685w-c8fh |
| CVE-2026-112390 / GHSA-22hg-r758-rrw9 | High | Infinite loop in MIC n_frames when the embedded TIFF. Affects 7.2.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-22hg-r758-rrw9 |
| CVE-2026-112392 / GHSA-27h8-gf7j-v5hc | High | NULL dereference in ImagingExpand via rank filters on zero-size images. GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-27h8-gf7j-v5hc |
| CVE-2026-96642 / GHSA-3j72-p6qg-6xp7 | High | TarIO negative size field causes infinite CPU-spin loop. GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-3j72-p6qg-6xp7 |
| CVE-2026-112397 / GHSA-58r4-6rv3-gfh8 | High | Out-of-bounds access in _imagingmorph on a zero-width image. GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-58r4-6rv3-gfh8 |
| CVE-2026-112399 / GHSA-5xm2-6676-qcp9 | High | APNG background disposal allocates full canvas before decompression bomb check. Affects 8.1.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-5xm2-6676-qcp9 |
| CVE-2026-112400 / GHSA-65qm-jvmh-6pqg | High | GIF seek keeps rejected size after DecompressionBombError, allowing DoS. Affects 9.2.0 and later; GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-65qm-jvmh-6pqg |
| GHSA-78g4-xqwv-q3g8 (no CVE) | High | Bundled libopenjp2 2.5.4 in all wheels since 11.1.0 carries OSV-2025-219 heap-buffer-overflow write reachable from Image.open().load(). Affects 11.1.0 and later; GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-78g4-xqwv-q3g8 |
| CVE-2026-112402 / GHSA-7mwm-ghpf-9vrm | High | Double free in ImagingScaleAffine on calloc failure via Image.transform. GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-7mwm-ghpf-9vrm |
| CVE-2026-96644 / GHSA-9v9v-9qvf-h2hj | High | Heap over-read in WMF/EMF rendering via 16-bit dimension truncation (Windows builds). GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-9v9v-9qvf-h2hj |
| CVE-2026-112404 / GHSA-c6hw-5grf-ff96 | High | OOB read in TiffDecode.c tile and RGBA paths leaks heap memory into pixels. Affects 8.1.0 and later; GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-c6hw-5grf-ff96 |
| CVE-2026-112405 / GHSA-cp9v-662q-vvx9 | High | NULL pointer dereference in Image.merge via an unvalidated band 0. Affects 12.0.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-cp9v-662q-vvx9 |
| CVE-2026-112406 / GHSA-f2g6-542v-9j58 | High | Infinite loop in PdfParser.rewrite_pages on page tree Parent cycle. Affects 5.1.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-f2g6-542v-9j58 |
| CVE-2026-96643 / GHSA-g4qv-2jxx-769h | High | PNG eXIf chunk makes EXIF parsing run in quadratic time. Affects 11.0.0 and later; GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-g4qv-2jxx-769h |
| CVE-2026-96778 / GHSA-g7cr-3p24-7wf7 | High | Heap buffer overflow writing JPEG comment after ICC profile fills buffer. Affects 9.4.0 and later; GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-g7cr-3p24-7wf7 |
| CVE-2026-96637 / GHSA-g842-9rc4-69pw | High | Decompression bomb check bypass in SpiderImagePlugin.seek() leads to unbounded allocation DoS. GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-g842-9rc4-69pw |
| CVE-2026-112892 / GHSA-gg2r-wvfm-q9rx | High | MSP RLE decoder expands a tiny file into unbounded memory. Affects 4.1.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-gg2r-wvfm-q9rx |
| CVE-2026-112893 / GHSA-j4m9-6w36-pw47 | High | Invalid free in FreeType glyph rendering when a stroker is active. Affects 10.0.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-j4m9-6w36-pw47 |
| CVE-2026-112894 / GHSA-jg86-v3jv-hrpm | High | Quadratic-time DoS in PDF save_all (PdfParser.next_object_id). Affects 5.1.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-jg86-v3jv-hrpm |
| CVE-2026-96640 / GHSA-mrfp-p49p-3hf2 | High | PDF append accepts malformed shared page-tree DAG causing resource exhaustion. Affects 5.1.0 and later; GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-mrfp-p49p-3hf2 |
| CVE-2026-112895 / GHSA-p4wg-p73j-c528 | High | Unbounded recursion parsing a PDF page tree or trailer chain (incomplete fix for CVE-2026-42310). Affects 5.1.0 and later; GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-p4wg-p73j-c528 |
| CVE-2026-112896 / GHSA-pchr-8j38-3x4p | High | TIFF encoder ColorMap plane-size mismatch causes a heap out-of-bounds read. GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-pchr-8j38-3x4p |
| CVE-2026-112897 / GHSA-q45j-58j2-45rg | High | TiffDecode returns uninitialized memory as pixels for short JPEG strips. Affects 5.3.0 and later; GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-q45j-58j2-45rg |
| CVE-2026-128067 / GHSA-xcvg-w56q-r89m | High | Heap buffer overflow saving TIFF with libtiff when tags override image size. GHSA published 2026-11-12. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-xcvg-w56q-r89m |
| CVE-2026-112902 / GHSA-xvh5-g6gv-559v | High | Memory disclosure and segfault in libtiff encoder via crafted TIFF tags. Affects 5.4.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-xvh5-g6gv-559v |
| CVE-2026-96638 / GHSA-24rc-8hj2-v98c | Moderate | BMP RLE decoder memory-amplification DoS via unbounded delta escape / absolute mode. Affects 9.1.0 and later; GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-24rc-8hj2-v98c |
| CVE-2026-112391 / GHSA-254f-3936-288h | Moderate | PdfParser can recurse without limit in get_value() and linearize_page_tree(). Affects 5.1.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-254f-3936-288h |
| CVE-2026-112394 / GHSA-4558-3h8r-v8xp | Moderate | P;2L and P;4L decoders may read 1 to 3 bytes past the passed buffer size. GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-4558-3h8r-v8xp |
| CVE-2026-112395 / GHSA-462x-pgg6-55fp | Moderate | Tiled-TIFF decoder reads past tile buffer in copy4 (Unpack.c:1290). Affects 8.2.0 and later; GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-462x-pgg6-55fp |
| CVE-2026-96641 / GHSA-4rm8-3hmm-39fg | Moderate | Reachable undefined behavior in native integer operations, potentially leading to denial of service or logic integrity compromise. GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-4rm8-3hmm-39fg |
| CVE-2026-112396 / GHSA-4rr5-89j8-mwwm | Moderate | Heap use-after-free when encoding TIFF to an in-memory buffer. Affects 11.3.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-4rr5-89j8-mwwm |
| CVE-2026-114501 / GHSA-654x-cwwv-5j9c | Moderate | Arrow export leaks stale heap memory when PILLOW_ALIGNMENT > 1. Affects 11.2.1 and later; GHSA published 2026-10-23. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-654x-cwwv-5j9c |
| CVE-2026-112401 / GHSA-74r2-7ff9-mjj2 | Moderate | Quadratic GIF comment concatenation allows DoS in Image.open(). Affects 5.4.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-74r2-7ff9-mjj2 |
| CVE-2026-112891 / GHSA-fc9g-5qg7-mf45 | Moderate | Quadratic GIF comment copying during save. Affects 9.2.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-fc9g-5qg7-mf45 |
| CVE-2026-96636 / GHSA-p8hx-v2p6-rp84 | Moderate | Decompression-bomb protection bypass via multi-frame seek() in MPO and DCX (MpoImageFile.seek / DcxImageFile.seek). GHSA published 2026-10-22. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-p8hx-v2p6-rp84 |
| CVE-2026-112898 / GHSA-rfgq-q3w2-pmv2 | Moderate | Image.quantize() with empty palette leaks uninitialized stack memory. Affects 9.1.0 and later; GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-rfgq-q3w2-pmv2 |
| CVE-2026-112899 / GHSA-vx6w-vv9f-6gvg | Moderate | EPS load(scale) lets Ghostscript render past the decompression bomb limit. Affects 2.3.0 and later; GHSA published 2026-10-20. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-vx6w-vv9f-6gvg |
| CVE-2026-128066 / GHSA-wqgw-9xfh-qf2g | Moderate | Memory DoS in TIFF and EXIF IFD parsing via overlapping tag data. GHSA published 2026-11-12. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-wqgw-9xfh-qf2g |
| CVE-2026-112901 / GHSA-xgh8-jp6q-p5x8 | Moderate | ReDoS in XbmImagePlugin: 512-byte file stalls Image.open() for minutes. GHSA published 2026-10-21. | 13.0.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-xgh8-jp6q-p5x8 |
| CVE-2026-55379 / GHSA-45hq-cxwh-f6vc | High | `BdfFontFile`: `Image.new()` called without `_decompression_bomb_check()` — bomb protection bypass via font loading. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-45hq-cxwh-f6vc |
| CVE-2026-54060 / GHSA-5x94-69rx-g8h2 | High | `FontFile.compile()`: `Image.new()` called without `_decompression_bomb_check()`. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-5x94-69rx-g8h2 |
| CVE-2026-54058 / GHSA-62p4-gmf7-7g93 | High | Out-of-bounds read via attacker-controlled row stride on Pillow's mmap path (McIdas AREA files). GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-62p4-gmf7-7g93 |
| CVE-2026-59199 / GHSA-6r8x-57c9-28j4 | High | Heap out-of-bounds write `Image.paste()` / `Image.crop()` via signed coordinate overflow. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-6r8x-57c9-28j4 |
| CVE-2026-54059 / GHSA-8v84-f9pq-wr9x | High | `PcfFontFile._load_bitmaps()`: `Image.frombytes()` called without `_decompression_bomb_check()` — bomb protection bypass via PCF font loading. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-8v84-f9pq-wr9x |
| CVE-2026-59205 / GHSA-9hw9-ch79-4vh6 | High | Controlled heap out-of-bounds write in Pillow `ImageCmsTransform.apply()` via output mode mismatch. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-9hw9-ch79-4vh6 |
| CVE-2026-59200 / GHSA-jjj6-mw9f-p565 | High | Decompression Bomb DoS via PdfParser.PdfStream.decode(). Affects 5.1.0 and later; GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-jjj6-mw9f-p565 |
| CVE-2026-55380 / GHSA-phj9-mv4w-65pm | High | `GdImageFile._open()`: image dimensions accepted without `_decompression_bomb_check()`. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-phj9-mv4w-65pm |
| CVE-2026-59204 / GHSA-vjc4-5qp5-m44j | High | JPEG2000 tiled decode retains a growing scratch buffer and can be used for denial of service. Affects 8.2.0 and later; GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-vjc4-5qp5-m44j |
| CVE-2026-59197 / GHSA-xj96-63gp-2gmr | High | Heap out-of-bounds write in `ImageFilter.RankFilter` via integer overflow in `ImagingExpand`. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-xj96-63gp-2gmr |
| CVE-2026-55798 / GHSA-4x4j-2g7c-83w6 | Moderate | WindowsViewer.get_command() OS command injection via unescaped shell path. GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-4x4j-2g7c-83w6 |
| CVE-2026-59198 / GHSA-fj7v-r99m-22gq | Moderate | TGA RLE encoder can serialize up to ~57 KB of adjacent heap data into generated images. Affects 5.2.0 and later; GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-fj7v-r99m-22gq |
| CVE-2026-59203 / GHSA-pg7v-jwj7-p798 | Moderate | EpsImagePlugin negative %%BeginBinary byte count causes infinite loop denial of service. Affects 12.0.0 and later; GHSA published 2026-07-20. | 12.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-pg7v-jwj7-p798 |
| CVE-2026-42309 / GHSA-5xmw-vc9v-4wf2 | Moderate | Heap buffer overflow in ImageDraw with nested list coordinates. Affects 11.2.1 and later; GHSA published 2026-05-04. | 12.2.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-5xmw-vc9v-4wf2 |
| CVE-2026-42311 / GHSA-pwv6-vv43-88gr | High | Follow-on PSD tile-extent bounds issue: the CVE-2026-25990 checks used integer-overflow-prone extent arithmetic, allowing crafted PSD dimensions to bypass the earlier bounds checks and reach out-of-bounds writes in decode / encode paths. | 12.2.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-pwv6-vv43-88gr |
| CVE-2026-40192 / GHSA-whj4-6x5x-4v2j | High | FITS decoder decompression-bomb issue: GZIP-compressed FITS input could trigger unbounded memory consumption because Pillow did not limit the amount of compressed data read for the image. | 12.2.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-whj4-6x5x-4v2j |
| CVE-2026-42310 / GHSA-r73j-pqj5-w3x7 | Moderate | PDF parser denial of service: cyclic `Prev` trailer offsets could make the parser loop indefinitely while reading cross-reference sections. | 12.2.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-r73j-pqj5-w3x7 |
| CVE-2026-42308 / GHSA-wjx4-4jcj-g98j | Moderate | Font processing integer overflow when accumulating very large glyph advances. | 12.2.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-wjx4-4jcj-g98j |
| CVE-2026-25990 / GHSA-cfh3-3jmp-rvhc | High | PSD image loading could trigger an out-of-bounds write; the upstream advisory recommends using `Image.open(..., formats=...)` to exclude PSD where upgrading is not immediately possible. | 12.1.1 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-cfh3-3jmp-rvhc |
| CVE-2025-48379 / GHSA-xg8h-j46f-w952 / PYSEC-2025-61 | High | DDS BCn encoding heap buffer overflow introduced with the 11.2.0 feature: saving sufficiently large untrusted data as compressed DDS could write past the available buffer. | 11.3.0 | https://github.com/python-pillow/Pillow/security/advisories/GHSA-xg8h-j46f-w952 |
| CVE-2024-28219 / GHSA-44wm-f244-xhp3 | High | Buffer overflow in `_imagingcms.c` where `strcpy` was used instead of bounded copying. | 10.3.0 | https://github.com/advisories/GHSA-44wm-f244-xhp3 |
| CVE-2023-50447 / GHSA-3f63-hfp8-52jq | Critical | `PIL.ImageMath.eval` arbitrary code execution through the `environment` parameter; distinct from the earlier expression-parameter issue tracked as CVE-2022-22817. | 10.2.0 | https://github.com/advisories/GHSA-3f63-hfp8-52jq |
| CVE-2023-44271 / GHSA-8ghj-p4vj-mr35 / PYSEC-2023-227 | High | ImageFont / ImageDraw `textlength` handling could allocate memory uncontrollably for long text, causing denial of service. | 10.0.0 | https://github.com/advisories/GHSA-8ghj-p4vj-mr35 |
| CVE-2022-22817 / GHSA-8vj2-vxx3-667w / PYSEC-2022-10 | Critical | `PIL.ImageMath.eval` expression handling allowed arbitrary expression evaluation; 9.0.0 restricted top-level builtins and 9.0.1 also restricted builtins reachable through lambda expressions. | 9.0.1 | https://github.com/advisories/GHSA-8vj2-vxx3-667w |
| CVE-2022-24303 / GHSA-9j59-75qj-795w / PYSEC-2022-168 | High | Temporary pathname handling could allow file deletion / path traversal behavior when spaces in temporary paths were mishandled. | 9.0.1 | https://github.com/advisories/GHSA-9j59-75qj-795w |
| CVE-2021-34552 / GHSA-7534-mm45-c74v / PYSEC-2021-331 | Critical | Buffer overflow in `Convert.c` when controlled parameters reached image conversion code. | 8.3.0 | https://github.com/advisories/GHSA-7534-mm45-c74v |
| CVE-2021-23437 / GHSA-98vv-pw6r-q6q4 / PYSEC-2021-317 | High | `getrgb` regular-expression denial of service in versions before 8.3.2. | 8.3.2 | https://github.com/advisories/GHSA-98vv-pw6r-q6q4 |
| CVE-2014-3007 / GHSA-8m9x-pxwq-j236 / PYSEC-2014-87 | Critical | Legacy PIL / Pillow command-injection issue around shell metacharacters in image-helper paths related to the temporary-file handling lineage. | 2.5.0 | https://github.com/advisories/GHSA-8m9x-pxwq-j236 |
| CVE-2014-1932 / GHSA-x895-2wrm-hvp7 / PYSEC-2014-22 | High | Legacy temporary-file symlink attack in image helper paths, allowing local overwrite / information disclosure via unsafe temporary-file creation. | 2.3.1 | https://github.com/advisories/GHSA-x895-2wrm-hvp7 |

*Full public advisory query: https://osv.dev/list?ecosystem=PyPI&q=pillow*

## Security Posture Notes

- Pillow is a high-value parser boundary: applications often pass attacker-controlled images through C-backed decoders, encoders, font code, PDF/FITS helpers, and optional external-library integrations.
- The public record is dense. OSV returned 118 rows in this pass, but that includes duplicate aliases for the same CVEs, Bitnami mirrors, PYSEC records, and OSS-Fuzz records. Treat the table above as representative, not exhaustive.
- Recurrent bug classes are image-format memory corruption, integer-overflow-derived bounds mistakes, decompression / allocation denial of service, and historically dangerous helper APIs such as `ImageMath.eval` and temporary-file / external-helper paths.
- Recent 2025-2026 advisories show active maintenance and coordinated GitHub Security Advisory use, but they also show that new decoder / encoder features can introduce fresh C-memory-safety issues.
- 2026-12-15 update: GitHub published 57 more reviewed Pillow advisories between 2026-05-04 and 2026-11-12. 13 shipped with 12.3.0 (released 2026-07-01, advisories public 2026-07-20): decompression-bomb check bypasses in font loaders (BDF, PCF, `FontFile.compile`), GD and PDF streams, heap writes in `Image.paste()` / `crop()`, `RankFilter` and `ImageCmsTransform.apply()`, and a `WindowsViewer` command injection. 43 shipped with 13.0.0 (released 2026-10-16, advisories public 2026-10-20 onward), including 5 Critical: a TIFF-to-`BytesIO` heap overflow (CVE-2026-112393), FlashPix JPEG and `ImagingJpegDecode` heap overflows (CVE-2026-112398, CVE-2026-112403), stale native storage reuse in multi-frame loaders (CVE-2026-96639) and Ghostscript argument injection in EPS handling (CVE-2026-112900). GHSA-78g4-xqwv-q3g8 (no CVE) covers the bundled libopenjp2 2.5.4 shipped in wheels from 11.1.0. 13.0.0 is the only release that clears every mapped advisory; there are no 12.x backports for the 13.0.0 batch. None of the records is on the CISA KEV catalog (2026.12.11).
- With Ghostscript installed, EPS input remains a high-risk path (CVE-2026-112900, CVE-2026-112899). Services that do not need EPS, PDF, FPX or TIFF should exclude them with `Image.open(..., formats=...)`.
- For services processing untrusted uploads, version freshness is necessary but not sufficient. Restrict accepted formats with `Image.open(..., formats=...)`, enforce file-size / pixel-count / CPU / memory limits outside Pillow, and isolate image processing where feasible.

## Dependencies of Note

- Pillow can use external image libraries depending on build and wheel/platform choices, including libjpeg, zlib, libtiff, libwebp, openjpeg, littlecms, freetype, and imagequant-style optional components. Review bundled or system-library exposure separately for distribution-specific risk.
- Web applications that accept uploads should also review their framework upload limits and storage paths; Pillow advisories often become exploitable only when upstream request handling allows large or attacker-controlled image bodies.

## Open Questions

- Should the KB split Pillow's advisory history into a dedicated parser-family page covering image decoders, external libraries, and upload isolation patterns?
- Which downstream packages make Pillow reachable on attacker-controlled input by default and deserve cross-links from this page?
- Are distro package backports for recent 12.x-era fixes easy to track, or should distro-specific Pillow pages be added later?

## Related Pages

- [[python/django]]
- [[python/flask]]
- [[python/aiohttp]]
- [[python/index]]

---
*Last updated: 2026-12-15 | Sources: 57 2026 GitHub-reviewed advisory records (github/advisory-database) and their upstream Pillow advisories, PyPI release metadata, CISA KEV catalog 2026.12.11, plus the 2026-05-08 sources: OSV package query and vulnerability details, GitHub Advisory Database records, public CVE / NVD records, upstream Pillow GitHub Security Advisories, Pillow release notes, and local proxy synthesis used as a drafting aid only after manual evidence review.*
