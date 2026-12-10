Restart the server with `--quota 2`, then sync:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/builds                  failed (incomplete): step activity/builds exited with exit status: 1: HTTP 429 after 2 of 5 pages
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ datalib-pipeline status .
owed activity/builds  3  as of invocation 01a260a6-5978-7521-9c48-6e6620c68db2
```

- **What `queued` held when the step failed becomes what it `owed`.** Here that is 3 pages. A step that succeeds owes nothing. [[cite:readme]]
- **`status` lists it**, and the app shows it on the step's row. [[cite:cli]]
- **The next invocation to end replaces it.** One more sync, with the quota now used up, failed `rate_limited` before it reported any `queued`. `status` then said `nothing owed`. [[cite:readme]]
