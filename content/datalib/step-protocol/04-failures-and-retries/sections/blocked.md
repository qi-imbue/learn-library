In a new data root with the same config, sync only `activity/builds` while the server's quota is used up:

```text
$ datalib-pipeline sync . activity/builds 2>/dev/null
activity/builds                  failed (rate_limited, 3 attempts): step activity/builds exited with exit status: 1: HTTP 429: too many requests
activity/summary                 blocked: a step it reads has published nothing
```

- **A step none of whose inputs has ever published is `blocked`.** It is not started, since it has nothing to read. [[cite:readme]]
- **`blocked` is not a failure of `activity/summary`.** Nothing is wrong with it; the fix is upstream. [[cite:readme]]
- `activity/weekly` is outside this sync, and has never run in this root, so neither input has published.
