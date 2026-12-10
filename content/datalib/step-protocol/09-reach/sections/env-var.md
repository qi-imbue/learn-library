The runner reads a step's params for **keys ending in `_env_var`**, and hands the step each variable such a key names. [[cite:protocol]] [[cite:subprocess]]

The `activity/api` step's line, from `sync`'s stderr, with the key spelled two ways (and the program reading the same key):

```text
$ export API_TOKEN=s3cret-example
# params: token = "API_TOKEN"
{"event":"log","msg":"{\"token\": false}",…}
# params: token_env_var = "API_TOKEN"
{"event":"log","msg":"{\"token\": true}",…}
```

- The suffix is what counts. The key may sit at any depth: in a nested table, or in a table inside an array. Its value must be a string. [[cite:subprocess]]
- `config.toml` holds only the variable's name. The value stays in the environment of whatever started the runner.
- In the app, that is `datalib-http`'s environment: the server passes its environment to the runner it starts, less its own API token, its address and one flag of its own. [[cite:env]]
