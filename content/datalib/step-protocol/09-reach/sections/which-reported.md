On macOS the runner learns of a refusal by reading the system log, which records some refusals and not others. Three attempts on a Mac to reach the local server, each from a step with `network = "none"`:

| command | what the step saw | row in `sandbox.sqlite` |
|---|---|---|
| `/usr/bin/python3 -c '…connect…'` | `PermissionError: [Errno 1]` | `process:Python`, `network-outbound remote:*:8765` |
| `curl -sS http://localhost:8765/` | `curl: (7) Failed to connect to localhost port 8765` | `process:curl`, `network-outbound remote:*:8765` |
| `python3 -c '…connect…'`, a Python installed by `uv` | `PermissionError: [Errno 1]` | none |

- The system log records every refusal of an Apple program, such as `/usr/bin/curl` or `/usr/bin/python3`. For any other program it records only a refusal that repeats an earlier one of the same kind. [[cite:configmodel]]
- On a Mac, a missing row means only that the log did not record the attempt. The attempt was refused all the same.
- On Linux the runner records every refused call itself, as `socket(AF_INET, SOCK_STREAM)`. [[cite:configmodel]]
