# Local validation record

This record concerns only synthetic development fixtures and the documented interface example. It does not contain official cases, prepared answers, hidden-test results, or an estimated competition score.

## Final pre-release matrix

All 31 end-to-end scenarios passed for the third candidate (22 passed for candidate 1 and 27 for candidate 2; this candidate adds native observations and ID-less SVG editing):

1. Reviewed example completed with real SVG/PDF/PNG and all six applicable annotation checks.
2. The automatic baseline now completes the fully sourced example: SD error bars, n and one verbatim `p = 0.01` bracket, with duplicate citations of the same bracket collapsed.
3. Missing `case_id` blocked rather than crashing or reporting success.
4. Missing `output_contract` blocked.
5. Source-value mismatches prevented an unsupported figure from being drawn.
6. Explicit arithmetic means and SEM matched independent source-row recomputation, including formulas and n.
7. Raw repeated observations produced source-mapped boxplots, quartiles, Tukey fences, whiskers, outliers, and n.
8. Header-indexed heatmap cells and the editable color scale passed source and geometry checks.
9. Aligned line/scatter multi-panel output passed numeric point-coordinate checks.
10. XLSX attachment parsing retained original Excel row numbers.
11. Source-preserving SVG edits retained unrelated IDs/layers and produced real previews without altering the original file.
12. Missing requested fonts produced a recorded discovered fallback.
13. Invalid DPI remained incomplete and used the documented safe default without claiming the invalid request was honored.
14. Chinese source labels rendered with a discovered CJK font and embedded-font inspection.
15. Malformed case JSON produced a controlled structured failure result.
16. Empty values were reported and omitted rather than imputed as zero.
17. Log10 line-chart geometry and ticks matched independent coordinate calculations.
18. A dynamic JSON Schema output contract was mirrored and validated at the result root.
19. Deliberate SVG geometry and data-map tampering were detected by independent checks.
20. Invalid SVG edit targets were handled with explicit missing information.
21. A completed result validated against `schema/result.schema.json`.
22. A compact `{table,x_column,column}` series expanded into exact per-cell evidence, preserved SD/n source columns, validated against the graph Schema, and completed.
23. `scaffold.py --reviewed` produced a draft that round-tripped to a complete reviewed example without hand-written point evidence.
24. A real PDF containing an aligned text table was recovered with original line quotes and plotted; blank lines inserted by `pdftotext -layout` no longer split the table.
25. Status boundary: an unambiguous single-table, task-specified mapping completed without a supplied graph, while a two-table ambiguous case stayed `incomplete` with a recorded heuristic-mapping reason.
26. Significance negative control: a source p-value line naming only one plotted target produced no bracket and kept the case `incomplete` rather than fabricating a comparison.
27. Native-text observations without a table completed after independent verbatim x/y checks and received source-locator reverse mappings.
28. Native-visual observations produced real SVG/PDF/PNG with sourced SD and exact caption n, passed locator/geometry/export checks, and correctly remained `incomplete` with an explicit estimate uncertainty.
29. Native observation negative controls rejected a y value absent from the quoted text and a visual reading without a region locator; neither produced a data mark.
30. ID-less SVG editing resolved exact unique `target_text`, assigned an ID only to the edited element, preserved unrelated content, and rejected an ambiguous duplicated target before editing.
31. The mechanical package check passed all file, size, encoding, frontmatter, symlink, and GitHub-link rules.

## Render and visual inspection

The local export chain used LibreOffice for SVG→PDF and pdftoppm for 200 dpi PDF→PNG. CairoSVG, rsvg-convert, and PyMuPDF remain conditional fallbacks whose availability is recorded by `probe.json` rather than assumed.

Actual PNGs for the reviewed bar chart, multi-panel chart, heatmap, raw-observation boxplots, source edit, and Chinese chart were inspected. This review exposed and led to fixes for single-series legend clipping, colorbar-title bounds, excessive bar/box widths, and point-marker extents at axis limits. The final verifier therefore includes text-canvas bounds and mark-bound checks in addition to source correctness. The third candidate's native-text bar chart, native-visual bar chart with SD/n, and ID-less SVG edit were also rendered and visually inspected; labels, error bars, sample-size captions, title replacement and recoloring were readable.

## Reproduce the packaged minimum

```sh
python3 check_pack.py .
python3 run.py --case examples/case.json --out /tmp/sourcebound-chart-auto
python3 run.py --case examples/case.json --out /tmp/sourcebound-chart-reviewed --graph examples/graph.json
python3 scaffold.py --case examples/case.json --out /tmp/sourcebound-chart-draft.json --reviewed
python3 run.py --case examples/case.json --out /tmp/sourcebound-chart-scaffolded --graph /tmp/sourcebound-chart-draft.json
```

Both the reviewed and the automatic example should finish with `case_status=complete` in the documented local environment, because the example's significance bracket is recoverable verbatim. Cases with ambiguous tables, missing values, or unrecoverable requested annotations remain `incomplete` with reasons. Export availability and fonts can differ by runtime; inspect `probe.json` and `result.json` rather than inferring success from file extensions.
