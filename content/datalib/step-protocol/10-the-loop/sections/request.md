Run one ordinary sync, as in chapter 1, then read the `requests` table of `system/supervisor.sqlite`:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
$ sqlite3 -line system/supervisor.sqlite \
    "select id, roots, opened_by, opened_at_utc, closed_at_utc, outcome from requests"
           id: 01a26070-68f6-71f2-8f0d-3d0b2498278a
        roots: ["activity/commits"]
    opened_by: cli
opened_at_utc: 2026-12-10T14:51:49.366483+00:00
closed_at_utc: 2026-12-10T14:51:49.574479+00:00
      outcome: done
```

- A **request** is one row in this table. `sync` wrote it before anything ran. [[cite:readme]]
- `roots` are the steps the sync named. Given none, they are every step with no inputs. The request's **scope** is its roots and everything downstream of them. [[cite:readme]]
- `opened_by` is `sync`'s `--by` flag, `cli` by default. [[cite:cli]]
- `outcome` is `done`, `failed` or `stopped` once the request closes. [[cite:readme]]
