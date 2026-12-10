A stderr line can carry more than a sentence. A JSON object with a `level` key is read as a **structured line**, in the JSON format that Rust's `tracing-subscriber` writes. [[cite:protocol]]

Add this to `weekly-activity`, counting in `skipped` the commits it excluded:

```python
print(json.dumps({
    "timestamp": datetime.datetime.now().astimezone().isoformat(),
    "level": "INFO",
    "target": "weekly_activity",
    "fields": {"message": "counted commits", "weeks": len(weeks), "skipped": skipped},
}), file=sys.stderr)
```

- `fields.message` becomes the line's message. The other `fields` stay fields. [[cite:protocol]]
- `level` is read in any case. Python's `warning` is read as `warn`. [[cite:subprocess]]
- `timestamp` replaces the time the runner read the line. Write it with the local offset, as `astimezone()` does. A `Z` stamp is filed as `+00:00`. [[cite:protocol]]

Then change `code_version`, so that `activity/weekly` runs again.
