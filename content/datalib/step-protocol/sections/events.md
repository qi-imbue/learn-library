Each stdout line that parses as JSON is an **event**. Any other line is kept as a log line. [[cite:protocol]]

In `count-words`, add an `emit` helper after the imports, and progress around the loop:

```python
def emit(event, **fields):
    print(json.dumps({"event": event, "step": "", **fields}), flush=True)

files = sorted(notes.glob("*.md"))
emit("progress_length", total=len(files))
# … the loop over files, with emit("progress_inc", delta=1) at its end …
emit("metric", name="items", value=len(counts))
```

- `progress_*` drives the progress bar and its ETA. The runner turns them into the `done_total` and `queued` metrics.
- `items` fills the Manage screen's Items column.
- The `step` field must be present, but the runner overwrites it with the real id. [[cite:protocol]]
