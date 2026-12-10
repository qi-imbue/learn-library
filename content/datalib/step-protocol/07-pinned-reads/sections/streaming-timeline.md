The two runs of `notes/import`, with `notes/backlinks` under each, drawn from the event times:

```diagram
{ "type": "svg", "src": "assets/streaming.svg" }
```

With the default, the index is built up seal by seal, and is never more than one second behind the copy. With `after_inputs_settle`, it is built once, 3 ms after the copy ends.
