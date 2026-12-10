A **`log`** event is one line for the log. `msg` is required; `level`, `target` and `fields` are optional. [[cite:protocol]] Add one after the loop. Two `printf` calls write it as one line, with no escaping inside the single quotes:

```sh
printf '{"event":"log","step":"%s","level":"info","msg":"read every repository",' "$out"
printf '"fields":{"repos":%d,"commits":%d}}\n' "$#" "$total"
```

- **`level`** is one of `trace`, `debug`, `info`, `warn` and `error`. Every level is kept. [[cite:protocol]] [[cite:logging]]
- **`fields`** holds values a reader can filter on. Write `"repos":5` as a field, and keep the number out of the sentence. [[cite:logging]]
- **`target`** names the part of the program that wrote the line. Set it. A `log` event without a `target` is stored under the runner's own target, `datalib_dag::runner`, and the runner's process is recorded as its author.

The run store keeps the line as:

```text
level  target               msg                    fields
info   datalib_dag::runner  read every repository  {"commits":21,"repos":5}
```
