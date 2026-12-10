What this chapter added to chapter 1's config, besides the `[[programs]]` entry for `datalib-step` and the comment lines:

```toml
[[groups]]
id = "markdown"
name = "Notes"
type = "markdown"

[[steps]]
id = "markdown/ingest"
command = "datalib-step run ingest markdown"
network = "any"

[steps.params.fswalk]
path = "/Users/you/notes"

[[groups]]
id = "notes"
name = "Note links"

[[steps]]
id = "notes/import"
command = "notes-import /Users/you/notes"

[[steps]]
id = "notes/backlinks"
command = "/Users/you/dl-demo/venv/bin/python system/bin/backlinks"
inputs = ["notes/import"]
reads = "pinned"
start = "after_inputs_settle"
```
