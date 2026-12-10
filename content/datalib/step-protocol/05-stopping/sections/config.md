Append to `config.toml`, with the path of a repository that has a long history:

```toml
[[steps]]
id = "activity/diffstat"
command = "diffstat /Users/you/src/big-project"
```

Start it, and leave it running:

```text
$ datalib-pipeline sync . activity/diffstat
```

`sync` given a step id syncs that step and what reads it. `activity/diffstat` has no readers, so it runs alone. [[cite:cli]] The next levels stop it from a second terminal.
