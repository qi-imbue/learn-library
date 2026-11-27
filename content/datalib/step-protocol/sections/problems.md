A **problem** is one thing a step could not fully do. In the `count-words` loop, read each file like this:

```python
    try:
        text = f.read_text()
    except UnicodeDecodeError:
        emit("problem", stage="parse", scope_kind="entity",
             scope_key=f"file:{f.name}", outcome="dropped",
             reason="undeserializable", severity="warning", sample="not UTF-8")
        text = ""
```

After the loop, add `emit("covered", kind="all")`. Then add a file that isn't UTF-8, and sync:

```sh
printf '\xff\xfe bad' > ~/dl-demo/notes/broken.md
```

The runner writes the row to `notes/count/problems.sqlite`. `covered` says what this run checked again, so a problem it no longer finds is cleared. [[cite:protocol]]
