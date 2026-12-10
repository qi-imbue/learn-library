With `sync` running in one terminal, stop it from a second. **`status` prints each open sync request with its id**, and **`stop` takes that id**: [[cite:cli]]

```text
$ datalib-pipeline status .
request 01a2607d-54ed-777c-a030-cf93ace59376  by cli  roots activity/diffstat
running activity/diffstat  since 2026-12-10T15:05:56.211183+00:00  invocation 01a2607d-54f3-7529-9f7d-a7a04b2a4622
$ datalib-pipeline stop . 01a2607d-54ed-777c-a030-cf93ace59376
asked request 01a2607d-54ed-777c-a030-cf93ace59376 to stop
```

In the first terminal, `sync` prints its report and exits with status 130: [[cite:cli]]

```text
activity/diffstat                stopped
```

- **`stop` writes a row to `system/supervisor.sqlite`.** The process running the loop, here `sync`, reads it and sends the SIGINT. [[cite:readme]]
- **A stop is per request.** A step that another open request still wants keeps running. [[cite:readme]]
