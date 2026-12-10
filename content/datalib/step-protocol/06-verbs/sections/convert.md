Every data root that ran the old program holds a `weekly.tsv`. Chapter 1's answer was to bump `code_version`, which runs the step again from its inputs. For a step whose run downloads a year of data, that is expensive. `--prepare` can convert the old file in place instead:

```python
if verb == "--prepare":
    tsv = out / "weekly.tsv"
    if not tsv.exists():
        sys.exit(0)
    print(f"converting {tsv} to weekly.sqlite", file=sys.stderr)
    rows = (line.split("\t") for line in tsv.read_text().splitlines())
    version = write({week: int(n) for week, n in rows})
    tsv.unlink()
    outcome(outputs=[{"path": str(out), "version": version}])
    sys.exit(0)
```

- With no `weekly.tsv`, there is nothing to do: exit 0 and report nothing. [[cite:protocol]]
- Otherwise it reports the new version, as a run would. [[cite:protocol]]
- A crash before `tsv.unlink()` leaves `weekly.tsv`, and the next start converts it again.

Add `"prepare"` to `weekly-activity`'s `verbs`, and leave `code_version` at `"2"`.
