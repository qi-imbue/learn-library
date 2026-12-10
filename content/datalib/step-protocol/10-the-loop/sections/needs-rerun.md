`--prepare` is where a step brings what it wrote to the shape its program now writes. A step that cannot do that in place reports `needs_rerun`: [[cite:protocol]]

```python
if sys.argv[1:] == ["--prepare"]:
    print('{"event":"outcome","needs_rerun":true,"outputs":[]}')
    sys.exit(0)
```

Restart `serve`, with no sync:

```text
$ sqlite3 system/supervisor.sqlite \
    "select roots, opened_by, outcome from requests order by opened_at_utc desc limit 1"
["activity/weekly"]|upgrade|done
```

Once the pass was over, the loop opened a request of its own, by `upgrade`, for every step that asked to run again. `activity/weekly` ran in it. [[cite:protocol]] The prepare pass runs at every start, the start of a plain `sync` that takes the lock included. [[cite:readme]]

Put the first `--prepare` branch back, which reports nothing.
