# nocup

nocup validates monetary amounts for round lint and reports problems in a stable, sortable format.

Round lint checks for monetary amounts (python, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, floating-point arithmetic cannot represent most decimal cents exactly.

## Setup

```sh
pip install git+https://github.com/tahuq/pagod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nocup sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
