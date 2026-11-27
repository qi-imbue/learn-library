Append to `config.toml`:

```toml
[[steps]]
id = "notes/count"
command = "count-words"
inputs = ["notes/copy"]

[steps.params]
min_length = 4
```

- `inputs` is an edge of the DAG. The step reads `notes/copy`'s tree, which arrives in `DATALIB_DAG_INPUTS`. [[cite:protocol]]
- `params` is any TOML the program wants. It arrives as JSON in `DATALIB_DAG_PARAMS`. [[cite:protocol]]
- A `[steps.params]` header must come after the step's plain keys. In TOML, a table header ends the table above it. [[cite:protocol]]
