stderr is for people. Every line on it is kept as a log line. [[cite:protocol]]

- When a step fails, its last few stderr lines become its error message.
- A tracing-JSON line is unwrapped, so its message and level become columns.
- **Flush per line.** The runner sets `PYTHONUNBUFFERED=1` for Python. A C program must flush stdout itself.

Everything a step prints lands in `system/runs/runs.sqlite`, plain SQLite: a row per log line and the newest value of each metric. The Manage screen reads it. [[cite:protocol]]
