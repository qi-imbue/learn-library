Everything above lands in one file under the data root, `system/runs/runs.sqlite`. It is plain SQLite, so `sqlite3` opens it. [[cite:logging]]

| the step sends | the runner writes it to |
|---|---|
| `progress_length`, `progress_inc`, `metric` | `invocation_metrics`, the newest value of each metric |
| the same | `invocation_metric_samples`, a sparse series over time for the charts and the ETA |
| `progress_message` | the `msg` column of its row in `invocations` |
| a `log` event, a stderr line, any other stdout line | `log`, one row per line |
| a non-zero exit | the `error` column in `invocations`, and a last `log` row at `error` |

[[cite:logging]] [[cite:runs_sink]]

The `processes` table names who wrote each `log` row: `dag` for the runner, `step` for one attempt of a step. [[cite:logging]]
