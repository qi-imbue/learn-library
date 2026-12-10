With the `[[programs]]` entry and the string param in place:

```text
$ datalib-pipeline check .
./config.toml:28:1: rejected: step "activity/weekly": its program would refuse its params: step activity/weekly exited with exit status: 1: exclude_authors must be a list of names, not str
  28 | [[steps]]
     | ^^^^^^^^^
./config.toml: 2 step(s), 0 applet(s)
$ echo $?
2
```

- `check` starts `weekly-activity --check` and runs nothing else. [[cite:check]]
- A refusal is reported at the step's `[[steps]]` line, and `check` exits 2. [[cite:cli]]
- The app runs the same check each time it saves a config, and does not write a config that a step refuses. [[cite:protocol]]
- `sync` does not run `--check`. With this config, `sync` starts `activity/weekly`, which fails with the same message. [[cite:check]]
