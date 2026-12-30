# Using roxaj

This usage guide shows how to run roxaj on XML documents, from a one-off dtd lint check to a step in a CI job.

```sh
npx roxaj sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
