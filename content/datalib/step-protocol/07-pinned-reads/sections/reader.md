`imbue-datalib-reader` is a Python package that carries the doltlite library and reads a store with it. Install it into a virtual environment:

```sh
python3 -m venv ~/dl-demo/venv
~/dl-demo/venv/bin/pip install imbue-datalib-reader
```

- Take the version of your Datalib, which `datalib-pipeline --version` prints. [[cite:reader]] A build from a checkout prints `dev`; this chapter used `0.61.0` from PyPI.
- It only reads. A statement that would write fails, and the store is left byte-identical. [[cite:reader]]
- `Store(path)` opens the store's latest sealed state. `Store(path, commit)` opens it as it was at one commit. [[cite:reader]]
- `query` returns a list of rows. Each row is a tuple, and the list's `columns` names the columns. [[cite:reader]]
