`serve`'s stderr carries only what no store holds. A parent process reads it from a pipe. Everything else it reads from `system/supervisor.sqlite` and the run store. [[cite:serve-event]]

| event | means |
|---|---|
| `holding` | this process holds `runner-lock`; the loop is its from here on |
| `busy` | it took on work while none was open |
| `idle` | nothing is open and nothing runs |
| `run_store_written` | it wrote to `system/runs/runs.sqlite` |

- `idle` comes after every invocation's end is written to the run store. A parent that sees `idle` and reads the run store finds every result there. [[cite:readme]]
- `run_store_written` tells a reader showing the run store to read it again. A filesystem watch would report the same write, but later. [[cite:readme]]
- `serve`'s own log lines go to the run store, as a `dag` process attached to no invocation. [[cite:readme]]
