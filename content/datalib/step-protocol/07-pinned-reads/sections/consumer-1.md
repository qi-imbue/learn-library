The backlink step is a Python program, `system/bin/backlinks`. Its first part finds the notes that one note links to:

```python
#!/usr/bin/env python3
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

- `WIKI` matches `[[Title]]`, up to a `|` or a `#`.
- `MD` matches a link to a `.md` file. Its path is relative to the linking note's folder, and `unquote` turns `%20` back into a space.
- Each link becomes a note's title: its file name without `.md`.
