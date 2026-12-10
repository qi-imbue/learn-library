The next version of `weekly-activity` writes `weekly.sqlite`, a SQLite file, in place of `weekly.tsv`. Its `write` function replaces the table in one transaction, so a crash leaves the old table whole:

```python
SHAPE = 1  # the shape of weekly.sqlite this program writes

def write(weeks):
    rows = sorted(weeks.items())
    db = sqlite3.connect(out / "weekly.sqlite", isolation_level=None)
    db.execute("BEGIN")
    db.execute("DROP TABLE IF EXISTS weeks")
    db.execute("CREATE TABLE weeks (week TEXT PRIMARY KEY, commits INTEGER)")
    db.executemany("INSERT INTO weeks VALUES (?, ?)", rows)
    db.execute(f"PRAGMA user_version = {SHAPE}")
    db.execute("COMMIT")
    db.close()
    text = f"{SHAPE}\n" + "".join(f"{w}\t{n}\n" for w, n in rows)
    return hashlib.sha256(text.encode()).hexdigest()[:16]
```

- `PRAGMA user_version` stores an integer in the file's header. Here it records the file's **shape**: which tables and columns it has.
- The version hashes the shape along with the rows. A reader of the file has to change when its shape does, even if the counts do not.
- A run ends with `outcome(outputs=[{"path": str(out), "version": write(weeks)}])`.
