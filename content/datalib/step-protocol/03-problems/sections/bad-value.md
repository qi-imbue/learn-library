A value outside its list makes the whole line unreadable. Suppose the line said `"reason":"missing"`:

- The step still succeeds.
- No row is written.
- The runner logs the line at `error`, with the values it accepts:

```text
error  datalib_dag::problems_relay
       a problem line that does not read (unknown variant `missing`, expected one of
       `undeserializable`, `no_identity`, `coercion_failed`, … `not_found`, `forbidden`,
       `ignored`, `no_document`, `silent`, `noted`, `no_picture`, `not_decoded`,
       `network_refused`): {"event":"problem","stage":"fetch",…,"reason":"missing",…}
```

A misspelled value is therefore visible only in the log. Check a new `problem` line by reading the step's log after its first run.
