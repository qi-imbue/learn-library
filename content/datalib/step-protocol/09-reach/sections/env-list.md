The 22 variables that reached `activity/env` (a step whose command is `env`) come from two places.

**What the runner sets for each step:** [[cite:protocol]] [[cite:subprocess]]

- the `DATALIB_DAG_*` variables and `DATALIB_READS`, which say who the step is and what it reads;
- `DATALIB_PARENT_PIPE`, the descriptor that closes if the runner dies;
- `PATH`, with the binary directory and `system/bin/` first;
- `PYTHONUNBUFFERED=1`, `RUST_LOG`, and on macOS `MallocLargeCache=0`.

**A short list from the runner's own environment:** [[cite:env]]

- what any program needs: `HOME`, `USER`, `TMPDIR`, the locale (`LANG`, every `LC_*`) and `TZ`;
- proxy and certificate settings, such as `HTTPS_PROXY` and `SSL_CERT_FILE`;
- latchkey's `LATCHKEY_*` variables, and what latchkey reads;
- how this build logs and finds its runtime.

Nothing else reaches a step: not another tool's token, and not the app server's own API token. [[cite:protocol]]
