Listing the library's packages, `GET /api/packages`, starts a fetch for every package the config names that is not unpacked here. Two listings a second apart: [[cite:packages]] [[cite:httppackages]]

```text
$ curl -s -H "Authorization: Bearer $TOKEN" $BASE/api/packages \
    | jq -c '.packages[] | {id, state, version: .manifest.version, used_by}'
{"id":"git-activity","state":"fetching","version":null,"used_by":["activity"]}
{"id":"git-activity","state":"installed","version":"0.1.0","used_by":["activity"]}
```

What the fetch left under the data root:

```text
system/packages/.lock
system/packages/73b12497d40a46d4/.datalib-installed
system/packages/73b12497d40a46d4/.datalib-package.toml
system/packages/73b12497d40a46d4/bin/git-commits
system/packages/73b12497d40a46d4/bin/probe-git
system/packages/73b12497d40a46d4/bin/weekly-activity
```

- `.datalib-installed` holds the platform it was unpacked for, `aarch64-apple-darwin`. A library copied to a machine of another platform counts the package as not installed, and fetches that platform's build. [[cite:packages]]
- `.datalib-package.toml` is the manifest, as fetched.
- The same sync now succeeds for both steps.

The app calls this listing on its own, which is how a library copied from another machine, or a config edited by hand, gets its packages. [[cite:packages]]
