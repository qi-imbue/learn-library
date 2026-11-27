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
| adds `"needs_rerun":true` | runs it again after the pass |
| fails as `incompatible` | turns the step off |

A step's `--prepare` waits for those upstream of it. Up to four run at once, beside ordinary runs. [[cite:readme]]
