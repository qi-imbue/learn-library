After a sync, the run store holds the structured line from `weekly-activity` unwrapped:

```text
process  level  stream  target           msg              fields
step     info   stderr  weekly_activity  counted commits  {"skipped":0,"weeks":1}
```

- `level`, `target` and the message are columns, so the log card can filter on each. [[cite:logging]]
- `stream` still says the line came from stderr.
- `process` is `step`: the line was written by the step's own process.

A step's error message skips structured lines below `warn`. A program that logs a lot at `info` and `debug` therefore still gets a short error message made of its warnings and errors. [[cite:subprocess]]
