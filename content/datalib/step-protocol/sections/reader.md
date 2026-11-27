Make a virtual environment with `imbue-datalib-reader` in `~/dl-demo/venv`. Then save `system/bin/list-notes`, with your own path in the first line:

```python
#!/Users/you/dl-demo/venv/bin/python
import json, os, pathlib
from datalib_reader import Store

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
commit = json.loads(os.environ["DATALIB_READS"])["markdown/ingest"].split(":", 1)[1]
with Store("markdown/ingest/entities.doltlite_db", commit) as store:
    rows = store.query("SELECT id, size FROM markdown_files ORDER BY id")
out.mkdir(parents=True, exist_ok=True)
(out / "notes.txt").write_text("".join(f"{i}\t{n}\n" for i, n in rows))
print(json.dumps({"event": "outcome",
                  "outputs": [{"path": str(out), "version": commit}]}))
```

```toml
[[steps]]
id = "listing/notes"
command = "list-notes"
inputs = ["markdown/ingest"]
reads = "pinned"
```

The commit it read is a content version, so it reports that. [[cite:protocol]]
