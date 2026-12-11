The backlink step is a Python program. Save it as `system/bin/backlinks`, and `chmod +x` it. Its first part finds the notes that one note links to:

```python
#!/usr/bin/env -S uv run --script
# /// script
# dependencies = ["imbue-datalib-reader==0.61.0"]
# ///
import hashlib, json, os, pathlib, posixpath, re, time
from urllib.parse import unquote
from datalib_reader import Store

WIKI = re.compile(r"\[\[([^\]|#]+)")
MD = re.compile(r"\]\(([^)\s]+\.md)\)")

def targets(note, text):
    found = {t.strip() for t in WIKI.findall(text)}
    for href in MD.findall(text):
        path = posixpath.normpath(posixpath.join(posixpath.dirname(note), unquote(href)))
        found.add(posixpath.splitext(posixpath.basename(path))[0])
    return sorted(found)
```

- The first line runs the file with `uv run --script`, which reads the `# /// script` block and runs the program in an environment that has the reader.
- `WIKI` matches `[[Title]]`, up to a `|` or a `#`.
- `MD` matches a link to a `.md` file. Its path is relative to the linking note's folder, and `unquote` turns `%20` back into a space.
- Each link becomes a note's title: its file name without `.md`.
