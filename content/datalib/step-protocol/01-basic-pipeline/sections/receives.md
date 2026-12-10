The runner runs the step's `command` with the data root as its working directory. Everything else it hands the step is in this picture: [[cite:protocol]]

```diagram
{ "type": "svg", "src": "assets/step-io.svg" }
```

The variables this chapter uses: [[cite:protocol]]

| variable | holds |
|---|---|
| `DATALIB_DAG_STEP` | the step's id: the tree it writes |
| `DATALIB_DAG_INPUTS` | its input trees, one per line |
| `DATALIB_DAG_PARAMS` | its `params` table, as JSON |
| `DATALIB_DAG_CHANGED_INPUTS` | the inputs whose version moved since its last success |
