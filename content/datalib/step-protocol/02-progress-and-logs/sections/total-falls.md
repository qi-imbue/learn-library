Suppose the step sent each repository's own count instead of the running total, by writing `total=$(wc -l < "$out/one.tsv")`. The five repositories hold 7, 4, 4, 3 and 3 commits, so the events say:

```json
{"event":"metric","step":"activity/commits","name":"commits_read_total","value":7}
{"event":"metric","step":"activity/commits","name":"commits_read_total","value":4}
{"event":"metric","step":"activity/commits","name":"commits_read_total","value":4}
{"event":"metric","step":"activity/commits","name":"commits_read_total","value":3}
{"event":"metric","step":"activity/commits","name":"commits_read_total","value":3}
```

- The run store keeps the last value, 3, as the step's count. The real total is 21.
- A name ending in `_total` promises that the value only grows. The runner logs a warning the first time it falls:

```text
warn  commits_read_total went down, 7 to 4, but a name ending in `_total` says it
      only grows; name it without the suffix if it can fall (docs/dev/step_protocol.md)
```
