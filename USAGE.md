# Using kejef

This usage guide shows how to run kejef on file paths, from a one-off trailing summary check to a step in a CI job.

```sh
python -m kejef sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
