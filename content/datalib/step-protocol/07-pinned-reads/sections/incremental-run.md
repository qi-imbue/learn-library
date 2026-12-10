The first run reads every note. Then link one more note to `Zettelkasten`, and delete one that linked to it:

```text
$ printf 'Compare [[Zettelkasten]].\n' >> "/Users/you/notes/ideas/Second brain.md"
$ datalib-pipeline sync . markdown/ingest 2>/dev/null
markdown/ingest                  succeeded, changed its output
notes/backlinks                  succeeded, changed its output
$ rm /Users/you/notes/journal/2019-02-01.md
$ datalib-pipeline sync . markdown/ingest 2>/dev/null
…
$ grep '^Zettelkasten' notes/backlinks/backlinks.tsv
Zettelkasten	ideas/Second brain.md
Zettelkasten	journal/2019-07-16.md
Zettelkasten	journal/2025-01-29.md
```

The step's log lines for the three runs:

```text
read 3000 notes at b83c641b
read 1 notes at 42d524fe
read 1 notes at cda3f3c1
```

Adding `code_version = "2"` later ran it again, and it read 0 notes: the program and the input were the same, so the diff was empty.
