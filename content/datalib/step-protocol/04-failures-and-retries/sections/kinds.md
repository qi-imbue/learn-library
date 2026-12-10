A step names the kind of its failure, and the runner decides what to do with it. The kinds: [[cite:protocol]]

| `failure` | meaning | what the runner does |
|---|---|---|
| `transient` | a network error, lock contention | retries: 3 attempts in all |
| `rate_limited` | the service said "too many requests" | retries, as for `transient` |
| `auth` | credentials a person must fix | fails at once |
| `permission` | the OS refused to read a path the settings name | fails at once |
| `data` | bad input; the default | fails at once |
| `cancelled` | the step was asked to stop | fails at once |
| `incomplete` | gave up with work owed, after committing what it got | fails at once |
| `incompatible` | an answer to `--prepare` only | turns the step off |

This chapter uses `transient`, `rate_limited`, `auth`, `data` and `incomplete`. `cancelled` belongs to stopping, and `incompatible` to the `--prepare` verb.
