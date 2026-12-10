The Manage screen reads three metric names: [[cite:protocol]]

| name | what it counts | where it shows |
|---|---|---|
| `items` | the things the whole output holds, not this run's | the Items column and its sparkline |
| `documents` | the documents those items sit in | the Items cell's hover |
| `problems`, labelled `severity=error` or `severity=warning` | what the step could not do | a grey count after the row's name |

`git-commits` holds commits, so `items` is the number of lines in `commits.tsv`. After the loop, `total` is that number:

```sh
echo "{\"event\":\"metric\",\"step\":\"$out\",\"name\":\"items\",\"value\":$total}"
```

After a sync, `activity/commits` and its group show `21 items`. `commits.tsv` is one file, not documents, so the step sends no `documents`.

Send each of these names on every run, zero included. The screen shows the newest value the step reported, so a name left out keeps the previous run's value. [[cite:protocol]]
