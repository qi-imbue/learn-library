Every lock a step names must have a `[[locks]]` entry. Without the entry, `check` says:

```text
$ datalib-pipeline check .
./config.toml:50:1: rejected: step "tracker/tickets": holds lock(s) no `[[locks]]` entry declares: tracker-api
  50 | locks = ["tracker-api"]
     | ^^^^^
        help: declare each with `[[locks]]` and a `name`; declared: network, cpu
./config.toml:55:1: rejected: step "tracker/pages": holds lock(s) no `[[locks]]` entry declares: tracker-api
  …
./config.toml: 4 step(s), 0 applet(s), 2 entries dropped
```

- A **rejected** entry is dropped from the config. The other steps still load and run. [[cite:readme]]
- `declared: network, cpu` lists the two default locks, which need no entry. [[cite:configlocks]]
- A lock also needs at least one slot: `slots = 0` is rejected, since nothing holding it could ever run. [[cite:configlib]]
