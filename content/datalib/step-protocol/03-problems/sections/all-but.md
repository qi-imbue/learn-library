**`all_but`** is the opposite of `only`. A `records` line with `all_but` covers every id of the table except the ones it lists. It also counts when the run fails. [[cite:protocol]]

```json
{"event":"covered","kind":"records","table":"repo","all_but":["/Users/you/src/web"]}
```

A test step held two rows, `repo:…/api` and `repo:…/web`. It printed this line and exited with status 1. The `api` row was deleted, and the `web` row stayed.

The four kinds of `covered` line: [[cite:protocol]] [[cite:problems_rs]]

| `kind` | covers | counts on a failed run |
|---|---|---|
| `all` | every problem | no |
| `listings` | every `listing:` and `phase:` scope | no |
| `records`, with `table` | `<table>:<id>` scopes: all, `only` these, or `all_but` these | only with `only` or `all_but` |
| `files`, with `under` | `file:<path>` scopes under a folder, `all_but` these | only with `all_but` |
