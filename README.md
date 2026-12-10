# Sourcebound Chart

A single-case Skill for creating and editing scientific charts whose visible marks remain traceable to actual source cells. It supports bar, line, scatter, box, heatmap, and aligned multi-panel figures, plus source-preserving SVG style/label edits.

## Invocation

```sh
python3 run.py --case /input/case.json --out /app/output
python3 scaffold.py --case /input/case.json --out /app/work/graph.json
python3 run.py --case /input/case.json --out /app/output --graph /app/work/graph.json
```

The first invocation reads actual materials and produces an early result and a conservative table-mapping baseline. `scaffold.py` lists every parsed table, column and source ID and writes a reviewable graph draft; after native scientific review, set `extraction=agent_reviewed` (or pass `--reviewed`) and render with the third command. Each invocation processes exactly one case. The same graph drives the editable SVG, mappings, annotations, exports, and verification; no runtime network service or external API is used.

## Input support

- Inline row objects, arrays, delimited text, and Markdown tables.
- Local CSV, TSV, JSON, XLSX/XLSM, and text materials; legacy XLS is attempted through the available pandas reader.
- Original PDF text with page locators through `pdftotext` or pypdf; conservatively aligned text tables (two-plus-space columns) are recovered with original line quotes. Visual/OCR review remains with the native Agent when extraction is insufficient.
- Existing editable SVG for targeted source-preserving edits, using either element IDs or exact unique `target_text` when the source has no IDs. Raster images are registered but never interpreted from filenames; native visual readings require explicit source/page/region locators.

Every file/source receives a SHA-256, stable source ID, origin, and available version information. Table records preserve source row numbers and exact row quotes. Undeclared local attachments in the case directory are also discovered, excluding `case.json` and `task.md` as data sources.

## Reviewed graph and statistics

`graph.json` accepts a top-level `series` list or a `panels` list. For the common table-to-chart case, a compact series needs only `{name,table,x_column,column}`; optional `error_column`, `n_column`, `error_label` and `error_evidence` are carried through expansion. The engine expands every observation into an exact `{table,column,x_column,row}` locator and verifies the value against the original row quote. Explicit point rows remain available for filtered or irregular mappings. Matrix heatmaps may use a column header as x with `x_from_header=true`; a whole matrix row can likewise be declared compactly with `{table,row,x_from_header:true}`.

When no table exists, explicit points support two distinct native-observation modes. `reading=native_text` requires a resolvable source quote containing the x label and numeric y verbatim; error values must also be verbatim, and n requires an exact sourced `n = ...` statement. `reading=native_visual` requires a PDF/image source, page and panel/region locator; it preserves the reading as an estimate, emits real chart artifacts and source-locator reverse mappings, but always retains uncertainty and cannot be marked `complete`. Unverifiable values and ambiguous locators are rejected.

Raw repeated observations can be rendered as boxplots. The derived record specifies type-7 linear quantiles, Tukey 1.5×IQR fences, extreme-inlier whiskers, outliers, source rows, and n. Alternatively, five precomputed box statistics must each be bound to exact source columns.

Arithmetic means, sample SD (n−1), and SEM (SD/√n) are computed only for an explicit `aggregation`. No significance test, CI, or other statistic is selected automatically. SD/SEM additionally requires exact instruction/header evidence for its meaning. Derived marks retain formulas, all contributing source rows, input point IDs where applicable, and reverse source-cell indices.

Significance labels require an exact source quote, exact numbers, and exactly two source-mentioned targets. When the task requests significance, automatic mapping may transcribe a bracket only from a source line containing a verbatim p-expression and both plotted target labels; duplicates are collapsed and ambiguous lines are left for review. Direct error bars and sample sizes require explicit source columns. Axis labels, units, series names, and scientific annotations retain verbatim evidence. No missing values are silently converted to zero.

## Outputs

| File | Purpose |
|---|---|
| `figure.svg` | Layered editable vector source with text elements, stable IDs, and per-mark source descriptions |
| `figure.pdf`, `figure.png` | Real exports; PNG defaults to RGB 200 dpi and honors explicit DPI/color/format constraints |
| `graph.json`, `series.json` | Reviewed intermediate representation and normalized panel/series values |
| `data_map.json` | Mark → source-cell or native-observation mapping, derivation records, and source-locator → mark reverse index |
| `annotation_check.json` | Six checks for axes/units, scale/magnitude, legends, errors, significance, and sample sizes |
| `evidence.json` | Element-level source claims and verbatim locators |
| `materials.json`, `brief.json` | Parsed original materials, source hashes, task constraints, and requested export settings |
| `render_info.json` | Actual panel bounds, scales, palette checks, and rendering warnings |
| `reproduce.json` | Exact one-case command, implementation hash, source versions, export settings, and pipeline |
| `probe.json` | Actual runtime libraries, commands, and discovered CJK fonts; no environment secrets |
| `result.json` | Original contract fields at root plus status, artifacts, evidence, changes, missing information, and verification |

`result.json` distinguishes input parsing (`parse.status`) from task completion (`case_status`). Missing data and unsupported annotations are reported rather than hidden behind a visually complete figure. Automatic mapping records `mapping_confidence` and `mapping_basis`: a single-table mapping whose chart type or plotted columns are stated in the task, with no dropped cells and no ungenerated requested significance content, is `deterministic` and can complete on verification alone; multi-table or otherwise inferred mappings stay `heuristic` and require native review before `complete`.

## Export and fonts

PDF export attempts CairoSVG, rsvg-convert, LibreOffice, then PyMuPDF. PNG rendering attempts pdftoppm, PyMuPDF, then direct CairoSVG. The actual methods and failures are recorded. DPI metadata is normalized without changing pixels. EPS/TIFF and CMYK/grayscale are generated only through real converters. Fontconfig discovers requested and CJK fonts; PIL font metrics support label layout; substitutions and missing-glyph risks remain in verification.

## Dependencies and fallback

Python 3.10+ is required. Core parsing and SVG generation use the standard library. Optional readers/inspectors are openpyxl, pandas with an XLS engine, pypdf, and Pillow. Export support is discovered at runtime rather than assumed; available commands can include `pdftotext`, `pdftoppm`, `pdfinfo`, `pdffonts`, `libreoffice`, `rsvg-convert`, Ghostscript, and fontconfig. `probe.py` records the actual environment. No dependency is downloaded during a case run.

## Validation and scope

The verification step reparses the generated SVG, compares bar and point geometry with mapped values and axis scales, checks mark bounds, text bounds and IDs, independently recomputes derived statistics, resolves direct source cells, checks forward/reverse coverage, inspects annotations, and reads back PDF/PNG properties. A clean-directory mechanical check is also provided:

```sh
python3 check_pack.py .
python3 probe.py --out /tmp/sourcebound-probe
```

See `examples/README.md` for a runnable synthetic interface example. It is explicitly not an official test case or scientific result.

The Skill does not decide which statistical method is scientifically appropriate, infer missing experimental data, or treat a style-only SVG edit as a fresh audit of all original scientific content. Logarithmic scales require positive values. Visual-only source values require native review and explicit locators; unreadable values remain missing. Final scientific judgement stays with the Agent and evaluator.

## Reusable resources

- `schema/`: tolerant case, reviewed graph, and structured result schemas.
- `templates/chart.json`: publication layout, typography, and a color-vision-deficiency-safe categorical palette (Okabe–Ito with a supplemental neutral).
- `examples/`: synthetic minimum input, reviewed graph, and invocation.
- `scaffold.py`: parsed table/column inventory and reviewable graph-draft generator.
- `check_pack.py`: file-type, size, UTF-8/LF, frontmatter, symlink, and GitHub-link checks.
- `VALIDATION.md`: synthetic acceptance matrix, negative controls, actual export chain, and visual-review record.
