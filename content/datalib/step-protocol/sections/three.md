The runner knows nothing about shell, Python or Rust. It sees three commands joined by `inputs`:

```diagram
{ "type": "svg", "src": "assets/three-steps.svg" }
```

Each program uses the same three channels:

- environment variables, for what to read and where to write;
- its own tree, for what it writes;
- one stdout line, for the version.
