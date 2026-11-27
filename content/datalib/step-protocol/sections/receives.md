The runner starts `cd <data root> && <command…>`. Everything else is in this picture: [[cite:protocol]]

```diagram
{ "type": "svg", "src": "assets/step-io.svg" }
```

The main variables: [[cite:protocol]]

| variable | holds |
|---|---|
| `DATALIB_DAG_STEP` | the step's id: the tree it writes |
| `DATALIB_DAG_PARAMS` | its `params` table, as JSON |
| `DATALIB_DAG_INPUTS` | its input trees, one per line |
| `DATALIB_DAG_CHANGED_INPUTS` | the inputs that moved since its last success |
| `DATALIB_DAG_NOW` | when the sync it serves was asked for: stamp with this |
