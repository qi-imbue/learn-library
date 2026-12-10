The two experiments, drawn from their `invocation_start` and `invocation_end` times. In each, the second sync was asked for two seconds after the first download started.

```diagram
{ "type": "svg", "src": "assets/files-vs-pinned.svg" }
```

With `files`, the second download starts only when the reader's run 1 ends. With `pinned`, it runs beside run 1, and run 2 reads what it wrote.
