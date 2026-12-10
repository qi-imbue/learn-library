`--prepare` is sent **each time the loop starts**, once to each step whose program declares it. [[cite:readme]] The loop is the part of the runner that carries out sync requests, resets and compactions.

| command | starts a loop, so runs `--prepare` |
|---|---|
| `datalib-pipeline serve` (the app runs it) | yes, as it starts |
| `sync`, `reset`, `compact`, with no loop running | yes: each runs a loop until nothing is open |
| `sync` while `serve` runs | no: it hands its request to that loop |
| `check`, `status`, `turn-on` | no |

- A step's `--prepare` starts after the `--prepare` of every step upstream of it has exited. Up to four run at once. [[cite:readme]]
- Neither the step nor any step downstream of it starts a run until its `--prepare` has exited. [[cite:readme]]
- A reset or compaction asked for on the command line is carried out before its loop's `--prepare`.
- The runner cannot tell whether a program changed since the last start. `--prepare` must exit quickly when there is nothing to do. [[cite:protocol]]
