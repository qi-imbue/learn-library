In chapter 1's pipeline, `activity/commits` runs `git-commits` and `activity/weekly` runs `weekly-activity`. The runner sends a verb only to a program that declares it, in a `[[programs]]` entry. A program that ignores its arguments is then never sent one. [[cite:protocol]]

```toml
[[programs]]
command = "weekly-activity"
verbs = ["check"]
```

Add it to `config.toml` above the `[[groups]]` entry. A step's program is the first word of its `command`. [[cite:configlib]]

| verb | the runner sends it when | for a program without it, the runner |
|---|---|---|
| `--check` | `datalib-pipeline check` runs, or the app saves the config | checks no params before a run |
| `--reset` | someone resets the step | deletes the step's tree itself |
| `--prepare` | the loop starts | does nothing |
| `--collect`, `--compact` | someone compacts the library | does nothing |

A verb's invocation gets the same environment and params as a run. It does the verb's work and nothing else. [[cite:protocol]]
