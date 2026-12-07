# License notes

A **license** states how other people may copy, change, and redistribute a
file. Files written by the ReproBoundary team are released under two licenses:

| Material | License | File |
| --- | --- | --- |
| Code: `pipeline.py`, `verify_release.py`, and the `.py` / `.sh` helpers and wrappers written for ReproBoundary under `evaluators/tasks/` | MIT License | [`LICENSE`](LICENSE) |
| Benchmark data and documentation: task inventory, evaluator contracts and indexes, `AGENT_PROMPT.txt`, selected-ID manifests, configuration and binding files, and Markdown documents | Creative Commons Attribution 4.0 International (CC BY 4.0) | [`LICENSE-DATA`](LICENSE-DATA) |

These licenses do not replace the licenses of source papers, datasets, models,
source repositories, or original evaluators. Those materials keep the terms set
by their owners, including non-commercial or no-derivatives terms recorded in
each task's `TARGET_EVALUATION.json`. A selected-ID manifest only lists item
identifiers; obtaining and using the underlying dataset remains subject to the
dataset's own terms.

Review every included evaluation helper before reuse. If its license does not
permit redistribution, use only the public source URL, exact version, command,
and file hash in `EVALUATOR_INDEX.csv`. A **file hash** is a digital fingerprint
used to identify exact file contents.

## Included third-party evaluator files

- Task 017 includes an evaluator subset under the MIT License.
- Task 118 includes an evaluator subset under Creative Commons Attribution 4.0
  (CC BY 4.0). Its notice records attribution and the changes made to pin model
  and dataset versions.
- Task 019 includes only wrappers written for ReproBoundary and a list of item
  IDs without answers. The source SinkTrack evaluator has no declared license,
  so it is linked but not copied.

A **wrapper** is a small program that prepares inputs or calls another program.
Read the `NOTICE.md` file in each task directory and
[Where the evaluator files came from](evaluators/EVALUATOR_PROVENANCE.md) before
redistributing these files.
