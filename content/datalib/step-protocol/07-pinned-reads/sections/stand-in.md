To watch streaming, this chapter adds a small producer of its own beside the Markdown download, `system/bin/notes-import`. It copies the same notes into a doltlite store, 500 notes per commit:

```python
#!/usr/bin/env python3
import json, os, pathlib, subprocess, sys, time

folder = pathlib.Path(sys.argv[1])
out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
out.mkdir(parents=True, exist_ok=True)
db = str(out / "entities.doltlite_db")
def sql(text):
    return subprocess.run(["datalib-doltlite", db], input=text, text=True,
                          capture_output=True, check=True).stdout.strip()
def emit(**event): print(json.dumps({"step": "", **event}), flush=True)

emit(event="capabilities", streams_output=True)
sql("CREATE TABLE IF NOT EXISTS markdown_files (id TEXT PRIMARY KEY, text TEXT);")
notes = sorted(folder.rglob("*.md"))
for i in range(0, len(notes), 500):
    batch = notes[i:i + 500]
    rows = ",".join(f"('{p.relative_to(folder)}', CAST(readfile('{p}') AS TEXT))" for p in batch)
    if sql(f"INSERT OR REPLACE INTO markdown_files VALUES {rows};"
           "SELECT count(*) FROM dolt_status;") != "0":
        commit = sql(f"SELECT dolt_commit('-Am', 'notes {i} to {i + len(batch)}');")
        emit(event="checkpoint", version=commit, rows=len(batch))
        time.sleep(1)
emit(event="outcome", outputs=[{"path": str(out), "version": sql("SELECT dolt_hashof('HEAD');")}])
```
