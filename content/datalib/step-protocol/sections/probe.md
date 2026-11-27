A **probe** answers "Check connection" in the app's "Add source" form. The app starts it; the runner never does. [[cite:protocol]]

- It gets the would-be params in `DATALIB_DAG_PARAMS`, as a step does.
- It prints one JSON object: on success, the account it reached; on failure, `{"failure":{"issue":…,"detail":…}}`.
- With `--list channels` appended, it lists what a picker offers.

A package names its probe in its manifest. For `datalib-step`'s own sources it is `datalib-step probe <type>`. [[cite:protocol]]
