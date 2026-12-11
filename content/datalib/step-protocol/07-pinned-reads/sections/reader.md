`imbue-datalib-reader` is a Python package that carries the doltlite library and reads a store with it. This chapter runs its Python with [uv](https://docs.astral.sh/uv/), which installs the package for each script. Each script names the package in a comment block at its top:

```python
# /// script
# dependencies = ["imbue-datalib-reader==0.61.0"]
# ///
```

- `uv run` reads that block, builds an environment with the package in it the first time, and reuses that environment on later runs.
- The block's format is Python's standard for a script's dependencies (PEP 723), not something of uv's own.
- Pin the reader to the version of your Datalib, which `datalib-pipeline --version` prints. [[cite:reader]] A build from a checkout prints `dev`; this chapter used `0.61.0` from PyPI.

About the reader itself:

- It only reads. A statement that would write fails, and the store is left byte-identical. [[cite:reader]]
- `Store(path)` opens the store's latest sealed state. `Store(path, commit)` opens it as it was at one commit. [[cite:reader]]
- `query` returns a list of rows. Each row is a tuple, and the list's `columns` names the columns. [[cite:reader]]
