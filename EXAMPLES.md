# lidex examples

Worked examples for lidex: each one shows a small input with a minor units problem and the exact report it produces.

## Example 1

```
$ lidex sample1.txt
lidex: amount 1: warn (minor units)
```

Exit status: 1.

## Example 2

```
$ lidex sample2.txt
lidex: amount 2: ok (minor units)
```

Exit status: 0.

## Example 3

```
$ lidex sample3.txt
lidex: amount 3: fix (minor units)
```

Exit status: 1.

