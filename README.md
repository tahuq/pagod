# momel

momel exists because grandfathered diff on locale identifiers kept going wrong in our scripts.

Grandfathered diff checks for locale identifiers (python, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/pagod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m momel sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: sorting order depends on locale, not on code point order. Example two: script subtags like zh-Hant matter more than region for Chinese.
