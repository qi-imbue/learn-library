The rest of `ci-server` answers a request it accepts with one page of builds:

```python
        if url.path != "/projects/demo/builds":
            return self.send_error(404)
        args.quota -= 1
        builds = [{"id": n, "result": "failed" if n % 7 == 0 else "passed"}
                  for n in range(page * 100 - 99, page * 100 + 1)]
        body = json.dumps({"builds": builds, "last_page": 5}).encode()
        self.send_response(200)
        self.end_headers()
        self.wfile.write(body)

http.server.HTTPServer(("127.0.0.1", 8321), Handler).serve_forever()
```

- **Every seventh build failed**, so the data has both results.
- **The quota counts from when the server started.** Restart it to refill it, or to change its flags.
- It listens on `127.0.0.1` only, port 8321.
