Each time a loop starts, it runs a **prepare pass** first: it runs the command of every step whose program takes the `prepare` verb with `--prepare` appended, upstream steps before downstream ones. [[cite:protocol]] [[cite:cli]] A program declares the verb in a `[[programs]]` entry. Append one to `config.toml`: [[cite:protocol]]

```toml
[[programs]]
command = "weekly-activity"
verbs = ["prepare"]
```

Make `weekly-activity` handle it, right after its imports (add `sys` to them):

```python
if sys.argv[1:] == ["--prepare"]:
    print("weekly.tsv is in this version's shape", file=sys.stderr)
    sys.exit(0)
```

Restart `serve`. It now prints `holding`, `busy` and `idle` before any sync. The pass is a row in the `jobs` table:

```text
$ sqlite3 system/supervisor.sqlite "select kind, opened_by from jobs order by opened_at_utc desc limit 1"
prepare|the loop
$ sqlite3 system/supervisor.sqlite "select step, state from job_steps"
activity/weekly|done
```
