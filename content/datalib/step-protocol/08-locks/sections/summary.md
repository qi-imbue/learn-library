What this chapter added to the config:

```toml
[[locks]]
name = "tracker-api"
slots = 1

[[steps]]
id = "tracker/tickets"
command = "fetch-export tickets"
locks = ["tracker-api"]

[[steps]]
id = "activity/churn"
command = "git-churn /Users/you/src/project"
inputs = ["activity/commits"]
locks = { cpu = "exclusive" }
```

`tracker/pages` matches `tracker/tickets`. `activity/authors` and `activity/hours` name no lock, and hold `cpu`.

Three settings decide how many steps hold a lock at once:

1. A step's `locks` names the locks it holds, and how. Naming none holds `network` or `cpu`.
2. A `[[locks]]` entry sets a lock's `slots`. For `network` and `cpu` it replaces the default 4.
3. `--parallelism N` sets `network` and `cpu` to N slots, over the config.
