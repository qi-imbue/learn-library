**`outcome`** says what happened to the record. [[cite:problems_rs]]

| `outcome` | the record |
|---|---|
| `dropped` | did not reach the index at all |
| `nulled` | reached it with at least one field discarded |
| `ok` | reached it intact: a finding that claims nothing was lost |

**`severity`** says how loudly the app shows the problem. [[cite:problems_rs]]

| `severity` | shown as | default for outcome |
|---|---|---|
| `error` | the red count on a Manage row | `dropped` |
| `warning` | the yellow count | `nulled` |
| `info` | a grid filter, never a count | `ok` |

The commits of `infar` were lost, so the line says `dropped` and leaves out `severity`. The row is stored with `severity` `error`.
