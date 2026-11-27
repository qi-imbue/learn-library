On a non-zero exit, the outcome line can say what kind of failure it was. That decides whether the runner retries: [[cite:protocol]]

```json
{"event":"outcome","failure":"rate_limited","outputs":[]}
```

| `failure` | the runner |
|---|---|
| `transient`, `rate_limited` | retries, up to 3 attempts |
| `auth`, `permission`, `data` | fails at once; `data` is the default |
| `cancelled` | records the step as stopped |
| `incomplete` | fails; the next run resumes |

A failed step's `outputs` still count. What it committed is a correct state, so its readers read it. [[cite:protocol]]
