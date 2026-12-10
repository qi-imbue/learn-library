In terminal 2, sync as before:

```text
$ datalib-pipeline sync .
datalib-pipeline: the loop on /Users/you/dl-demo/root is already running (held by pid 85838); following request 01a26070-87e3-7764-b385-9059e0a757ed there
datalib-pipeline: request 01a26070-87e3-7764-b385-9059e0a757ed: done
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
```

Meanwhile terminal 1, the `serve` process, printed four more lines:

```text
{"event":"busy"}
{"event":"run_store_written"}
{"event":"idle"}
{"event":"run_store_written"}
```

`sync` found `runner-lock` held by `serve`. It wrote its request row, and `serve` ran both steps for it. [[cite:readme]]
