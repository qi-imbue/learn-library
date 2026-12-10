A `--prepare` invocation ends with one of four answers. The runner knows nothing of what a step wrote, so the step decides which applies. [[cite:protocol]]

| what the step found | what it does | what the runner does |
|---|---|---|
| nothing to do | exits 0, reports nothing | nothing |
| an old shape it can convert | converts in place, reports the new version | records the version; readers run |
| an old shape it cannot convert | reports `"needs_rerun": true` | runs the step again |
| a shape it cannot use | exits non-zero with `"failure": "incompatible"` | turns the step off |

The `weekly.tsv` conversion was the second row. The next levels show the last two.
