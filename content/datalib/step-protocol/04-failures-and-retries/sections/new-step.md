Start from chapter 1's pipeline: `activity/commits` and `activity/weekly`. This chapter adds a third step, **`activity/builds`**, which fetches a project's CI build results into `builds.tsv`.

The builds come from **a small local HTTP server, `ci-server`, which stands in for a CI service's API that has a rate limit and a token.** Using a stand-in makes each failure reproducible on demand. It answers `GET /projects/demo/builds?page=N`:

- **200** with one page of 100 builds, as JSON, and the number of the last page. There are five pages.
- **429**, with `Retry-After: 3600`, once it has answered its `--quota` of requests.
- **401** to a request without the token given in `--token`, if one was given.
- **No answer at all** with `--drop`: it closes each connection without replying.
- **404** for any other project.
