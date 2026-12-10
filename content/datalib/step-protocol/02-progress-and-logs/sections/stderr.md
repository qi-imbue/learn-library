**stderr** is for people. The runner keeps every stderr line as an `info` log line. [[cite:protocol]]

- A stdout line that is not an event is kept the same way. An `echo` meant for a person is therefore never lost. [[cite:protocol]]
- Each line records which pipe it came from, in the `stream` column. [[cite:protocol]]
- The runner reads both pipes at once, so the log holds the lines in the order they arrived. [[cite:protocol]]
- A plain line is recorded as written by the step's own process. [[cite:logging]]

Two lines from a test run, one `echo` to each pipe:

```text
process  level  stream  msg
step     info   stdout  plain stdout line
step     info   stderr  plain stderr line
```
