The append added ordinary config entries: [[cite:protocol]]

```toml
[[programs]]
command = "datalib-step"
verbs = ["reset", "prepare", "compact", "collect", "check"]

[[steps]]
id = "markdown/ingest"
command = "datalib-step run ingest markdown"
network = "any"

[steps.params.fswalk]
path = "~/Documents/Notes"

[[steps]]
id = "markdown/render_markdown"
command = "datalib-step run render_markdown markdown"
network = "any"
inputs = ["markdown/ingest"]
reads = "pinned"
```

`network = "any"` is the default, written out: a step with `network = "none"` runs in a sandbox that refuses every internet socket. [[cite:protocol]]

The append also added the shared search index, a step that reads every source by the pattern `inputs = ["*/render_markdown"]`, the `[[locks]]` entry it holds, and three `[[applets]]`: the servers the app starts to search the index and to edit contacts and annotations. `datalib-step`'s step ids are always `<group>/<function>`. [[cite:protocol]]
