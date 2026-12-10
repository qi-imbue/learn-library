A step holds each lock it names in one of two ways: [[cite:configlocks]]

| written | holds | runs beside |
|---|---|---|
| `locks = ["cpu"]` | one slot | other holders, up to `slots` in all |
| `locks = { cpu = "exclusive" }` | every slot | no other holder of `cpu` |

The runner starts an exclusive holder only when no step holds the lock at all. While it runs, no step that holds the lock in either way starts. [[cite:tick]]

The table form names any lock, declared or default: `locks = { gpu = "exclusive" }` holds a declared `gpu` lock alone. [[cite:configmodel]]
