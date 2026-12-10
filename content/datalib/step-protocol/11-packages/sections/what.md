A package is two kinds of file: [[cite:packages]]

1. **One manifest**, `datalib-package.toml`. It names the package, lists one archive per platform with each archive's sha256, and describes the source types the package adds to the app's "Add source" form.
2. **One `.tar.gz` archive per platform**, or one for `any` platform. It holds the programs.

A source type in a package runs a fixed set of functions, each a step: [[cite:packages]] [[cite:manifest]]

| function | required | what the step writes |
|---|---|---|
| `ingest` | yes | anything; it is the source's download |
| `render_markdown` | no | the render store the search index reads |
| `render_time_series` | no | the store the Time series card reads |

`git-commits` fits as an `ingest`. `weekly-activity` is none of these, so the "Add source" form cannot write its step. It can still ship in the archive, and a person writes its step by hand.
