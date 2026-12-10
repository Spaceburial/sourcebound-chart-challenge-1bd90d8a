---
name: sourcebound-chart
description: Use when asked to create or edit a publication-ready scientific bar, line, scatter, box, heatmap, or multi-panel chart from source tables, papers, or editable SVG. Preserves cell-level mappings, validates annotations, and writes editable SVG plus real PDF/PNG and /app/output/result.json.
---

## Workflow
1. Read actual `/input/case.json`, `/input/task.md`, output constraints and all original materials. Never infer data, units, error meanings, sample sizes, or significance from filenames or domain labels.
2. Run `python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output` once. Read `materials.json`, `brief.json`, `probe.json`, and the early result. A `heuristic` mapping_confidence still requires your review; a `deterministic` one is verified against source cells but still benefits from a visual check.
3. Inspect original tables/PDF pages/SVG and the parsed source IDs. Use PDF rendering/OCR when extraction is insufficient. If printed text has values but no table, explicit points may use `evidence.reading=native_text` with a quote containing both x and y verbatim. If values exist only in a figure image, use `reading=native_visual` with source, page and panel/region; visual estimates always retain uncertainty and cannot be `complete`. Record unreadable content; never invent or silently digitize values.
4. Run `python3 /skills/weekly-skill/scaffold.py --case /input/case.json --out /app/work/graph.json` to list tables/columns and write a draft. Review and edit that draft; do not hand-write per-point evidence. Compact series accept `{name,table,x_column,column,error_column,n_column}` and expand to exact cell evidence automatically. Use `kind=chart`, top-level series or explicit `panels`; set task-specific title, canvas, font, formatting and exports. Use `extraction=agent_reviewed` only after reviewing the scientific mapping.
5. Explicit point rows, when needed, bind to `{evidence:{table,column,x_column,row}}`; `x/y` must equal those source cells. Bind series and non-generic axes to exact source quotes. For matrix heatmaps, set `x_from_header=true`. For boxplots, supply five source-bound statistics or raw repeated observations; raw quartiles use the recorded type-7/Tukey method.
6. Compute means only through an explicit `aggregation` object. Request `error=sd|sem` only when authorized and attach `error_evidence` containing that exact meaning. Direct errors need `error_column`; direct n needs `n_column`. Derived marks retain all input rows, formulas and n. Do not choose or add unrequested statistical tests.
7. Add significance only with exact text/number evidence and exactly two source-mentioned targets. Automatic mapping may already have transcribed a bracket from a verbatim p-value line naming both plotted targets; verify it instead of duplicating it. Use notes for other sourced labels. Keep n visible when requested. For source-preserving style/label edits, use `kind=edit`, the original `source_svg`, existing element IDs or exact unique `target_text` for ID-less SVG, and `operations`; ambiguous text targets are rejected. Rebuild through chart mode when data geometry changes.
8. Run `python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --graph /app/work/graph.json`. Do not manually edit SVG, data mappings or exports out of synchrony.
9. Inspect the rendered PNG/PDF, `data_map.json`, `annotation_check.json`, `render_info.json`, and `result.json`. Check scientific content, legend alignment, units/magnitude, error/sample-size captions, significance targets, clipping and overlaps. Revise the graph and rerun while budget permits.

## Validation
- Mirror `case_id` and every original `output_contract` key at the result root; validate declared types and real files. Keep `parse.status` separate from `case_status`.
- Every table-backed direct mark must match source table/column/row/x/y exactly; native-text observations recheck verbatim x/y/error/n, and native-visual observations recheck source/page/region. Every derived mark needs source rows, formula and method. Forward and reverse indices must cover all rendered marks.
- Reparse SVG: unique IDs, editable text/layers, one addressable element per mark, and bar geometry consistent with the mapped value and scale.
- Check all six annotation classes: axes/units, tick scale/magnitude, legend/series, errors, significance and n. Use `not_applicable` only when the corresponding source feature is absent.
- PDF must open with fonts inspected; PNG must be non-blank, match aspect and requested DPI; EPS/TIFF/color requests require real conversion and read-back.
- Only fully sourced content with passing critical checks may be `complete`; otherwise retain `incomplete`, `blocked`, or `failed` with exact reasons.

## Failure modes
| Symptom | Action |
|---|---|
| missing field/material | preserve `missing_information`; use blocked when no valid chart can be made |
| value or quote mismatch | correct the graph from the original source; never force a pass |
| ambiguous error/unit/n | omit the unsupported annotation, retain source data, and report why |
| font missing | select discovered CJK/metric-compatible fallback and record substitution |
| renderer missing | follow recorded CairoSVG → rsvg → LibreOffice → PyMuPDF fallback |
| export or geometry check fails | revise and rerun; do not claim complete |

## Budget
One case per invocation; at most 900 seconds and 64 model requests. Save the early result and improve the reviewed graph incrementally.
