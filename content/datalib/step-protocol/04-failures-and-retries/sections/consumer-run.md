Append its entry:

```toml
[[steps]]
id = "activity/summary"
command = "input-summary"
inputs = ["activity/weekly", "activity/builds"]
```

Sync again, with the server's quota still used up. `activity/builds` fails `rate_limited`, and `activity/summary` runs on what it last committed:

```text
$ cat activity/summary/summary.tsv
activity/weekly	3 rows	ok
activity/builds	200 rows	its last run failed
```

- **A failed step does not stop the steps that read it.** What it committed is a version like any other. [[cite:readme]]
- **Whether to go on is the reader's decision.** This one marks the row. A step that needs every page could fail instead. [[cite:protocol]]
- "Did not succeed" includes `incomplete`, a step that was stopped, and a step that was blocked. [[cite:protocol]]
