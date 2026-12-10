Chapter 1's pipeline reads a git repository. This chapter adds a folder of notes to the same data root, and a step of your own that builds a **backlink index** from it: for each note, the notes that link to it.

- Datalib's own Markdown source copies the folder into a store. Your step reads that store.
- A note links to another with a `[[wiki link]]` or a markdown link, `[text](other.md)`.
- A large folder takes a long time to copy. The index should not have to wait for all of it, and should not re-read every note when one changed.

Whether it has to wait depends on two settings. One is how your step reads its input, `reads`. The other is whether the producer seals parts of its output while it runs, `streams_output`. This chapter builds up both.
