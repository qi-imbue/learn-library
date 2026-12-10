Append to `~/dl-demo/root/config.toml`, with the path of any git repository you have:

```toml
[[groups]]
id = "activity"
name = "Commit activity"

[[steps]]
id = "activity/commits"
command = "git-commits /Users/you/src/project"
```

- The step's `id` is the tree it writes. Its first part, `activity`, names its group, which the app shows it under. [[cite:protocol]]
- `command` is split into words the way a shell splits them. There is no variable expansion, so write the path out in full: `~` stays a literal `~`. [[cite:protocol]]
- `system/bin/` is on every step's `PATH`, so `command` can name `git-commits` bare. [[cite:protocol]]
