A refusal can point at the key itself. When the message contains ``unknown field `<key>` ``, the way serde names an unknown key, `check` reports the line of that key under the step. [[cite:check]] [[cite:protocol]]

Add this loop to `weekly-activity`, before `exclude_authors` is read:

```python
for key in params:
    if key != "exclude_authors":
        sys.exit(f"unknown field `{key}`")
```

Then misspell the key as `exclude_author`:

```text
$ datalib-pipeline check .
./config.toml:35:1: rejected: step "activity/weekly": its program would refuse its params: step activity/weekly exited with exit status: 1: unknown field `exclude_author`
  35 | exclude_author = ["dependabot[bot]"]
     | ^^^^^^^^^^^^^^
./config.toml: 2 step(s), 0 applet(s)
```
