To publish version 0.2.0, change `version` in `datalib-package.toml` and pack again. An update is then the same three moves as adding: look the package up, change the pin, fetch. [[cite:packages]]

1. The lookup answers the new manifest's hash, `56eab4154f898321e3bd…`.
2. In `config.toml`, the entry's `url` and `sha256` take the new values. Every step that runs the package gets the new folder in its `command`:

```toml
sha256 = "56eab4154f898321e3bd631663f50e67746c95d9d4be0b09030f40b159788660"
…
command = "system/packages/56eab4154f898321/bin/git-commits"
…
command = "system/packages/56eab4154f898321/bin/weekly-activity"
```

3. Listing the packages fetches it. Then sync:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
```

- The folder is part of each step's `command`, so part of its fingerprint. Both steps ran again. [[cite:packages]]
- The app's "Check for update" does steps 1 and 2 after a person reviews the new version. It moves `activity/weekly` too, though the manifest does not name it: a step keeps its program's path inside the package. [[cite:uipackages]]
