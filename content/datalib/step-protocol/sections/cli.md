From the data root:

```sh
$ datalib-pipeline check .
./config.toml: 1 step(s), 0 applet(s)
$ datalib-pipeline sync . 2>/dev/null
notes/copy                       succeeded, changed its output
$ datalib-pipeline status .
idle: no open requests, no steps turned off, nothing owed
```

- `check` reports every config problem as `file:line:col`. [[cite:cli]]
- `sync` syncs the named steps and everything downstream, then prints one line per step it reached. With no step named, it syncs every step that has no inputs. Its stderr is a stream of JSON events, one pair per process it starts (`invocation_start`, `invocation_end`); `2>/dev/null` hides it. [[cite:cli]]
- `stop`, `turn-off` and `turn-on` ask the loop to stop a sync or leave a step out. [[cite:cli]]

A sync is a **request**: a row in `system/supervisor.sqlite`. With the app open, its loop serves it. Otherwise the CLI runs that same loop until nothing is left. [[cite:readme]]
