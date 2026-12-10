The config's two `[[programs]]` entries, with every verb this chapter added:

```toml
[[programs]]
command = "weekly-activity"
verbs = ["check", "prepare", "collect", "compact"]

[[programs]]
command = "git-commits"
verbs = ["reset"]
```

| verb | what the program did |
|---|---|
| `--check` | refused a param of the wrong type or an unknown key; warned on an empty list |
| `--reset` | `git-commits` left an empty `commits.tsv` |
| `--prepare` | converted `weekly.tsv`, asked for a run, or refused a newer shape |
| `--collect`, `--compact` | ran `VACUUM` and reported `store_bytes` |

Each verb's invocation did that verb's work, printed at most one outcome line, and exited. A program that declares none of them is still a valid step.
