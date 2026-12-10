The fingerprint covers the step's config entry, not its program file. Change how `weekly-activity` writes a week, and sync:

```text
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
```

The old `weekly.tsv` stays. Set `code_version` on the step to make it run again: [[cite:protocol]]

```toml
[[steps]]
id = "activity/weekly"
command = "weekly-activity"
inputs = ["activity/commits"]
code_version = "2"
```

`code_version` is any string. Changing it changes the fingerprint, so the step runs once more. Change it each time the program changes what it writes.
