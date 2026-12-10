**Flush stdout after every line.** [[cite:protocol]]

A program whose stdout is a pipe often collects its output in blocks of about 4 KB and writes each block at once. The runner then receives the progress events late, in lumps, long after the stderr lines written beside them. [[cite:protocol]]

| program | what to do |
|---|---|
| `sh` | nothing: each `echo` is written at once |
| Python | nothing: the runner sets `PYTHONUNBUFFERED=1` |
| Rust | nothing: its stdout is flushed at each line break |
| C, using stdio | call `fflush(stdout)` after each line, or `setvbuf(stdout, NULL, _IOLBF, 0)` once |

[[cite:protocol]]

The `PYTHONUNBUFFERED=1` setting reaches only Python. A tool such as `awk` or `grep` inside a shell step still writes in blocks when its stdout is a pipe.
