`datalib-step help markdown tables` describes each table of the raw store. `datalib-step help markdown` alone prints the usage of `datalib-step`'s `markdown` command instead, since that command has the same name.

The table this chapter reads, checked with the reader from the data root:

```text
$ uv run - <<'EOF'
# /// script
# dependencies = ["imbue-datalib-reader==0.61.0"]
# ///
from datalib_reader import Store
with Store("markdown/ingest/entities.doltlite_db") as store:
    print(store.query("SELECT * FROM markdown_files LIMIT 1").columns)
    for row in store.query("SELECT id, size, modified_at FROM markdown_files LIMIT 3"):
        print(tuple(row))
EOF
('id', 'blake3', 'size', 'modified_at', 'text')
('cooking/Braising.md', 3316, '2026-12-10T15:09:04Z')
('cooking/Bread hydration.md', 2407, '2026-12-10T15:09:04Z')
('cooking/Fermentation.md', 3521, '2026-12-10T15:09:04Z')
```

- `id` is the note's path under the folder, and the row's key. `text` is the whole file. [[cite:rawstores]]
- Editing a note rewrites its row. Moving a note deletes its row and adds one at the new path. [[cite:rawstores]]
