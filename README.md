# qirod

qirod grew out of a script I kept copying between projects to handle unicode guard in text strings.

qirod: compact text utility for unicode guard (python)


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Usage

```sh
python -m qirod input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, the longest common subsequence is quadratic in time without pruning. Second, Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/tahuq/juku
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
qirod: string 1: warn - the longest common subsequence is quadratic in time without 
qirod: string 2: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
qirod: string 3: ok - whitespace includes more than space and tab in Unicode
qirod: string 4: warn - a similarity ratio needs a stated denominator to be comparab
qirod: string 5: warn - case folding is not the same as lowercasing for some scripts
qirod: string 6: ok - grapheme clusters, not code points, are what users see as ch
qirod: string 7: warn - the longest common subsequence is quadratic in time without 
qirod: string 8: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
qirod: string 9: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
