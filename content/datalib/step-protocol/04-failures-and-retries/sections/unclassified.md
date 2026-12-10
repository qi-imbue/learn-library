Point the step at a project that does not exist, with `project = "no-such-project"`. The server answers `404`, `urlopen` raises, and Python exits with status 1:

```text
$ datalib-pipeline sync . activity/builds 2>/dev/null; echo "exit $?"
activity/builds                  failed (data): step activity/builds exited with exit status: 1:     return self._call_chain(*args)
           ^^^^^^^^^^^^^^^^^^^^^^^
…
urllib.error.HTTPError: HTTP Error 404: Not Found
exit 2
```

- **Any non-zero exit is a failure.** [[cite:protocol]]
- **A failure that names no kind is `data`**: bad input that a retry will not fix. The runner does not retry it. [[cite:outcome]]
- **The error message is the last 8 lines of the step's stderr.** Here that is the end of a traceback. Print one clear line instead, and it becomes the message. [[cite:subprocess]]
- `sync` exits 2 when the sync failed. [[cite:cli]]
