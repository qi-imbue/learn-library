A step is **due**, and runs, when any of these holds: [[cite:readme]]

1. It has never succeeded.
2. An input reports a version other than the one it read at its last success.
3. Its **fingerprint** changed. The fingerprint is a hash of the step's `id`, `command`, `inputs`, `params`, `env` and `code_version`.
4. It has no inputs, and has not run since this sync request opened. Its real input, the repository here, is outside the graph.

A step that is not due ends as `skipped_up_to_date`. Naming it in `sync` does not change that: `datalib-pipeline sync . activity/weekly` skips it too. [[cite:cli]]
