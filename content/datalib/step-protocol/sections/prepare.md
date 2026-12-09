Each time the loop starts, it runs every step whose program declares `prepare` once, with `--prepare` appended. In `make-report`, add this at the top of `main`, rebuild, and declare the verb: [[cite:protocol]]

```rust
if env::args().nth(1).as_deref() == Some("--prepare") {
    return; // report.txt has one shape: nothing to bring up to date
}
```

```toml
[[programs]]
command = "make-report"
verbs = ["prepare"]
```

| the step | the runner |
|---|---|
| exits 0, reports nothing | nothing to do |
| reports a new version | keeps the last success; readers become stale |
| adds `"needs_rerun":true` | runs it again; the upgrade lasts until it has |
| fails as `incompatible` | turns the step off |

`--prepare` may also print one `needs_file` line per file its runs read but do not make, such as a model pinned by repo, revision and sha256; the runner then downloads each file before every run, so the step can run with `network = "none"`. [[cite:protocol]]

A step's `--prepare` waits for those upstream of it, and up to four run at once. A step below one still preparing waits (`waiting_for: prepare`), and a sync asked for during the upgrade waits for it to end. [[cite:readme]]
