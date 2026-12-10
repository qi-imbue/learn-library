Chapter 1's two programs live in one library's `system/bin/`. A colleague who wants the same weekly counts for their own repository would have to copy the files by hand, and would get no word when they change.

A **package** answers that. It is a set of step programs from outside Datalib, published at a URL. [[cite:packages]]

- A person adds it to a library by pasting the link.
- The library's `config.toml` records it, pinned by hash, so the bytes that run are the bytes the person reviewed.
- Its programs are unpacked under the library's own `system/packages/`, so a copied library brings them along.

This chapter turns `git-commits` and `weekly-activity` into a package, publishes it, adds it to a library, updates it and removes it.
