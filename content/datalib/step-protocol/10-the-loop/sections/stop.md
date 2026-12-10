Stop that request by the id `status` printed:

```text
$ datalib-pipeline stop . 01a26071-29cd-70de-ac47-b1436977f71c --by you
asked request 01a26071-29cd-70de-ac47-b1436977f71c to stop
```

Terminal 2's `sync` ends at once, with exit status 130:

```text
datalib-pipeline: request 01a26071-29cd-70de-ac47-b1436977f71c: stopped
activity/commits                 stopped
activity/weekly                  skipped_up_to_date
```

- `stop` only sets the request row's `stop_requested_by` column, here to `you`. [[cite:readme]]
- The loop closes the request as `stopped` at once. It sends SIGINT to every running step that no open request still wants. [[cite:readme]]
- A step stopped this way has not failed. What it committed before the stop stays. [[cite:readme]] [[cite:cli]]
- Ctrl-C in a following `sync` asks for the same stop. [[cite:cli]]
