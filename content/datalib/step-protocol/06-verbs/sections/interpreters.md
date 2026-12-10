The first word decides the program even when it is an interpreter. Run the step's script through `python3`:

```toml
[[steps]]
id = "activity/weekly"
command = "python3 system/bin/weekly-activity"
```

Now the step's program is `python3`. Its verbs come from a `[[programs]]` entry whose `command` is `python3`, and that entry applies to **every** step whose command starts with `python3`. [[cite:configcheck]] The same holds for `sh -c '…'`, whose program is `sh`.

An entry's `command` must be one word. Writing `command = "python3 system/bin/weekly-activity"` in `[[programs]]` drops the entry: [[cite:configcheck]]

```text
./config.toml: rejected: [[programs]] command "python3 system/bin/weekly-activity" is not one program: it names the first word of the steps' `command` it applies to
```

To give one script its own verbs, make it executable and name it as the first word.
