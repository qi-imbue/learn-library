Save the server as `~/dl-demo/system/bin/ci-server`, beside the step scripts, and run it in a second terminal with `python3 ~/dl-demo/system/bin/ci-server`. No step names it, so the runner never starts it. Its first part reads the flags and answers the failures:

```python
#!/usr/bin/env python3
import argparse, http.server, json, urllib.parse

ap = argparse.ArgumentParser()
ap.add_argument("--quota", type=int, default=1000)  # answers before 429
ap.add_argument("--token")                          # the one token it accepts
ap.add_argument("--drop", action="store_true")      # close without answering
args = ap.parse_args()

class Handler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        url = urllib.parse.urlparse(self.path)
        page = int(urllib.parse.parse_qs(url.query).get("page", ["1"])[0])
        if args.drop:
            return
        auth = self.headers.get("Authorization")
        if args.token and auth != f"Bearer {args.token}":
            return self.send_error(401)
        if args.quota <= 0:
            self.send_response(429)
            self.send_header("Retry-After", "3600")
            return self.end_headers()
```

Each check returns early, so `--drop` wins over `--token`, and both win over `--quota`.
