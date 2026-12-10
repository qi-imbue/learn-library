Correct `infar` to `infra` in `config.toml`, and sync:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
$ sqlite3 activity/commits/problems.sqlite "SELECT scope_key FROM problems"
repo:/Users/you/src/infar
```

The row is still there.

- A run can only report the problems it finds. It cannot say that a problem it did not find is gone, because the runner does not know what the run checked.
- A step that sends no `problem` line and no `covered` line has its `problems.sqlite` left alone. [[cite:protocol]]

A `covered` line is how a step says what it checked.
