# bisix examples

Worked examples for bisix: each one shows a small input with a hostname score problem and the exact report it produces.

## Example 1

```
$ bisix sample1.txt
bisix: certificate 1: ok (hostname score)
```

Exit status: 0.

## Example 2

```
$ bisix sample2.txt
bisix: certificate 2: fix (hostname score)
```

Exit status: 1.

## Example 3

```
$ bisix sample3.txt
bisix: certificate 3: fix (hostname score)
```

Exit status: 1.

