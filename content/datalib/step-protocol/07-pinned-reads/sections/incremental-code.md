Replace the read in `backlinks`, from the `commit = …` line to the `links = …` line, with:

```python
commit = json.loads(os.environ["DATALIB_READS"])[src].split(":", 1)[1]
print("changed inputs:", repr(os.environ["DATALIB_DAG_CHANGED_INPUTS"]), flush=True)
me = hashlib.sha256(pathlib.Path(__file__).read_bytes() + src.encode()).hexdigest()
state = json.loads((out / "state.json").read_text()) if (out / "state.json").exists() else {}
with Store(f"{src}/entities.doltlite_db", commit) as store:
    if state.get("me") == me:
        links = state["links"]
        rows = store.query("SELECT from_id, to_id, to_text FROM dolt_diff_markdown_files(?, ?)",
                           state["commit"], commit)
    else:
        links = {}
        rows = store.query("SELECT NULL, id, text FROM markdown_files")
for old, new, text in rows:
    links.pop(old, None)
    if new is not None:
        links[new] = targets(new, text)
print(f"read {len(rows)} notes at {commit[:8]}", flush=True)
```

Also delete the `time.sleep` line, and the `env` line from the step's config.
