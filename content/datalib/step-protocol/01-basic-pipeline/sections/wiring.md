Append to `config.toml`:

```toml
[[steps]]
id = "activity/weekly"
command = "weekly-activity"
inputs = ["activity/commits"]

[steps.params]
exclude_authors = ["dependabot[bot]"]
```

- **`inputs`** is an edge of the DAG. `activity/weekly` reads `activity/commits`'s tree, and the runner runs it after `activity/commits`. [[cite:protocol]]
- **`params`** is any TOML the program wants. It arrives as JSON in `DATALIB_DAG_PARAMS`, at most 64 KiB of it. [[cite:protocol]]
- **A `[steps.params]` header must come after the step's plain keys.** In TOML a table header ends the table above it, so a plain key written below it belongs to `params`. [[cite:protocol]]
