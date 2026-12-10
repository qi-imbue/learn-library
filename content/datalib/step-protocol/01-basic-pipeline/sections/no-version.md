A version must be a function of the output's content. [[cite:protocol]]

- **A timestamp or a run id is not a version.** It moves on every run, even when nothing changed.
- **Reporting no version is always safe.** Each success then counts as a change, and every step downstream runs again. The runner logs an `info` line saying so. [[cite:protocol]]
- **A hash of the output is the general answer.** When nothing as convenient as `HEAD` exists, hash the bytes the step wrote. The next step does that.
