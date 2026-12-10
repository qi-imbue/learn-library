`sync` passes the events through on its stderr, with the step's id filled in. Abridged:

```json
{"event":"progress_length","step":"activity/commits","total":5}
{"event":"progress_inc","step":"activity/commits","delta":1}
{"event":"progress_inc","step":"activity/commits","delta":1}
…
```

The runner turns the two events into two **metrics**, which are named numbers it stores for each invocation: [[cite:protocol]]

| metric | value |
|---|---|
| `done_total` | the sum of every `delta` so far |
| `queued` | `total` minus `done_total` |

It stores positions, not the increments themselves. The store keeps only the newest value of each metric, and keeping only the newest increment would lose work. [[cite:runs_sink]]
