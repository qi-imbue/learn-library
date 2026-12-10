**`stage`** says which stage of the work noticed the problem. The fix is in a different place for each. [[cite:problems_rs]]

| `stage` | the problem was noticed while |
|---|---|
| `fetch` | fetching the record from upstream |
| `parse` | deserializing the stored payload |
| `render` | projecting it to markdown |
| `datalib_node` | building the record's row in the grid |
| `time_series` | reading a source's time series |
| `occurrences` | listing a calendar's occurrences |
| `embed` | embedding a record for search by meaning |
| `run` | running the step's process as a whole, outside any one record |

**`scope_kind`** says what `scope_key` holds: [[cite:problems_rs]]

| `scope_kind` | `scope_key` holds |
|---|---|
| `entity` | the step's own key: `<table>:<id>`, `file:<path>`, `listing:<name>`, `phase:<name>` |
| `markdown` | the id of the document the record belongs to |

Reading a repository is fetching from upstream, so `git-commits` uses `fetch` and `entity`.
