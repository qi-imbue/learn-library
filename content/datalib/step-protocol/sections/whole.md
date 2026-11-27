Four programs in three languages, and `datalib-step`, in one DAG:

```diagram
{ "type": "svg", "src": "assets/whole.svg" }
```

Each `datalib-step` step reports a version chosen so that unchanged data reads as unchanged: [[cite:readme]]

- `markdown/ingest`: the last commit at which a table its readers read moved;
- `render_markdown`: its store's tree hash;
- the index: a count it raises only when a reader would see a change.

So a sync with nothing new runs only the two steps that have no inputs, and skips the rest.
