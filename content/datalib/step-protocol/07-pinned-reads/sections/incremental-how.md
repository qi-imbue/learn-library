Then, after `put("backlinks.tsv", text)`, save what the next run diffs from:

```python
put("state.json", json.dumps({"me": me, "commit": commit, "links": links}))
```

How the new code decides what to read:

- `me` is a hash of the program and its input. A first run, an edited program or another input finds no matching `me` in `state.json`, and reads every note.
- Otherwise it reads only the diff from the commit in `state.json` to the commit it was started against.
- Each row drops the note's old links. Unless the note is gone, it adds the note's new ones.
- `state.json` is written after `backlinks.tsv`, each by a rename. A crash between the two repeats the same diff on the next run, with the same result.
