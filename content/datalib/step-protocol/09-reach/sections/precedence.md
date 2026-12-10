When two sources set one variable, the later one in this list wins: [[cite:subprocess]] [[cite:host]]

1. The runner's own environment: the short list, a `_env_var` key's variable, and `DATALIB_CHILD_ENV`.
2. What the runner sets: `DATALIB_DAG_*`, `PATH`, `PYTHONUNBUFFERED`, `MallocLargeCache`.
3. `[env]`.
4. The step's own `env`.

Two consequences, from one run:

```toml
[[steps]]
id = "activity/env"
command = "sh -c 'echo RUST_LOG=$RUST_LOG; echo STEP=$DATALIB_DAG_STEP'"
env = { DATALIB_DAG_STEP = "x/y" }

[env]
RUST_LOG = "warn"
```

```text
RUST_LOG=info,datalib=trace,…
STEP=x/y
```

- **`RUST_LOG` in `[env]` is replaced.** The runner sets it after `[env]`, from the config's `log_level`, or from a `RUST_LOG` it was itself started with. A step's own `env` can still set it. [[cite:host]]
- **A step's `env` can replace a variable the runner sets**, `DATALIB_DAG_STEP` included. Never set a `DATALIB_DAG_*` name.
