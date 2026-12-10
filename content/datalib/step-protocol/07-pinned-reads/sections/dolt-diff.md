The store itself says what moved. Every table has a diff function, `dolt_diff_<table>(from, to)`, that compares two commits: [[cite:doltlite]]

```sql
SELECT diff_type, from_id, to_id
  FROM dolt_diff_markdown_files(:commit_read_last, :commit_now)
```

It returns one row per note that differs. One row from each of three pairs of commits in this store:

```text
('modified', 'ideas/Second brain.md', 'ideas/Second brain.md')
('removed', 'journal/2019-02-01.md', None)
('added', None, 'cooking/Braising.md')
```

- `diff_type` is `added`, `modified` or `removed`. Each column comes twice, as `from_<col>` and `to_<col>`, so `to_text` is a note's new text. [[cite:doltlite]]
- An added note has no `from_id`, and a removed one has no `to_id`.
- Pass the two commits as arguments. A filter on `from_commit` or `to_commit` instead filters a walk over adjacent commits, and matches nothing for two commits far apart. [[cite:doltlite]]

To diff, the step must remember the commit it read last. It keeps that in its own tree, in a file `state.json`.
