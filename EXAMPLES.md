# nocup examples

Worked examples for nocup: each one shows a small input with a round lint problem and the exact report it produces.

## Example 1

```
$ nocup sample1.txt
nocup: amount 1: ok (round lint)
```

Exit status: 0.

## Example 2

```
$ nocup sample2.txt
nocup: amount 2: fix (round lint)
```

Exit status: 1.

## Example 3

```
$ nocup sample3.txt
nocup: amount 3: warn (round lint)
```

Exit status: 1.

