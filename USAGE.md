# Using nusob

This usage guide shows how to run nusob on locale identifiers, from a one-off decimal sort check to a step in a CI job.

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
