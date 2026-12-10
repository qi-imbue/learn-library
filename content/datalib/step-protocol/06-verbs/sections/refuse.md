A newer `weekly-activity`, with `SHAPE = 3`, has written `weekly.sqlite`. Then the shape-2 program is back in `system/bin/`. It cannot read shape 3, so its `--prepare` refuses. Add this before the `shape < SHAPE` test:

```python
    if shape > SHAPE:
        print(f"weekly.sqlite is in shape {shape}; this program "
              f"reads shape {SHAPE} and older", file=sys.stderr)
        outcome(failure="incompatible")
        sys.exit(1)
```

```text
$ datalib-pipeline sync .
…
datalib-pipeline: could not prepare activity/weekly: refused, and is turned off until it no longer refuses: step activity/weekly exited with exit status: 1: weekly.sqlite is in shape 3; this program reads shape 2 and older
$ datalib-pipeline status .
off activity/weekly  by the runner, because the step refused --prepare: …
```

A step that is turned off is left out of every sync, and whatever reads it waits. [[cite:cli]]
