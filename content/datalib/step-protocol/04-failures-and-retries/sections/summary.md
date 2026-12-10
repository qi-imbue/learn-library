What each answer from `ci-server` became in `ci-builds`:

| what happened | `failure` | attempts |
|---|---|---|
| 200 for every page | none: success | 1 |
| 404, project not found | `data` | 1 |
| 401, token refused | `auth`, with a `hint` | 1 |
| 429 on page 1 | `rate_limited` | 3 |
| 429 on a later page | `incomplete`, with `outputs` | 1 |
| no HTTP answer | `transient` | 3 |

The rule behind the table: **name the kind by whether trying again soon could work.** `rate_limited` and `transient` say yes. `auth` and `data` say a person or a fix must come first. `incomplete` says the step already kept what it got, and the next sync carries on. [[cite:protocol]]
