When a person adds a package in the app, the app writes the `[[packages]]` entry. From a script, write it yourself, with the `url` and `sha256` the lookup returned. Then point the steps at the package's programs:

```toml
[[packages]]
id = "git-activity"
source = "file:///Users/you/src/datalib-git-activity/out/datalib-package.toml"
url = "file:///Users/you/src/datalib-git-activity/out/datalib-package.toml"
sha256 = "73b12497d40a46d4f9e0c3628a0f8d11ecd4f13f59a1d7705f9488309bc57496"

[[steps]]
id = "activity/commits"
command = "system/packages/73b12497d40a46d4/bin/git-commits"
network = "any"

[steps.params]
repo = "/Users/you/src/project"
```

- `source` is what the person typed. "Check for update" looks it up again. [[cite:packages]]
- A package unpacks into `system/packages/` plus the first 16 hex digits of `sha256`. A relative command with a `/` runs from the data root. [[cite:packages]]
- `activity/weekly` changes the same way: `command = "system/packages/73b12497d40a46d4/bin/weekly-activity"`.
- Adding a `git_activity` source through "Add source" would write a group of that `type` and its `<group>/ingest` step instead. [[cite:packages]]
