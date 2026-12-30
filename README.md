# ganaq

This repository holds ganaq, a dependency-free Python helper that makes row audit on SQL statements predictable.

ganaq: compact sql utility for row audit (python)


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/juku
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ganaq input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and string literals may contain semicolons.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
ganaq: statement 1: ok - NULL comparisons need IS NULL, not =
ganaq: statement 2: warn - string literals may contain semicolons
ganaq: statement 3: warn - comments can hide parts of a statement from naive splitters
ganaq: statement 4: warn - a trailing semicolon is optional in some clients and require
ganaq: statement 5: fix - keywords are case-insensitive but identifiers may not be
ganaq: statement 6: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
