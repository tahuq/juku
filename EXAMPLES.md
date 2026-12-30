# qirod examples

Worked examples for qirod: each one shows a small input with a unicode guard problem and the exact report it produces.

## Example 1

```
$ qirod sample1.txt
qirod: string 1: fix (unicode guard)
```

Exit status: 1.

## Example 2

```
$ qirod sample2.txt
qirod: string 2: fix (unicode guard)
```

Exit status: 1.

## Example 3

```
$ qirod sample3.txt
qirod: string 3: ok (unicode guard)
```

Exit status: 0.

