The examples in this chapter talk to a small HTTP server on this machine, standing in for an API that needs a token. Save it as `~/dl-demo/system/bin/token-server.py`, beside the step scripts, and run it in a second terminal:

```python
#!/usr/bin/env python3
import http.server, json

class Handler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        auth = self.headers.get("Authorization", "")
        body = json.dumps({"token": auth.startswith("Bearer ")}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)

http.server.HTTPServer(("127.0.0.1", 8765), Handler).serve_forever()
```

```text
$ curl -sS http://127.0.0.1:8765/
{"token": false}
$ curl -sS -H 'Authorization: Bearer x' http://localhost:8765/
{"token": true}
```

- It answers whether the request carried an `Authorization: Bearer` header.
- It prints one line per request it receives, so its terminal shows whether a step reached it.
