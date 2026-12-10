The `problem` line, one key per line:

```json
{
  "event": "problem",
  "stage": "fetch",
  "scope_kind": "entity",
  "scope_key": "repo:/Users/you/src/infar",
  "outcome": "dropped",
  "reason": "not_found",
  "sample": "not a git repository"
}
```

- **`stage`**, **`scope_kind`**, **`outcome`** and **`reason`** are required. Each takes one value from a fixed list. [[cite:problems_rs]]
- **`scope_key`** says what the problem is about, in the step's own terms. The convention is `<table>:<id>` for a record and `file:<path>` for a file. [[cite:protocol]] Here the "table" is `repo` and the id is the path.
- **`sample`** says what happened, in a few words. [[cite:problems_rs]]
- **`severity`** is optional. The next levels list its values and its default.
- Optional keys say what the problem is about upstream: `upstream_entity_kind`, `upstream_id` and `upstream_account`. Others are `item_uuid`, `field`, `path` and `rule`. [[cite:protocol]]
