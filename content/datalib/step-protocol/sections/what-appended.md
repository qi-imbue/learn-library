The append added ordinary config entries: [[cite:protocol]]

```toml
[[programs]]
command = "datalib-step"
verbs = ["reset", "prepare", "compact", "collect", "check"]

[[steps]]
id = "markdown/ingest"
command = "datalib-step run ingest markdown"
[steps.params.fswalk]
path = "~/Documents/Notes"

[[steps]]
id = "markdown/render_markdown"
command = "datalib-step run render_markdown markdown"
inputs = ["markdown/ingest"]
reads = "pinned"
```

It also added the shared search index, a step that reads every source by the pattern `inputs = ["*/render_markdown"]`, and a `[[locks]]` entry it holds. `datalib-step`'s step ids are always `<group>/<function>`. [[cite:protocol]]
