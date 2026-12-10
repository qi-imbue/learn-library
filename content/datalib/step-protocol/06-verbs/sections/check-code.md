Change the top of `weekly-activity` to check the param's type and to answer `--check`:

```python
verb = sys.argv[1] if len(sys.argv) > 1 else None
out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
params = json.loads(os.environ.get("DATALIB_DAG_PARAMS", "{}"))
exclude = params.get("exclude_authors", [])
if not isinstance(exclude, list):
    sys.exit("exclude_authors must be a list of names, not "
             + type(exclude).__name__)
exclude = set(exclude)

if verb == "--check":
    print(json.dumps({"event": "outcome", "outputs": []}))
    sys.exit(0)
```

- The verb is the last word of the argv. `weekly-activity` takes no arguments of its own, so it is `sys.argv[1]`.
- `--check` reads its params as a run would. It opens and writes nothing. [[cite:protocol]]
- To accept, exit 0. To refuse, exit non-zero and say why on stderr. `sys.exit` with a string does both. [[cite:protocol]]
- The line that reads `DATALIB_DAG_INPUTS` and `commits.tsv` moves below the `--check` branch.
