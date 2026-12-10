Shape 2 adds a column, the number of distinct authors in each week. Its `CREATE TABLE` becomes:

```sql
CREATE TABLE weeks (week TEXT PRIMARY KEY, authors INTEGER, commits INTEGER)
```

Neither `weekly.tsv` nor a shape-1 file says who the authors were, so neither can be converted. `--prepare` asks for a run instead:

```python
if verb == "--prepare":
    db = out / "weekly.sqlite"
    if (out / "weekly.tsv").exists():
        shape = 0
    elif db.exists():
        shape = sqlite3.connect(db).execute("PRAGMA user_version").fetchone()[0]
    else:
        sys.exit(0)
    if shape < SHAPE:
        outcome(needs_rerun=True)
    sys.exit(0)
```

`SHAPE` is now 2, and a run deletes any `weekly.tsv` after writing. The runner keeps a step that reported `needs_rerun` due until it next succeeds. [[cite:protocol]]
