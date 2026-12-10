What `notes-import` does:

- It prints `capabilities` with `streams_output: true` before anything else.
- It writes through `datalib-doltlite`, the doltlite shell shipped beside the runner. [[cite:doltlite]] `readfile` reads a note's bytes into the row.
- Its table has the name and the `id` and `text` columns of the Markdown download's, so `backlinks` reads it unchanged.
- After each batch that changed something, it commits and prints a `checkpoint` naming the commit. Then it sleeps one second, to stand in for a slow download.
- Its outcome reports the head commit. An unchanged folder commits nothing, so the version stays the same.
- It never deletes a row for a note removed from the folder. A real download would.

Add it to the `notes` group, and point `notes/backlinks` at it:

```toml
[[steps]]
id = "notes/import"
command = "notes-import /Users/you/notes"
```

```toml
inputs = ["notes/import"]
```
