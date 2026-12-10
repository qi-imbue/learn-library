`sync --help` describes `--parallelism` as "Run at most this many steps at once". [[cite:cli]] With the whole config, `--parallelism 1` ran two steps at once for most of the sync:

```diagram
{ "type": "svg", "src": "assets/parallelism-1.svg" }
```

- `network` and `cpu` each had 1 slot, so one holder of each ran at a time.
- `tracker-api` keeps its own 1 slot, whatever `--parallelism` says. The tracker steps hold only `tracker-api`, so they ran beside a `network` holder and a `cpu` holder.

`--parallelism N` bounds each default lock at N. The number of steps running at once can reach N for `network`, plus N for `cpu`, plus every step that holds only declared locks. [[cite:scheduler]]
