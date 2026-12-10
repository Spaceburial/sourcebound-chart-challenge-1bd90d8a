# Minimal synthetic example

This is an **interface example only**, not an official case, not experimental evidence, and not a prepared evaluation answer. `case.json` supplies two deliberately synthetic response values, their SD and sample sizes, and a source sentence containing the displayed significance annotation.

Run the deterministic table-mapping baseline:

```sh
python3 run.py --case examples/case.json --out /tmp/sourcebound-chart-example
```

Run the source-reviewed intermediate representation:

```sh
python3 run.py --case examples/case.json --out /tmp/sourcebound-chart-reviewed --graph examples/graph.json
```

The second command demonstrates the intended Agent workflow. It writes editable `figure.svg`, actual `figure.pdf` and `figure.png`, `graph.json`, `series.json`, `data_map.json`, `annotation_check.json`, `evidence.json`, `render_info.json`, `reproduce.json`, and `result.json`. The `value_format` of `.1f` controls only displayed labels; source and mapping values remain unchanged.

For a straightforward table, the reviewed graph does not need hand-written point rows. The equivalent compact series is:

```json
{"kind":"chart","extraction":"agent_reviewed","title":"Synthetic response by group","chart_type":"bar",
 "series":[{"table":"example_results","x_column":"Group","column":"Response (%)","error_column":"Response_SD","n_column":"Response_n","error_label":"SD","error_evidence":{"source":"example_results","row":1,"quote":"Group,Response (%),Response_SD,Response_n"}}]}
```

`scaffold.py --case examples/case.json --out /tmp/draft.json` prints the available table/column IDs and writes a starting draft; add `--reviewed` only after actually checking the scientific mapping. The snippet above illustrates compact series only — this example's task also requests a significance label, so a task-faithful reviewed graph should keep the sourced annotation from `examples/graph.json`. The automatic baseline can transcribe that bracket itself when the source line contains a verbatim p-value and both plotted targets.

For another case, replace the source IDs, table columns, row numbers, quotes, scientific labels, chart type and export settings with values read from that case. Never reuse these synthetic values as scientific content.
