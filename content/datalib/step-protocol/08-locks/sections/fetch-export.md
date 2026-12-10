Save this as `system/bin/fetch-export`, and `chmod +x` it:

```sh
#!/bin/sh
set -e
kind="$1"     # tickets or pages
out="$DATALIB_DAG_STEP"
mkdir -p "$out"
sleep 2   # stands in for one request to the tracker's API
echo "the $kind export" > "$out/$kind.txt.new"
mv "$out/$kind.txt.new" "$out/$kind.txt"
version=$(shasum -a 256 "$out/$kind.txt" | cut -c1-16)
echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"$version\"}]}"
```

- The `sleep 2` is where a real program would hold the tracker's one request open.
- It writes through a `.new` file and `mv`, as `git-commits` in chapter 1 does.
- Its version is a hash of what it wrote, so a sync that fetches the same export reports `output unchanged`.
