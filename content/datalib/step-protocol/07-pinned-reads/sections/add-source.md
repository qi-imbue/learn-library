Start from chapter 1's pipeline, in `~/dl-demo/root`. `datalib-step` ships the Markdown source, and can append its config for you:

```text
$ datalib-step examples markdown --append config.toml --ingest-only
Added markdown by `fswalk` to config.toml as group "markdown". The previous file is …
Added its download alone (--ingest-only): nothing renders or indexes markdown, …
```

- `datalib-step examples markdown` alone prints the source's config stanzas. `--append` writes the shortest one into the config, and keeps the old file as a `.bak`. [[cite:append]]
- `--append` refuses a config that already has the group, or that would not then pass `datalib-pipeline check`. [[cite:append]]
- `--ingest-only` adds the download step alone, without a render step or the search index. The backlink step reads the download's store directly. [[cite:append]]
