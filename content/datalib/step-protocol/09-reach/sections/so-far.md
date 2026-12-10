What each need from this chapter's opening (keep `activity/weekly` off the network, hand an API step its token) is written as:

| to | write |
|---|---|
| keep a step off the network | `network = "none"` on the step |
| hand a step a secret | the variable's name under a params key ending in `_env_var` |
| hand every step a variable from outside | its name in `DATALIB_CHILD_ENV`, where the runner starts |
| set a variable for every step | `[env]` |
| set a variable for one step | `env = { … }` on the step |
| write a temp file | a path under `$TMPDIR` |
| read a pinned file with no network | a `needs_file` line from `--prepare` |

The two steps from the opening now carry one line each: `network = "none"` on `activity/weekly`, and `token_env_var = "API_TOKEN"` in `activity/api`'s params.
