Sync twice, then edit a note and sync again:

```text
notes/copy      Succeeded { changed: 1 }
notes/count     Succeeded { changed: 1 }
---
notes/copy      Succeeded { changed: 0 }
notes/count     SkippedUpToDate
---              (after editing todo.md)
notes/copy      Succeeded { changed: 1 }
notes/count     Succeeded { changed: 1 }
```

A step is **due** when one of these holds: [[cite:readme]]

- it has never succeeded;
- an input reports a version other than the one it read last time;
- its **fingerprint** changed: a hash of `id`, `command`, `inputs`, `params`, `env` and `code_version`;
- it has no inputs, and has not run since the request opened.

So `notes/copy` runs on every sync, and `notes/count` only when the notes changed.
