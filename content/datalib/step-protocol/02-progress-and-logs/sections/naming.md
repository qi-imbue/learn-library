Name each metric the way **Prometheus** would. Prometheus is an open-source monitoring system, begun in 2012, whose documentation sets naming conventions for metrics. [[cite:prometheus-overview]] [[cite:prometheus]] The app serves every metric under its name at `GET /metrics`, and reads its type from the name. [[cite:protocol]]

| kind | name | example |
|---|---|---|
| **counter**: a running total that only grows within one invocation | ends in `_total` | `commits_read_total` |
| **gauge**: anything that can go down | no `_total` | `queued`, `items` |
| gauge: what the last pass did, replaced by the next pass | `last_pass_…` | `last_pass_rows_inserted` |

- A counter may start again from zero in the next invocation. [[cite:protocol]]
- A unit goes before the suffix, in base units: `fetched_bytes_total`, `wait_seconds_total`. [[cite:protocol]]
- Names are lower case with `_` between words. A **label** splits one name into series, for example `{"table":"messages"}`. Use a label for what varies, not one name per value. [[cite:protocol]]
