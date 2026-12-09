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

For another case, replace the source IDs, table columns, row numbers, quotes, scientific labels, chart type and export settings with values read from that case. Never reuse these synthetic values as scientific content.
