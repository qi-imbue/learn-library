The loop reads `config.toml` again only when one of these happens: [[cite:round]]

1. **Someone announces `config changed`.** The app's server watches `config.toml` and announces this line whenever the file changes. [[cite:readme]]
2. **A request names a step the loop's config lacks, and the file on disk has it.** The loop then reads the file, and the whole new config is used, edits to other steps included.

A standalone `serve` has no server watching the file. You can make the announcement yourself:

```text
$ for f in system/supervisor-listeners/*.fifo; do echo "server config changed" > "$f"; done
$ sqlite3 system/supervisor.sqlite "select step, state from steps"
activity/commits|idle
activity/weekly|stale
```

`echo` would wait forever on a FIFO that no process reads. Here every FIFO belongs to `serve`. The next sync runs `activity/weekly` under the new `params`. Under `datalib-http`, the same edit made `activity/weekly` `stale` within two seconds, with no sync and nothing announced by hand.
