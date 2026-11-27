`datalib-step` implements the protocol for every source Datalib ships. Its Markdown source reads a local folder, so it needs no account:

```sh
datalib-step examples markdown --append config.toml
```

Then in `config.toml`, change the new `path = "~/Documents/Notes"` to your notes folder, and sync it:

```text
$ datalib-pipeline sync . markdown/ingest 2>/dev/null
markdown/ingest                 Succeeded { changed: 1 }
markdown/render_markdown        Succeeded { changed: 1 }
unified_grid_and_search_index/… Succeeded { changed: 1 }
```

`--append` keeps the old file as `config.toml.<time>.bak`. [[cite:protocol]]
