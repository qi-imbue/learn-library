An import tool once committed 3,000 commits as `import-bot`. Add it to `exclude_authors`, and sync. `weekly.sqlite` drops from 3,000 rows to 3, but stays 118,784 bytes. SQLite keeps the pages that deleted rows used, for later writes. `VACUUM` rewrites the file without them.

The runner sends `--collect` or `--compact` for this. [[cite:protocol]]

```python
if verb in ("--collect", "--compact"):
    db = out / "weekly.sqlite"
    if not db.exists():
        sys.exit(0)
    before = db.stat().st_size
    sqlite3.connect(db, isolation_level=None).execute("VACUUM")
    after = db.stat().st_size
    if after < before:
        outcome(store_bytes={"before": before, "after": after})
    sys.exit(0)
```

- **`--collect`** must lose nothing. **`--compact`** may also drop old versions of derived data that nothing reads. [[cite:protocol]]
- `weekly.sqlite` keeps no old versions, so both verbs run `VACUUM` here.
- `store_bytes` gives the store's size before and after. The app adds these up. [[cite:protocol]]
- `VACUUM` keeps the rows, so the step reports no version. Its recorded version stays, and nothing downstream runs.
