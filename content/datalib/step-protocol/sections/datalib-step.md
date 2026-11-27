`datalib-step` implements the protocol for every source Datalib ships. Its Markdown source reads a local folder, so it needs no account:

```sh
datalib-step examples markdown --append config.toml
```

Then in `config.toml`, change the new `path = "~/Documents/Notes"` to your notes folder, and sync it:

```text
$ datalib-pipeline sync . markdown/ingest 2>/dev/null
markdown/ingest                 succeeded, changed its output
markdown/render_markdown        succeeded, changed its output
unified_grid_and_search_index/… succeeded, changed its output
```

`--append` keeps the old file as `config.toml.<time>.bak`. [[cite:protocol]]
