`datalib-package.toml`, without the `[artifacts]` table that packing adds:

```toml
schema = 1
name = "Git activity"
version = "0.1.0"
description = "Every commit of a git repository, and a count per ISO week."
step_protocol = 1

[[sources]]
type = "git_activity"
probe = "bin/probe-git"
commands = { ingest = "bin/git-commits" }

[sources.wizard]
label = "Git repository"
sections = [{ heading = "Which repository?", fields = ["repo"] }]
fields = [{ kind = "text", target = "repo", label = "Repository folder", required = true }]
```

- `type` becomes the `type` of the group a new source gets. [[cite:packages]]
- A command's first word is a path inside the unpacked archive. [[cite:packages]]
- `wizard` is the "Add source" form, written in the same shape as a built-in source's. `target = "repo"` makes the typed value `params.repo` on the ingest step. [[cite:packages]]
