To keep the two tracker steps from running at the same time, declare a lock and name it on both:

```toml
[[locks]]
name = "tracker-api"
slots = 1

[[steps]]
id = "tracker/tickets"
command = "fetch-export tickets"
locks = ["tracker-api"]

[[steps]]
id = "tracker/pages"
command = "fetch-export pages"
locks = ["tracker-api"]
```

- `slots` is how many steps may hold the lock at once. Left out, it is 1, which makes the lock a mutex. [[cite:readme]]
- `locks = ["tracker-api"]` takes one slot of `tracker-api` while the step runs. [[cite:readme]]
- **Naming a lock replaces the default one.** These two steps now hold `tracker-api` and nothing else. They no longer count against `network`. [[cite:locks]]
