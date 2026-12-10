Start from chapter 1's pipeline. The person running it now wants commit activity across **five repositories**, not one.

`git log` over a large repository takes a while, and five of them take five times as long. While the step runs, the app can say only that it is running. This chapter makes the step report how far along it is, what it counted, and what it is doing, and shows where each report lands.

The first change is in `config.toml`. The step's `command` lists every repository:

```toml
[[steps]]
id = "activity/commits"
command = """git-commits \
  /Users/you/src/app \
  /Users/you/src/api \
  /Users/you/src/docs \
  /Users/you/src/infra \
  /Users/you/src/web"""
```

In a TOML `"""` string, a backslash at the end of a line removes the line break and the indentation after it. [[cite:toml]] The command is therefore one line, split into words as before. [[cite:protocol]]
