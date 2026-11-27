On a non-zero exit, the outcome line can say what kind of failure it was. That decides whether the runner retries: [[cite:protocol]]

```json
{"event":"outcome","failure":"rate_limited","outputs":[]}
```

| `failure` | the runner |
|---|---|
| `transient`, `rate_limited` | retries, up to 3 attempts, 1 s then 2 s apart |
| `auth`, `permission`, `data` | fails at once; `data` is the default |
| `cancelled` | records the step as stopped |
| `incomplete` | fails; the next run resumes |

Each attempt is a new process, with `DATALIB_DAG_ATTEMPT` counting up. Between attempts the step reads as Waiting and holds no lock, and `sync` reports the end:

```text
mail/ingest     failed (transient, 3 attempts): … connection reset
```

A failed step's `outputs` still count. What it committed is a correct state, so its readers read it. [[cite:protocol]]
