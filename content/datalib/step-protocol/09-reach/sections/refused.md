To see what a held step meets, add a throwaway step whose program tries to connect to the local server from the previous level (`token-server.py` on port 8765):

```toml
[[steps]]
id = "activity/try-net"
command = "/usr/bin/python3 -c 'import socket; socket.create_connection((\"127.0.0.1\", 8765))'"
network = "none"
```

```text
$ datalib-pipeline sync . activity/try-net 2>/dev/null
activity/try-net                 failed (data): … exit status: 1: Traceback (most recent call last):
  File "<string>", line 1, in <module>
  …
    sock.connect(sa)
PermissionError: [Errno 1] Operation not permitted
```

- The `connect` call fails with `EPERM`, "Operation not permitted", although the server runs on this machine. `localhost` is refused like any other address. [[cite:configmodel]]
- What happens next is the program's choice. Python raises `PermissionError`, which ends this one with exit status 1.
- The server's terminal shows no request.
