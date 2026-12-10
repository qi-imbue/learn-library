A step that runs a package's program needs the package's `[[packages]]` entry. With the entry taken out and the steps left in, the loader rejects them: [[cite:packages]] [[cite:configlib]]

```text
$ datalib-pipeline check .
./config.toml:23:1: rejected: step "activity/commits": …
…
./config.toml: 0 step(s), 0 applet(s), 2 entries dropped
```

The reason it gives for each step:

> its program is in system/packages/56eab4154f898321/, which no `[[packages]]` entry pins, so nothing puts it there

So removing a package takes two edits, in this order:

1. Remove the steps that run it. In the app, removing the source does this.
2. Remove the `[[packages]]` entry. The app refuses this while a step still runs one of the package's programs. [[cite:packages]]

The unpacked folder stays until someone deletes it. After the update above, both `73b12497d40a46d4/` and `56eab4154f898321/` were still under `system/packages/`. [[cite:packages]]
