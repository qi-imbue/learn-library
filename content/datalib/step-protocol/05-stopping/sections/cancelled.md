After the loop, commit what is done, and say why the step ended:

```python
outputs = commit(done)
if stop:
    print(f"stopped after {len(done.splitlines())} commits")
    print(json.dumps({"event": "outcome", "failure": "cancelled",
                      "outputs": outputs}))
    sys.exit(130)
print(json.dumps({"event": "outcome", "outputs": outputs}))
```

- **`cancelled` is the failure kind for "I was asked to stop".** The runner does not retry it. [[cite:outcome]]
- **Exit 130 is the convention**: 128 plus SIGINT's number, 2. [[cite:outcome]]
- **`outputs` reports what was committed**, as on any failure. The runner records it, the steps that read this one read it, and the next run starts from it. [[cite:protocol]]
