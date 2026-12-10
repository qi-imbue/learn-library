Append to `config.toml`:

```toml
[[groups]]
id = "notes"
name = "Note links"

[[steps]]
id = "notes/backlinks"
command = "/Users/you/dl-demo/venv/bin/python system/bin/backlinks"
inputs = ["markdown/ingest"]
```

`command` runs the virtual environment's Python, which has the reader. The script's path is relative to the data root, the step's working directory. [[cite:protocol]]

```text
$ datalib-pipeline sync . markdown/ingest 2>/dev/null
markdown/ingest                  succeeded, output unchanged
notes/backlinks                  succeeded, changed its output
$ grep '^Zettelkasten' notes/backlinks/backlinks.tsv
Zettelkasten	journal/2019-02-01.md
Zettelkasten	journal/2019-07-16.md
Zettelkasten	journal/2025-01-29.md
```

Three notes link to the note `ideas/Zettelkasten.md`.
