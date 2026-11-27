The sync printed `changed its output` because `copy-notes` reported no **version**. A step reports one as its last stdout line. Add these two lines to the end of `copy-notes`:

```sh
version=$(cat "$out"/notes/*.md | shasum | cut -c1-16)
echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"$version\"}]}"
```

The runner never opens a step's output. It compares versions for equality, nothing more. [[cite:readme]]

- Two runs that leave the same data must report the same version.
- A timestamp or a run id is not a version.
- With no version, every success counts as a change, and everything downstream runs again. [[cite:protocol]]
