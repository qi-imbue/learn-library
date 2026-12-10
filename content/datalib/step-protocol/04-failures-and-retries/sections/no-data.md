Now sync everything in that new root. `activity/weekly` succeeds and `activity/builds` fails again, so one input has published:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/builds                  failed (rate_limited, 3 attempts): step activity/builds exited with exit status: 1: HTTP 429: too many requests
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
activity/summary                 succeeded, changed its output
$ cat activity/summary/summary.tsv
activity/weekly	3 rows	ok
activity/builds	no data yet
```

`activity/summary` was started, and `activity/builds/` does not exist. **An input that was never written is not a failure**: treat it as empty and exit 0. [[cite:protocol]]

Fail only when the data is there and wrong: a file that will not parse, a store that will not open. [[cite:protocol]]
