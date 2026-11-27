The runner may also start a step with one **verb** appended: `--reset`, `--prepare`, `--compact`, `--collect` or `--check`. It sends one only to a program that declares it. Append: [[cite:protocol]]

```toml
[[programs]]
command = "count-words"
verbs = ["check", "reset"]
```

A program is the first word of a step's `command`. In `count-words`, after `params` is read, handle the two verbs (add `shutil` and `sys` to the imports):

```python
verb = sys.argv[1] if len(sys.argv) > 1 else None
if verb == "--check":
    if not isinstance(params.get("min_length", 1), int):
        sys.exit("min_length must be a whole number")
    sys.exit(0)
if verb == "--reset":
    shutil.rmtree(out, ignore_errors=True)
    sys.exit(0)
```
