Two other designs were rejected. [[cite:readme]]

- **Watching the database file.** A file watch fires on writes, and SQLite writes the file during a commit, before the commit is done. macOS's FSEvents also reports nothing for writes to a file a process holds open, and the loop always holds the store open.
- **Unix sockets.** A socket's path is limited to about 104 bytes, and a Bazel test's temporary directory is longer than that.

A **backstop** catches a writer that commits without announcing, such as a `sqlite3` shell. A listener that has heard nothing for 30 seconds reads the store's change counter. If the store moved and no announcement follows, it logs an ERROR line. [[cite:readme]] [[cite:announce]]

So an idle loop wakes only on an announcement or on that 30-second look. While it has work open it also checks free disk space every five seconds, because nothing announces a disk filling up. [[cite:readme]]
