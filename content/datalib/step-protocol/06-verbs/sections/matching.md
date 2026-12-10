The runner compares the first word of each step's `command` with each `[[programs]]` entry's `command`, **as written**. [[cite:configlib]] Change only the step's command to the program's path:

```toml
[[steps]]
id = "activity/weekly"
command = "system/bin/weekly-activity"
```

The step runs the same file as before. Its first word is now `system/bin/weekly-activity`, which is not `weekly-activity`, so the step gets no verbs:

```text
$ datalib-pipeline check .
./config.toml: 2 step(s), 0 applet(s)
$ echo $?
0
```

The string param is still there, and nothing warns that the `[[programs]]` entry now applies to no step. Spell the program the same way in both places.
