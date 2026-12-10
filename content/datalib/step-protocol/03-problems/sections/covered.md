A **`covered`** line says what this run checked again. When the run ends, every problem it covered and did not find again is deleted. [[cite:protocol]]

Print one after the loop, before the outcome line:

```sh
mv "$out/commits.tsv.new" "$out/commits.tsv"
echo '{"event":"covered","kind":"all"}'
```

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ sqlite3 activity/commits/problems.sqlite "SELECT count(*) FROM problems"
0
```

- `"kind":"all"` covers every problem the step holds. [[cite:protocol]]
- A problem found again in the same run stays. With `infar` back in the config, the next run writes its row again. [[cite:step_problems]]
- `all` counts only when the run succeeds. [[cite:protocol]]
