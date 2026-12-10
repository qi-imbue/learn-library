A step that counts one kind of work and knows how much there is can report progress with two events on stdout: [[cite:protocol]]

- **`progress_length`** gives the total, once.
- **`progress_inc`** adds `delta` to the work done.

`git-commits` knows the total before it starts: the number of repositories, which is `$#` in `sh`. Add one line before the loop and one at the end of its body:

```sh
echo "{\"event\":\"progress_length\",\"step\":\"$out\",\"total\":$#}"
for repo in "$@"; do
  git -C "$repo" log --format='%H%x09%aI%x09%an' >> "$out/commits.tsv.new"
  heads="$heads $(git -C "$repo" rev-parse HEAD)"
  echo "{\"event\":\"progress_inc\",\"step\":\"$out\",\"delta\":1}"
done
```

Every event carries a `step` field. The field must be present, but its value does not matter: the runner replaces it with the step's real id. [[cite:protocol]]
