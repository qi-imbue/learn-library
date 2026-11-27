Everything appended by hand, in order. `datalib-step examples markdown --append` adds the Markdown source and the index between `make-report`'s entries and `listing/notes`.

```toml
[[groups]]
id = "notes"

[[steps]]
id = "notes/copy"
command = "copy-notes"
env = { NOTES_DIR = "/Users/you/dl-demo/notes" }

[[steps]]
id = "notes/count"
command = "count-words"
inputs = ["notes/copy"]

[steps.params]
min_length = 4

[[steps]]
id = "notes/report"
command = "make-report"
inputs = ["notes/count"]
```

Continued on the next step.
