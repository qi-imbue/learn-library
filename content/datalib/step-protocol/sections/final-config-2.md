```toml
[[programs]]
command = "count-words"
verbs = ["check", "reset"]

[[programs]]
command = "make-report"
verbs = ["prepare"]

[[steps]]
id = "listing/notes"
command = "list-notes"
inputs = ["markdown/ingest"]
reads = "pinned"
```