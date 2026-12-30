# zapic

zapic validates archives for entry diff and reports problems in a stable, sortable format.

Entry diff checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/pagod/releases) and [wiki](https://github.com/tahuq/pagod/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/pagod
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zapic sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, a small archive can expand to a huge size (decompression bombs).
