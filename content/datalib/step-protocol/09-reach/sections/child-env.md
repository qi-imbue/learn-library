A program that reads a fixed variable, with no params naming it, gets it through **`DATALIB_CHILD_ENV`**: a comma-separated list of names, set where the runner or the server starts. [[cite:protocol]]

A step that prints the names of the `API*` variables it received:

```toml
[[steps]]
id = "activity/env"
command = "sh -c 'env | cut -d= -f1 | grep API || echo none'"
```

```text
$ export API_TOKEN=s3cret-example
$ datalib-pipeline sync . activity/env 2>&1 | grep '"stdout"'
{"event":"log","msg":"none",…}
$ DATALIB_CHILD_ENV=API_TOKEN datalib-pipeline sync . activity/env 2>&1 | grep '"stdout"'
{"event":"log","msg":"API_TOKEN",…}
```

- A name in `DATALIB_CHILD_ENV` reaches every step and every applet. [[cite:env]]
- A `_env_var` key in params reaches only the step whose params hold it. Prefer it for a secret.
