A step gets `TMPDIR` from the runner's environment. Save this as `system/bin/show-tmp`, run it as a step, and start the runner with `TMPDIR` inside the library:

```sh
#!/bin/sh
echo "TMPDIR=$TMPDIR"
mktemp
mktemp "$TMPDIR/x.XXXXXX"
python3 -c 'import tempfile; print(tempfile.mkstemp()[1])'
```

```text
TMPDIR=/Users/you/dl-demo/root/system/tmp
/var/folders/…/T/tmp.h9Q7lrLrvE
/Users/you/dl-demo/root/system/tmp/x.qxaAHm
/Users/you/dl-demo/root/system/tmp/tmpz9aztug0
```

- macOS's `mktemp` ignores `TMPDIR`. Name the path instead: `mktemp "$TMPDIR/x.XXXXXX"`. [[cite:protocol]]
- Python's `tempfile`, Rust's and Node's temp-file calls follow `TMPDIR`. [[cite:security]]
- For a **protected library**, which the desktop app keeps in a folder macOS guards, the app starts the server with `TMPDIR` set to `<library>/system/tmp`. The server empties that folder at each start. A temp file written elsewhere holds the library's data outside that guard. [[cite:security]]
