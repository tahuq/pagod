# tuseg

Use tuseg when you want cents count on monetary amounts to fail loudly in CI instead of quietly in production.

Cents count checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## The problem

A symbol like $ is shared by many currencies. That alone justifies a check. Add the fact that rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/tahuq/pagod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tuseg sample.money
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
| `--first N` | check only the first N amounts |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- ISO 4217 codes change when currencies are redenominated.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[WARN] tuseg amount=1 a symbol like $ is shared by many currencies
[OK] tuseg amount=2 rounding rules (half-even vs half-up) change totals
[FIXABLE] tuseg amount=3 floating-point arithmetic cannot represent most decimal cent
[WARN] tuseg amount=4 ISO 4217 codes change when currencies are redenominated
[OK] tuseg amount=5 splitting an amount three ways must place the leftover cent 
[OK] tuseg amount=6 currencies have different minor units: JPY has none, KWD has
[WARN] tuseg amount=7 a symbol like $ is shared by many currencies
[FIXABLE] tuseg amount=8 rounding rules (half-even vs half-up) change totals
[OK] tuseg amount=9 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
