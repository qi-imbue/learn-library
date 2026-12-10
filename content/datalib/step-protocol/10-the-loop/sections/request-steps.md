As a request closes, the runner writes one row per step it reached to `request_steps`, in the same transaction: [[cite:readme]]

```text
$ sqlite3 -header -column system/supervisor.sqlite \
    "select step, outcome, attempts, changed from request_steps"
      step         outcome   attempts  changed
----------------  ---------  --------  -------
activity/commits  succeeded         1        1
activity/weekly   succeeded         1        1
```

- `outcome` is how the step ended for this request: `succeeded`, `skipped_up_to_date`, `blocked`, `failed` or `stopped`. [[cite:readme]]
- `changed` says whether the step's version moved.
- These rows are the lines `sync` printed on stdout. `sync` reads them back once its request has closed. [[cite:readme]]

Because the request is a row, any process can write it. The process that runs the steps does not need to be the one that wrote it. The rest of this chapter uses that.
