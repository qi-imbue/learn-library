Sync:

```text
$ datalib-pipeline sync .
…
{"event":"log","step":"activity/weekly","level":"info","msg":"converting activity/weekly/weekly.tsv to weekly.sqlite", …}
…
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ ls activity/weekly
weekly.sqlite
```

The stream's timestamps put the two kinds of invocation in order:

```diagram
{ "type": "svg", "src": "assets/prepare-timeline.svg" }
```

The `--prepare` invocation belongs to a **prepare job**, a row in `system/supervisor.sqlite`'s `jobs` table opened by the loop. The ordinary runs belong to the sync request. [[cite:readme]]
