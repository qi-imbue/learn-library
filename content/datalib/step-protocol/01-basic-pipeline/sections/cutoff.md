Now make a commit as the bot that `activity/weekly` excludes:

```text
$ git -c user.name='dependabot[bot]' commit --allow-empty -m bump
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, output unchanged
```

- `HEAD` moved, so `activity/weekly` ran.
- The bot's commit was excluded, so `weekly.tsv` came out the same. Its hash, the version, came out the same too.
- A step that read `activity/weekly` would be skipped. A version that tracks content stops a change from spreading any further than it has an effect.
