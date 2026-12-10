What `--append` added to `config.toml`, less its comment lines:

```toml
[[programs]]
command = "datalib-step"
verbs = ["reset", "prepare", "compact", "collect", "check"]

[[groups]]
id = "markdown"
name = "Notes"
type = "markdown"

[[steps]]
id = "markdown/ingest"
command = "datalib-step run ingest markdown"
network = "any"

[steps.params.fswalk]
path = "~/Documents/Notes"
```

- `[[programs]]` lists the verbs `datalib-step` takes. Because the list has `prepare`, each sync first runs the step's command with `--prepare` appended. That run shows in the events as an `invocation_start` with `"verb":"prepare"`. [[cite:protocol]]
- `fswalk` is the method: read a folder on this machine. Change `path` to your notes folder, here `/Users/you/notes`. [[cite:append]]
