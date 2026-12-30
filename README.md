# nusob

nusob exists because decimal sort on locale identifiers kept going wrong in our scripts.

Decimal sort checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/pagod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nusob sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## The problem

Sorting order depends on locale, not on code point order. That alone justifies a check. Add the fact that script subtags like zh-Hant matter more than region for Chinese.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] nusob locale=1 sorting order depends on locale, not on code point order
[WARN] nusob locale=2 script subtags like zh-Hant matter more than region for Chin
[WARN] nusob locale=3 fallback chains decide what a user sees when a translation i
[FIXABLE] nusob locale=4 plural rules vary: some languages have six plural forms
[OK] nusob locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nusob only handles decimal sort for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
