The `out/` folder (the manifest and its archive) is what gets published. A person adds the package by typing one of these: [[cite:packages]] [[cite:source]]

| they type | the manifest fetched |
|---|---|
| `github:you/datalib-git-activity` | the latest GitHub release's `datalib-package.toml` |
| `github:you/datalib-git-activity@v0.1.0` | that release's |
| `https://…/datalib-package.toml` | that file, from any host |
| `file:///…/datalib-package.toml` | a file on this machine, for a package being developed |

- For GitHub, upload both files of `out/` as the assets of one release.
- A git URL is not a package. `git@github.com:you/x.git` is refused, and `https://github.com/you/x.git` is fetched as a manifest and fails. `http://` is refused too.
- `github:qi-imbue/datalib-hello`, with no tag, was recorded as `https://github.com/qi-imbue/datalib-hello/releases/download/v0.3.0/datalib-package.toml`: a fixed release, never "latest". [[cite:packages]]
- A `file://` manifest may name `file://` archives. A published one may not, so it cannot point at a file on the machine that fetches it. [[cite:packages]]
