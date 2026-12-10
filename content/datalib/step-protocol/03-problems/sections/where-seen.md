The app shows problems in three places: [[cite:protocol]] [[cite:mutes]]

1. **The Manage row's counts.** Red counts errors and yellow counts warnings. Each problem row counts toward one step, chosen by its `stage`: a `fetch` row counts toward its group's `ingest` step. [[cite:mutes]]
2. **A grey count**, drawn from the step's own `problems` metric, labelled `severity=error` or `severity=warning`. [[cite:protocol]]
3. **The problems grid and a document's banner.** These read a copy of every step's rows, which the `unified_grid_and_search_index` step makes at the end of each run. [[cite:protocol]]

For this pipeline, that means:

- The group has no `activity/ingest` step, so the `infar` row draws no red count. The Manage screen's rows show no count for `activity/commits`. [[cite:mutes_lib]]
- A step whose id ends in `/ingest` would get the red count.
- With `{"event":"metric","step":"x","name":"problems","labels":{"severity":"error"},"value":1}` added, the row shows a grey `1`. Its hover reads "1 problem this step counted, … that it lists nowhere but its log".
- This root has no `unified_grid_and_search_index` step, so the problems grid holds nothing.
