In `backlinks`, replace the five lines from `print("DATALIB_READS =" …` to `print(f"read …` with:

```python
commit = json.loads(os.environ["DATALIB_READS"])[src].split(":", 1)[1]
with Store(f"{src}/entities.doltlite_db", commit) as store:
    notes = store.query("SELECT id, text FROM markdown_files")
print(f"read {len(notes)} notes at {commit[:8]}", flush=True)
```

- `Store(path, commit)` opens the store at that commit, **detached**: read-only, and pinned there even when the writer moves `main`. [[cite:doltlite]]
- Each such open reads one sealed commit, even while a writer seals more beside it. [[cite:doltlite]]

Repeat the two syncs. Each run now reads the commit it was started against:

```text
read 3000 notes at a8bc1986
read 3000 notes at b83c641b
```
