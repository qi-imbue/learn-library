Looking up and fetching a package is done by the app's server, `datalib-http`; the runner never fetches one. [[cite:packages]] Start it on the data root, with no browser, on a free port:

```sh
DATALIB_BIND=127.0.0.1:0 datalib-http ~/dl-demo --no-open --url-file ~/dl-demo/system/url &
TOKEN=$(cat ~/dl-demo/system/api-token)
BASE=http://127.0.0.1:57333     # the address in ~/dl-demo/system/url
```

Every route needs the token, sent as `Authorization: Bearer $TOKEN`. [[cite:http]] Then ask it to look the package up:

```text
$ curl -s -H "Authorization: Bearer $TOKEN" $BASE/api/packages/lookup \
    --json '{"source":"file:///Users/you/src/datalib-git-activity/out/datalib-package.toml"}' \
    | jq '{url, sha256, name: .manifest.name, version: .manifest.version, target, artifact}'
{
  "url": "file:///Users/you/src/datalib-git-activity/out/datalib-package.toml",
  "sha256": "73b12497d40a46d4f9e0c3628a0f8d11ecd4f13f59a1d7705f9488309bc57496",
  "name": "Git activity",
  "version": "0.1.0",
  "target": "aarch64-apple-darwin",
  "artifact": ["any", {…}]
}
```

A lookup writes nothing. `sha256` is the manifest's hash: the pin. [[cite:packages]]
