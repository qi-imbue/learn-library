So far the step starts only after a download ends. A producer that seals part of its output while it still runs says so with a `checkpoint` event on stdout: [[cite:protocol]]

```json
{"event":"checkpoint","step":"me","version":"a1b2c3","rows":340}
```

- `version` is the version of what it just sealed: for a store, a commit. The runner records it, so a kill keeps what was sealed. [[cite:protocol]]
- `rows` is how many rows that seal added. [[cite:protocol]]

**The Markdown download sends no checkpoints.** It commits once, at the end of each run. `datalib-step` reads `DATALIB_STEP_CHECKPOINT_CADENCE` from `[env]`, and `"0"` makes it seal at every consistent point. [[cite:protocol]] With it set, a sync that changed 84 notes still sent no `checkpoint`, and added one commit:

```text
3698ae03 download markdown: files=2999 added=0 changed=84 …
```
