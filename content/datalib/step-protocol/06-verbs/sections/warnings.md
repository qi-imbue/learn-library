Some params run, but are probably a mistake. `--check` reports them in the outcome's `warnings`, one sentence each. The check and the app show them at the step's line, and refuse nothing. [[cite:protocol]]

```python
warnings = []
if "exclude_authors" in params and not exclude:
    warnings.append("exclude_authors is empty, so it does nothing; delete it")

if verb == "--check":
    print(json.dumps({"event": "outcome", "warnings": warnings, "outputs": []}))
    sys.exit(0)
```

With `exclude_authors = []`:

```text
$ datalib-pipeline check .
./config.toml:28:1: warning: step "activity/weekly": exclude_authors is empty, so it does nothing; delete it
  28 | [[steps]]
     | ^^^^^^^^^
./config.toml: 2 step(s), 0 applet(s)
$ echo $?
0
```
