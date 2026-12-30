# sasor

sasor exists because cents map on monetary amounts kept going wrong in our scripts.

Cents map checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/pagod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m sasor sample.money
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
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: splitting an amount three ways must place the leftover cent somewhere.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[OK] sasor amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] sasor amount=2 splitting an amount three ways must place the leftover cent 
[WARN] sasor amount=3 rounding rules (half-even vs half-up) change totals
[WARN] sasor amount=4 currencies have different minor units: JPY has none, KWD has
[OK] sasor amount=5 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sasor only handles cents map for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
