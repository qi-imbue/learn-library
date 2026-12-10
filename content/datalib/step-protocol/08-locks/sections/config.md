Append to `config.toml`:

```toml
[[steps]]
id = "activity/authors"
command = "count-by author"
inputs = ["activity/commits"]

[[steps]]
id = "activity/hours"
command = "count-by hour"
inputs = ["activity/commits"]

[[groups]]
id = "tracker"
name = "Team tracker"

[[steps]]
id = "tracker/tickets"
command = "fetch-export tickets"

[[steps]]
id = "tracker/pages"
command = "fetch-export pages"
```

None of these entries names a lock yet. The next levels show what the runner does with them as they are.
