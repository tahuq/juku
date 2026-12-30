# lidex

lidex validates monetary amounts for symbol fix and reports problems in a stable, sortable format.

Symbol fix checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/juku/releases) and [wiki](https://github.com/tahuq/juku/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/juku
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## The problem

Edge cases drive this project. Example one: currencies have different minor units: JPY has none, KWD has three. Example two: splitting an amount three ways must place the leftover cent somewhere.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies.

## Example run

```
[OK] lidex amount=1 currencies have different minor units: JPY has none, KWD has
[WARN] lidex amount=2 splitting an amount three ways must place the leftover cent 
[WARN] lidex amount=3 ISO 4217 codes change when currencies are redenominated
[WARN] lidex amount=4 rounding rules (half-even vs half-up) change totals
[OK] lidex amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] lidex amount=6 a symbol like $ is shared by many currencies
[FIXABLE] lidex amount=7 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
