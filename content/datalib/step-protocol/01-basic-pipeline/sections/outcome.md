A step tells the runner whether its output changed by printing a **version** on stdout, in an **outcome** line. Add these two lines to the end of `git-commits`:

```sh
head=$(git -C "$repo" rev-parse HEAD)
echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"$head\"}]}"
```

- The runner never opens a step's output. It only compares one version with the next, for equality. [[cite:protocol]]
- Two runs that leave the same data must report the same version. [[cite:protocol]]
- `HEAD`'s commit hash meets that rule here. `git log` lists exactly the commits reachable from `HEAD`, so the same `HEAD` always gives the same `commits.tsv`.
