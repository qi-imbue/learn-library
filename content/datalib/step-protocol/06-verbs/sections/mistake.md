`exclude_authors` must be a list. Write it as a string by mistake:

```toml
[steps.params]
exclude_authors = "dependabot[bot]"
```

Chapter 1's `weekly-activity` calls `set()` on it. In Python, `set("dependabot[bot]")` is a set of single characters, so no author matches it. The sync succeeds:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/weekly                  succeeded, changed its output
$ cat activity/weekly/weekly.tsv
2026-W44	1
2026-W45	2
2026-W47	1
2026-W50	2
```

The bot's two commits are now counted. Nothing reported an error.
