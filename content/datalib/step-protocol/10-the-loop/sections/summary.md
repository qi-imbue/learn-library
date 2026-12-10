What this chapter's processes did, and through what: [[cite:readme]]

| who | writes | learns of changes by |
|---|---|---|
| `serve` | `runner-lock`, the `steps`, `sinks` and `invocations` tables, the run store | its FIFOs |
| `sync`, `stop`, `turn-off`, `turn-on` | adds, updates or deletes a row of `requests` or `turned_off` | its FIFOs (`sync` only) |
| `status`, `sqlite3` | nothing | reading the store when run |
| `datalib-http` | `system/lock`; it runs `serve` as its child | its FIFO, and a watch on `config.toml` |

- A sync is a request row. Whoever holds `runner-lock` runs it.
- Every commit to `system/supervisor.sqlite` is announced to the FIFOs. Nothing wakes an idle loop on a timer except the 30-second backstop.
- A standalone `serve` uses a config edit only once `config changed` is announced, or a request names a step it lacks.
- Stop every `serve` you started with Ctrl-C. Its steps get SIGINT, and its open requests wait for the next loop. [[cite:cli]]
