stderr is for people. Every line on it is kept as a log line. [[cite:protocol]]

- When a step fails, its last few stderr lines become its error message.
- A tracing-JSON line is unwrapped, so its message and level become columns.
- **Flush per line.** The runner sets `PYTHONUNBUFFERED=1` for Python. A C program must flush stdout itself.

Everything a step prints lands in `system/runs/runs.sqlite`, plain SQLite. Each process the runner starts is an **invocation**, filed under every request it served. A step finds its own id in `DATALIB_DAG_INVOCATION_ID`. The store keeps a row per log line and the newest value of each metric, per invocation. The Manage screen and its Runs card read it. [[cite:protocol]]
