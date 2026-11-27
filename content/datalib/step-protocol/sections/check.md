`check`, and the app on every config save, run each step whose program declares `check` with `--check` appended. The step reads its params, writes nothing, and exits. [[cite:protocol]]

Set `min_length = "four"` and check:

```text
$ PATH="$PWD/system/bin:$PATH" datalib-pipeline check .
./config.toml:23:1: rejected: step "notes/count": its program would
  refuse its params: … min_length must be a whole number
$ echo $?
2
```

- A refusal points at the step's line, and the app won't save the config.
- Likely mistakes that still run go in the outcome's `warnings` instead.

On `main` today, `check` does not put `system/bin/` on a step's `PATH`, so the `PATH=` prefix is needed. A fix is in review.
