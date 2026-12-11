Append to `config.toml`:

```toml
[[groups]]
id = "notes"
name = "Note links"

[[steps]]
id = "notes/backlinks"
command = "backlinks"
inputs = ["markdown/ingest"]
```

`command` names the script alone, as chapter 1's `weekly-activity` did, since `system/bin/` is on every step's `PATH`. [[cite:protocol]] The first sync takes a few seconds longer, while uv downloads the reader.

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
