# Using lidex

This usage guide shows how to run lidex on monetary amounts, from a one-off minor units check to a step in a CI job.

```sh
python -m lidex sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |
| `--no-output` | only the exit status matters |
