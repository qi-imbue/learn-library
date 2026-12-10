The whole config so far:

```toml
[[groups]]
id = "activity"
name = "Commit activity"

[[steps]]
id = "activity/commits"
command = "git-commits /Users/you/src/project"

[[steps]]
id = "activity/weekly"
command = "weekly-activity"
inputs = ["activity/commits"]
code_version = "2"

[steps.params]
exclude_authors = ["dependabot[bot]"]
```

Each program used three channels:

- environment variables, to learn what to read and where to write;
- its own tree, to write into;
- one stdout line, for the version.
