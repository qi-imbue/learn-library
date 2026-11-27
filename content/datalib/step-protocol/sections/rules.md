The runner's correctness rests on three rules: [[cite:protocol]]

1. **Write only under your own tree.**
2. **Be idempotent.** A retry or a re-run simply starts the program again.
3. **A commit is a correct state.** Readers read what a step committed, at once. So a step never leaves a half-written tree, on any path: success, failure, interrupt or crash.

`copy-notes` follows rule 3. It copies into `.new` inside its tree, then swaps `.new` for `notes` with one rename. A crash mid-copy leaves the old `notes` whole. [[cite:protocol]]

Only a short list of the runner's own environment reaches a step. `NOTES_DIR` reached `copy-notes` because the step's `env` set it. [[cite:protocol]]
