Two tables in `config.toml` set variables directly: [[cite:protocol]]

- **`[env]`**, at the top level, sets variables for every step.
- **`env`**, on a step, sets variables for that step alone.

```toml
[[steps]]
id = "activity/env"
command = "sh -c 'echo A=$A B=$B'"
env = { B = "from the step" }

[env]
A = "from [env]"
B = "from [env]"
```

```text
$ A=exported B=exported DATALIB_CHILD_ENV=A,B datalib-pipeline sync . activity/env 2>&1 | grep '"stdout"'
{"event":"log","msg":"A=from [env] B=from the step",…}
```

- Both tables are written in `config.toml`, so they suit settings, not secrets.
- A step's `env` is part of its fingerprint, so changing it runs the step again. [[cite:protocol]]
- `[env]` is not. Changing a value in it ran nothing again here.
