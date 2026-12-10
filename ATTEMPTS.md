# Attempts — challenge-1bd90d8a

The user authorized exactly three scored submissions. Every submission follows: public GitHub update → anonymous-access verification → local preflight and clean-extraction rehearsal → Playground dry-run → formal submit → record the returned evidence. No outcome is estimated.

## Attempt 1 (scored, final)

- Attempt ID: **152671**; job 122915; status `scored`; outcome `partial`.
- **Score: 71.3333 / 100** (`harbor_score`, `scoreIsFinal=true`, `harbor_replay_executed=1`, `trace_factor=1`).
- Returned summary: "Received and graded in full. Solid — refine for a more complete and rigorous solution."
- Bundle SHA-256: `cdd719ed18aa55666b978cf3c08fe5f4c7f08af26ffaaf65c1c662a4dd6fceeb` (767,198 bytes, 86 entries, 24 output files).
- GitHub: `https://github.com/Spaceburial/sourcebound-chart-challenge-1bd90d8a` (public; 24 files byte-verified; anonymous repo page and raw SKILL.md returned HTTP 200).
- Local evidence: 22/22 synthetic scenarios; clean ZIP extraction with executable `run.py`, valid raw-graph and result Schemas, 31 result checks and real SVG/PDF/200 dpi PNG.
- Submission incident and resolution: the first upload failed with `Invalid character in header content ["Authorization"]` because the provided token line ended with a carriage return. The CLI had already created record 152671, so the same bundle was re-uploaded to that same record after stripping CR/LF; no second attempt was created.
- Diagnostics limit: `playground attempt logs` is restricted to the challenge owner/collaborators, so no per-case breakdown, execLog or probe.json was retrievable. `generated_skill.status=unavailable (not_authorized)`, which is expected below the 90-point skill-generation threshold.

## Attempt 2 (scored, final)

- Attempt ID: **153028**; job 123271; status `scored`; outcome `partial`.
- **Score: 76.6667 / 100** (`harbor_score`, `scoreIsFinal=true`, `harbor_replay_executed=1`, `trace_factor=1`), an increase of 5.3334 points over attempt 1.
- Returned summary: "Received and graded in full. Solid — refine for a more complete and rigorous solution."
- Bundle SHA-256: `13714fe86e3c6210052ad2eb7b9f52b4aa3a4b38c60e8abf68cda80ebf347e62` (831,048 bytes, 89 entries, 25 output files including `scaffold.py`).
- Trace: 19/19 conversation-record events accepted by `playground trace validate`; dry-run completed before the formal call.
- GitHub update preceded submission: 25 files byte-verified, main commit `20fa134a2e3e99297d27d5f0a81226f381c044bd`; anonymous repository API/page returned 200 and anonymously fetched `SKILL.md`, `scaffold.py`, `ATTEMPTS.md` matched local bytes. `raw.githubusercontent.com` was unreachable from this network, so anonymous verification used the Contents API.
- Diagnostics limit is unchanged: the platform exposes no per-case breakdown or execLog to this account. The third candidate therefore addresses specific remaining capability gaps rather than claiming confirmed hidden-case causes.

## Second candidate (changes made after attempt 1)

- Compact series declaration: `{name,table,x_column,column,error_column,n_column}` expands into exact per-cell evidence, so the runtime Agent no longer hand-writes one evidence object per observation. Explicit rows and aggregations are unchanged.
- `scaffold.py` lists parsed tables, columns and source IDs and writes a reviewable graph draft; `--reviewed` records that the native Agent checked the mapping.
- Aligned text tables in PDF/plain text (`pdftotext -layout`, two-plus-space columns) are recovered with original line quotes; blank lines between rows no longer split a table.
- Status now reflects whether automatic mapping actually guessed: single-table, task-specified mappings with no dropped cells and no ungenerated requested annotations are `deterministic`; multi-table or inferred mappings stay `heuristic` and cannot be `complete` without native review.
- Significance brackets can be transcribed automatically only from a verbatim p-expression whose source line names both plotted targets; duplicate citations collapse and ambiguous lines still block completion.
- Local evidence: 27/27 synthetic scenarios, including compact-series Schema validation, scaffold round trip, real-PDF table recovery, the deterministic/heuristic boundary and a significance negative control.

## Attempt 3 (submitted, awaiting score)

- Attempt ID: **153202**; job 123445; platform state at submission: `queued`. This is the third and final authorized scored submission.
- Bundle SHA-256: `e06bcbd64f2b7650c4e027b44b248093fe1c3b8be89088267f3f9faf339e155f` (875,430 bytes, 89 entries, 25 output files).
- Trace: 18/18 conversation-record events accepted; dry-run succeeded. Immediately before submission, the platform attempt list contained exactly 152671 and 153028.
- GitHub update preceded submission: 25 files byte-verified, main commit `cae644fb5392175eef6b369b4ae283a9dbd2e9de`; anonymous repository API/page returned 200 and all 11 changed files anonymously matched local bytes.
- Final local evidence: 31/31 synthetic scenarios and a clean-install rehearsal of five key paths. Automatic, scaffold-reviewed, native-text and ID-less-edit cases completed; native-visual delivered full artifacts with explicit estimate uncertainty and no verification failures.
- The final score and returned comments will be appended when available. No further scored attempt will be created.

## Third candidate (changes made after attempt 2)

- Native observations cover sources without machine-readable tables. `reading=native_text` requires a source quote containing both x and y verbatim and can pass full verification. `reading=native_visual` requires source/page/region, supports separately sourced error meaning and exact caption n, and always retains an estimate uncertainty and non-complete status.
- Observation marks receive stable SVG IDs and source-locator reverse indices. Independent verification rechecks native-text x/y/error/n and visual source/page/region locators; invalid values or unlocated visual readings are rejected.
- Source-preserving edits now accept an exact unique `target_text` when an original SVG has no IDs. Only the edited element receives a stable ID; ambiguous duplicate text is rejected. Safe style attributes also cover font weight and common stroke styling.
- Generic “no readable table” blocking no longer discards usable text/image materials when a native observation graph is supplied.
- Local evidence: 31/31 synthetic scenarios, adding native-text completion, visual-reading artifact delivery with honest uncertainty, two observation negative controls, and ID-less SVG editing with an ambiguity negative control. Actual PNGs for all three new paths were inspected.
