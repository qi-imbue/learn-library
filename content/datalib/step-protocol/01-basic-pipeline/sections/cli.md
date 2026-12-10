From the data root:

```text
$ datalib-pipeline check .
./config.toml: 1 step(s), 0 applet(s)
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
$ datalib-pipeline status .
idle: no open requests, no steps turned off, nothing owed
```

- **`check`** loads the config and reports each problem in it as `file:line:col`. [[cite:cli]]
- **`sync`** syncs the steps it is given and everything downstream of them. Given none, it syncs every step that has no inputs. It prints one line per step at the end. [[cite:cli]]
- **`status`** prints the open sync requests, the steps turned off, and what each step still owes. [[cite:cli]]

`commits.tsv` is now in `activity/commits/`.
