The hash in `config.toml` covers the manifest, and the manifest names the archive's hash. So the one hash fixes every byte the package unpacks. [[cite:packages]]

```diagram
{ "type": "svg", "src": "assets/pin.svg" }
```

- Before it unpacks anything, the server fetches the manifest again and refuses it unless it still hashes to the pin. It then checks the archive's sha256. [[cite:packages]]
- A manifest changed at the same URL is refused. After `out/` was repacked as version 0.2.0, fetching the 0.1.0 pin answered with HTTP 502:

> the manifest at file:///Users/you/src/datalib-git-activity/out/datalib-package.toml is not the one this library added (sha256 56eab415…, pinned 73b12497…); look the package up again to review what changed
