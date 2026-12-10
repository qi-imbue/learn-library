Start from chapter 1's pipeline. Add one line to `activity/weekly`:

```toml
[[steps]]
id = "activity/weekly"
command = "weekly-activity"
inputs = ["activity/commits"]
code_version = "2"
network = "none"
```

Sync, then commit to the repository and sync again:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ git commit --allow-empty -m "change 5"     # in the repository
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
```

- With `network = "none"`, the step's process, and every process it starts, cannot open an internet socket. [[cite:configmodel]]
- `weekly-activity` only reads and writes files, so it runs as before.
- `network` is not part of the step's fingerprint. Adding it ran nothing again: the step ran only once the new commit moved its input. [[cite:configmodel]]
