All three steps read their inputs straight off disk. A step chooses how it reads with `reads`: [[cite:protocol]]

| `reads` | the runner guarantees | the step promises |
|---|---|---|
| `"files"` (default) | no writer of its inputs runs beside it | nothing |
| `"pinned"` | a writer may keep going beside it | it reads only the version it was started against |

A pinned reader finds that version in `DATALIB_READS`, a JSON object keyed by input: [[cite:protocol]]

```json
{"markdown/ingest": "9f3c…:7d1e…"}
```

Before the first `:` is a hash of the producer's definition. After it is the version the producer reported: for a doltlite store, a commit.
