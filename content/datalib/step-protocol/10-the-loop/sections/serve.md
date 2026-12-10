In terminal 1, start the loop and leave it running:

```text
$ datalib-pipeline serve .
{"event":"run_store_written"}
{"event":"holding"}
{"event":"run_store_written"}
{"event":"run_store_written"}
```

- **`holding`** says this process now holds `system/runner-lock`, the lock that lets one process run the steps of this data root. [[cite:serve-event]]
- Before it serves anything, `serve` runs the start-up work: the prepare pass, the subject of the last levels of this chapter. [[cite:cli]]
- Then it waits. With nothing to do it uses no CPU and starts no step. [[cite:readme]]

`serve` writes nothing to stdout. Its stderr carries one JSON event per line, which a later level lists.
