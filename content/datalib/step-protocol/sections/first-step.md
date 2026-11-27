Put two notes in `~/dl-demo/notes/`, such as `todo.md` with `The report is late.` Then save this as `~/dl-demo/root/system/bin/copy-notes`, and `chmod +x` it:

```sh
#!/bin/sh
set -e
out="$DATALIB_DAG_STEP"
mkdir -p "$out/.new"
cp "$NOTES_DIR"/*.md "$out/.new/"
rm -rf "$out/notes"
mv "$out/.new" "$out/notes"
```

Append to `config.toml`, with your home directory in place of `/Users/you`:

```toml
[[groups]]
id = "notes"

[[steps]]
id = "notes/copy"
command = "copy-notes"
env = { NOTES_DIR = "/Users/you/dl-demo/notes" }
```

`system/bin/` is on every step's `PATH`, so `command` can name the program bare. [[cite:protocol]]
