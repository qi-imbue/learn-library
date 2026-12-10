With the quota at 0, one `sync` runs the step three times:

```text
$ datalib-pipeline sync . activity/builds 2>sync.err
activity/builds                  failed (rate_limited, 3 attempts): step activity/builds exited with exit status: 1: HTTP 429: too many requests
```

The times are from `sync.err`'s `step_start` and `invocation_end` events:

```diagram
{ "type": "svg", "src": "assets/retry.svg" }
```

- **The wait is 1 second before the second attempt, and 2 seconds before the third.** [[cite:readme]]
- **Each attempt is a new process**, with an invocation id of its own. The runner hands it its number in `DATALIB_DAG_ATTEMPT`. A line before the loop, `print(f"attempt {os.environ['DATALIB_DAG_ATTEMPT']}")`, logged `attempt 1`, `attempt 2`, `attempt 3`. [[cite:protocol]]
- **Between attempts the step is `waiting`**, with `waiting_for` set to `backoff`. A step that reads it waits too, so none reads its tree between two attempts. [[cite:readme]]
