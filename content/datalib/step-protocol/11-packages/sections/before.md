With the `[[packages]]` entry written and nothing unpacked yet, the config loads, but a sync fails: [[cite:packages]]

```text
$ datalib-pipeline check .
./config.toml: 2 step(s), 0 applet(s)
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 failed (data): spawn "…/bin/git-commits": No such file or directory (os error 2)
activity/weekly                  failed (data): spawn "…/bin/weekly-activity": No such file or directory (os error 2)
```

- The runner knows a package only as a path in a step's `command`. It never downloads one.
- With `datalib-http` running on the root, `datalib-pipeline sync` hands its request to the server's loop, which ran these steps.
