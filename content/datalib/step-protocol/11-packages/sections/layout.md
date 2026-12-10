Start from chapter 1's two programs. The package's folder, before packing:

```text
datalib-git-activity/
  datalib-package.toml
  build/any/bin/git-commits
  build/any/bin/weekly-activity
  build/any/bin/probe-git
```

- `build/<platform>/` holds one build per platform. `any` is a build that runs everywhere, which suits scripts. [[cite:packages]]
- `probe-git` answers the form's "Check connection" button; a later level writes it.

One line of `git-commits` changes. Chapter 1 gave it the repository on the command line. A package's command comes from its manifest, and the form writes what a person types into the step's params, so it reads the repository from there: [[cite:packages]]

```sh
repo=$(python3 -c 'import json, os; print(json.loads(os.environ["DATALIB_DAG_PARAMS"])["repo"])')
```

`weekly-activity` is copied unchanged.
