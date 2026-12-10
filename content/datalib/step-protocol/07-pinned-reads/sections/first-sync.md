The example folder holds 3000 generated notes in six folders. Each note has two `[[wiki links]]` and one markdown link to other notes.

```text
$ datalib-pipeline sync . markdown/ingest 2>/dev/null
markdown/ingest                  succeeded, changed its output
$ ls markdown/ingest
blobs.sqlite
entities.doltlite_db
entities.doltlite_db.lock
```

- `entities.doltlite_db` is the source's **raw store**. It holds every note's text. [[cite:rawstores]]
- It is a **doltlite** file: SQLite with git-like commits kept inside the file. A sync that changes something adds a commit. [[cite:doltlite]]
- `blobs.sqlite` holds the bytes of images in the folder. This folder has none. [[cite:rawstores]]
- The stock `sqlite3` program cannot open a doltlite file, and neither can Python's `sqlite3` module. [[cite:reader]]
